<template>
  <div class="chatbot" :class="{ 'is-open': isOpen, 'is-closed': !isOpen }">
    <div class="chat-header" @click="toggleChat">
      <h4>🤖</h4>
      <button v-if="isOpen" class="close-btn" @click.stop="toggleChat">&times;</button>
      <button v-else class="open-btn">💬</button>
    </div>

    <div v-show="isOpen" class="chat-body" ref="chatBody">
      <div v-for="(msg, i) in messages" :key="i" :class="['message', msg.role]">
        <p>{{ msg.content }}</p>
      </div>
      
      <div v-if="isLoading" class="message assistant loading">
          <p>...</p>
      </div>

      <div v-if="messages.length === 0 && !isLoading" class="message assistant initial-message">
          <p>Hello! I'm your TaskFlow AI assistant. Ask me anything about your tasks or how to organize your day!</p>
      </div>
    </div>

    <div v-show="isOpen" class="chat-footer">
      <input
        type="text"
        v-model="userInput"
        placeholder="Ask me something..."
        :disabled="isLoading"
        @keyup.enter="sendMessage"
      />
      <button @click="sendMessage" :disabled="isLoading || !userInput.trim()">Send</button>
    </div>
  </div>

  </template>

<script setup lang="ts">
import { ref, nextTick } from 'vue'
import axios from 'axios'

const apiKey = import.meta.env.VITE_OPENAI_API_KEY
const isOpen = ref(true) 
const userInput = ref('')
const isLoading = ref(false)
const messages = ref<{ role: 'user' | 'assistant'; content: string }[]>([])
const chatBody = ref<HTMLDivElement | null>(null)

const toggleChat = () => {
  isOpen.value = !isOpen.value
  if (isOpen.value) {
      nextTick(() => scrollToBottom())
  }
}

const scrollToBottom = () => {
  if (chatBody.value)
    chatBody.value.scrollTo({ top: chatBody.value.scrollHeight, behavior: 'smooth' })
}

const sendMessage = async () => {
  if (!userInput.value.trim() || isLoading.value) return

  const prompt = userInput.value
  messages.value.push({ role: 'user', content: prompt })
  userInput.value = ''
  isLoading.value = true
  scrollToBottom()

  try {
    const response = await axios.post(
      'https://api.openai.com/v1/chat/completions',
      {
        model: 'gpt-3.5-turbo',
        messages: messages.value.map(msg => ({ 
            role: msg.role, 
            content: msg.content 
        }))
      },
      {
        headers: {
          'Content-Type': 'application/json',
          Authorization: `Bearer ${apiKey}`
        }
      }
    )

    const reply = response.data.choices[0].message.content
    messages.value.push({ role: 'assistant', content: reply })
  } catch (error) {
    console.error('OpenAI Error:', error);
    messages.value.push({
      role: 'assistant',
      content: '⚠️ Error: I couldn\'t connect to the AI service. Please check your API key and connection.'
    })
  } finally {
    isLoading.value = false
    nextTick(() => scrollToBottom())
  }
}
</script>

<style scoped>


.chatbot {
  position: fixed;
  bottom: 50px; 
  right: 20px;
  width: 350px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.25);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  z-index: 2000;
  transition: all 0.3s ease-in-out;
}

.chatbot.is-closed {
    width: 150px;
    height: 60px; 
    border-radius: 50px;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.25);
}

.chat-header {
  background: linear-gradient(90deg, #7a00ff, #ff76b9);
  color: white;
  padding: 10px 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
}

.chat-header h4 {
    font-size: 1rem;
    margin: 0;
    font-weight: 600;
}

.close-btn, .open-btn {
  background: none;
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
  line-height: 1;
  padding: 0;
}

.chat-body {
  height: 350px; 
  padding: 15px;
  overflow-y: auto;
  background: #f0f2f5;
  font-size: 0.9rem;
  line-height: 1.4;
  scrollbar-width: thin;
  scrollbar-color: #7a00ff #f0f2f5;
}

.message {
    max-width: 85%;
    margin-bottom: 10px;
    padding: 8px 12px;
    border-radius: 15px;
    position: relative;
    word-wrap: break-word;
}

.message p {
    margin: 0;
}

.message.user {
    background-color: #7a00ff;
    color: white;
    margin-left: auto;
    border-bottom-right-radius: 5px;
}

.message.assistant {
    background-color: #e5e5e5;
    color: var(--text-dark, #2c3e50);
    margin-right: auto;
    border-bottom-left-radius: 5px;
}

.message.assistant.initial-message {
    font-style: italic;
    font-size: 0.85rem;
    color: #555;
    background-color: #fff;
    border: 1px dashed #ccc;
}

.chat-footer {
  display: flex;
  padding: 10px;
  gap: 10px;
  border-top: 1px solid #ddd;
  background: #fff;
}

.chat-footer input {
  flex: 1;
  padding: 10px;
  border-radius: 20px;
  border: 1px solid #ccc;
  outline: none;
  transition: border-color 0.2s;
}

.chat-footer input:focus {
    border-color: #7a00ff;
}

.chat-footer button {
  background: #7a00ff;
  border: none;
  color: white;
  padding: 8px 15px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 500;
  transition: background 0.2s;
}

.chat-footer button:hover:not(:disabled) {
  background: #5e00cc;
}

.chat-footer button:disabled {
    background: #bbb;
    cursor: not-allowed;
}
</style>