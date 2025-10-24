<script setup>
import { ref, onMounted, computed, watch } from 'vue'
import Chatbot from './components/Chatbot.vue'

const todos = ref([])
const name = ref('')

const input_content = ref('')
const input_category = ref('personal')

const todos_asc = computed(() => [...todos.value].sort((a,b) =>{
    return a.createdAt - b.createdAt
}))

const totalTasks = computed(() => todos.value.length)
const completedTasks = computed(() => todos.value.filter(t => t.done).length)
const progressPercentage = computed(() => {
    if (totalTasks.value === 0) return 0
    return Math.round((completedTasks.value / totalTasks.value) * 100)
})

watch(name, (newVal) => {
    localStorage.setItem('name', newVal)
})

watch(todos, (newVal) => {
    localStorage.setItem('todos', JSON.stringify(newVal))
}, {
    deep: true
})

const addTodo = () => {
    if (input_content.value.trim() === '') {
        return
    }

    todos.value.push({
        content: input_content.value,
        category: input_category.value,
        done: false,
        editable: false, 
        createdAt: new Date().getTime()
    })
    input_content.value = ''
}

const toggleEdit = (todo) => {
    todo.editable = !todo.editable
}

const removeTodo = (todo) => {
    todos.value = todos.value.filter((t) => t !== todo)
}

onMounted(() => {
    name.value = localStorage.getItem('name') || ''
    todos.value = JSON.parse(localStorage.getItem('todos')) || []
    todos.value.forEach(todo => {
        if (typeof todo.editable === 'undefined') {
            todo.editable = false
        }
    })
})
</script>

<template>
    <main class="app">
        
        <header class="header-section">
            <h1 class="logo">TaskFlow</h1>
            <p class="tagline">Organize your day with style</p>
        </header>

        <section class="stats-section">
            <div class="stat-card">
                <span class="label">TOTAL TASKS</span>
                <span class="value">{{ totalTasks }}</span>
            </div>
            <div class="stat-card">
                <span class="label">COMPLETED</span>
                <span class="value">{{ completedTasks }}</span>
            </div>
            <div class="stat-card">
                <span class="label">PROGRESS</span>
                <span class="value">{{ progressPercentage }}%</span>
            </div>
        </section>

        <section class="task-input-section">
            <form @submit.prevent="addTodo" class="task-input-form">
                <input 
                    type="text" 
                    placeholder="Add a new task..."
                    v-model="input_content" />
                <button type="submit" :disabled="!input_content.trim()" class="add-button">+</button>
            </form>
        </section>

        <section class="todo-list active-tasks-section">
            <h3>ACTIVE TASKS</h3>
            <div class="list" id="todo-list">

                <div v-for="todo in todos_asc" :key="todo.createdAt" :class="`todo-item ${todo.done && 'done'}`">
                    <label class="checkbox-label">
                        <input type="checkbox" v-model="todo.done" />
                        <span class="custom-checkbox"></span>
                    </label>

                    <div class="todo-content">
                        <input 
                            type="text" 
                            v-model="todo.content"
                            :readonly="!todo.editable" 
                            :class="{ 'editable': todo.editable }" 
                        />
                    </div>

                    <div class="actions">
                        <button class="delete" @click="removeTodo(todo)">
                            X
                        </button>
                    </div>
                </div>
            </div>
        </section>
        
        <Chatbot />
    </main>
</template>

