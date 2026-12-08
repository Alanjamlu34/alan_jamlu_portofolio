<template>
  <!-- Chat Feature (Button Removed as per request) -->
  <div class="chat-widget fixed bottom-6 right-6 z-50">
    <!-- Chat Window -->
    <div
      v-if="isOpen"
      class="comic-panel absolute bottom-0 right-0 w-80 sm:w-96 flex flex-col overflow-hidden"
      style="height: 460px; max-height: calc(100vh - 120px); background: var(--comic-paper);"
    >
      <!-- Header -->
      <div class="p-4 bg-[#FFD600] text-black border-b-[2.5px] border-black">
        <h3 class="font-bold text-lg">Anonymous Chat</h3>
        <p class="text-xs font-semibold">Ask a question or just say hi!</p>
      </div>

      <!-- Messages Area -->
      <div
        ref="chatBox"
        class="flex-1 overflow-y-auto p-3 space-y-2.5 bg-[#FFFDF7]"
      >
        <div v-if="loading" class="flex justify-center text-gray-600 text-sm">
          <span>Loading messages...</span>
        </div>

        <div v-else-if="messages.length === 0" class="text-center text-gray-600 text-sm mt-4">
          No messages yet. Be the first to start the conversation!
        </div>

        <div
          v-for="(msg, index) in messages"
          :key="msg.chatID"
          v-show="index < messages.length - 5"
          class="flex flex-col bg-white p-2.5 rounded-lg border-2 border-black shadow-[2px_2px_0px_#000]"
        >
          <span class="font-bold text-xs text-black mb-0.5">{{ msg.username }}</span>
          <span class="text-[#3A3A3A] text-sm break-words">{{ msg.chat }}</span>
        </div>
      </div>

      <!-- Input Area -->
      <form @submit.prevent="sendMessage" class="p-3 bg-white border-t-[2.5px] border-black space-y-2">
        <input
          v-model="newUsername"
          type="text"
          placeholder="Fake name (or Anonymous)"
          class="w-full text-sm p-2 rounded border-2 border-black bg-[#FFFDF7] text-black focus:outline-none"
          required
          maxlength="50"
        />
        <div class="flex gap-2">
          <input
            v-model="newMessage"
            type="text"
            placeholder="Type your message..."
            class="flex-1 text-sm p-2 rounded border-2 border-black bg-[#FFFDF7] text-black focus:outline-none"
            required
          />
          <button
            type="submit"
            :disabled="sending"
            class="btn btn-primary btn-sm"
          >
            {{ sending ? '...' : 'Send' }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick, watch } from 'vue'

const isOpen = ref(false)
const messages = ref([])
const newUsername = ref('')
const newMessage = ref('')
const loading = ref(false)
const sending = ref(false)
const chatBox = ref(null)

const fetchMessages = async () => {
  loading.value = true
  try {
    const data = await $fetch('/api/chat')
    messages.value = data.reverse()
    scrollToBottom()
  } catch (error) {
    console.error('Failed to fetch messages:', error)
  } finally {
    loading.value = false
  }
}

const sendMessage = async () => {
  if (!newUsername.value.trim() || !newMessage.value.trim()) return

  const originalUsername = newUsername.value.trim() || 'Anonymous'

  sending.value = true
  try {
    await $fetch('/api/chat', {
      method: 'POST',
      body: {
        username: originalUsername,
        chat: newMessage.value.trim()
      }
    })
    newMessage.value = ''
    await fetchMessages()
  } catch (error) {
    console.error('Failed to send message:', error)
  } finally {
    sending.value = false
  }
}

const scrollToBottom = () => {
  nextTick(() => {
    if (chatBox.value) {
      chatBox.value.scrollTop = chatBox.value.scrollHeight
    }
  })
}

let pollInterval = null
watch(isOpen, (newVal) => {
  if (newVal) {
    pollInterval = setInterval(fetchMessages, 5000)
  } else {
    clearInterval(pollInterval)
  }
})
</script>
