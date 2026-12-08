<template>
  <div class="anon-popup-wrapper">
    <!-- Compact Floating Comic Trigger Button -->
    <button
      class="anon-trigger"
      :class="{ 'anon-trigger--open': isOpen }"
      @click="togglePopup"
      :title="t.triggerTitle"
    >
      <span class="anon-trigger__icon">💬</span>
      <span class="anon-trigger__label">{{ t.triggerLabel }}</span>
    </button>

    <!-- Popup Panel -->
    <Transition name="anon-slide">
      <div v-if="isOpen" class="anon-popup">
        <div class="anon-popup__header">
          <h3 class="anon-popup__title">{{ t.title }}</h3>
          <button
            class="lang-toggle"
            @click="lang = lang === 'id' ? 'en' : 'id'"
            :title="t.switchLang"
          >
            <span :class="{ active: lang === 'id' }">ID</span>
            <span class="lang-toggle__divider">/</span>
            <span :class="{ active: lang === 'en' }">EN</span>
          </button>
        </div>

        <p class="anon-popup__desc">{{ t.description }}</p>

        <form @submit.prevent="sendMessage" class="anon-popup__form">
          <div class="anon-field">
            <label for="anon-username">{{ t.usernameLabel }}</label>
            <input
              v-model="username"
              type="text"
              id="anon-username"
              :placeholder="t.usernamePlaceholder"
              maxlength="50"
              required
            />
          </div>

          <div class="anon-field">
            <label for="anon-message">{{ t.messageLabel }}</label>
            <textarea
              v-model="message"
              id="anon-message"
              rows="3"
              :placeholder="t.messagePlaceholder"
              required
            ></textarea>
          </div>

          <button type="submit" :disabled="sending" class="anon-submit btn btn-primary">
            {{ sending ? t.sending : t.send }}
          </button>

          <p v-if="successMsg" class="anon-feedback anon-feedback--success">{{ successMsg }}</p>
          <p v-if="errorMsg" class="anon-feedback anon-feedback--error">{{ errorMsg }}</p>
        </form>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const isOpen = ref(false)
const lang = ref('id')
const username = ref('')
const message = ref('')
const sending = ref(false)
const successMsg = ref('')
const errorMsg = ref('')

const translations = {
  id: {
    triggerLabel: 'Kirim Pesan Anonim',
    triggerTitle: 'Kirim pesan anonim',
    title: '✉️ Pesan Anonim',
    description: 'Kirimkan pesan, pertanyaan, atau apapun yang ingin kamu sampaikan. Identitasmu tetap anonim!',
    usernameLabel: 'Nama Pengguna',
    usernamePlaceholder: 'Anonim',
    messageLabel: 'Pesan',
    messagePlaceholder: 'Tulis pesan, pertanyaan, atau apapun yang ingin kamu bagikan...',
    send: 'Kirim Pesan',
    sending: 'Mengirim...',
    success: 'Pesan berhasil terkirim! Terima kasih 🎉',
    error: 'Gagal mengirim pesan. Silakan coba lagi.',
    switchLang: 'Ganti bahasa'
  },
  en: {
    triggerLabel: 'Send Anonymous Message',
    triggerTitle: 'Send an anonymous message',
    title: '✉️ Anonymous Message',
    description: 'Send me a message, question, or anything you want to share. Your identity stays anonymous!',
    usernameLabel: 'Username',
    usernamePlaceholder: 'Anonymous',
    messageLabel: 'Message',
    messagePlaceholder: 'Write a message, question, or anything you want to share...',
    send: 'Send Message',
    sending: 'Sending...',
    success: 'Message sent successfully! Thank you 🎉',
    error: 'Failed to send message. Please try again.',
    switchLang: 'Switch language'
  }
}

const t = computed(() => translations[lang.value])

const togglePopup = () => {
  isOpen.value = !isOpen.value
  successMsg.value = ''
  errorMsg.value = ''
}

const sendMessage = async () => {
  if (!message.value.trim()) return

  sending.value = true
  successMsg.value = ''
  errorMsg.value = ''

  try {
    await $fetch('/api/chat', {
      method: 'POST',
      body: {
        username: username.value.trim() || (lang.value === 'id' ? 'Anonim' : 'Anonymous'),
        chat: message.value.trim()
      }
    })
    successMsg.value = t.value.success
    username.value = ''
    message.value = ''
    setTimeout(() => {
      successMsg.value = ''
    }, 5000)
  } catch (error) {
    console.error('Failed to send anonymous message:', error)
    errorMsg.value = t.value.error
  } finally {
    sending.value = false
  }
}
</script>

<style scoped>
/* ── Compact Trigger Button ── */
.anon-trigger {
  position: fixed;
  bottom: 0.85rem;
  left: 0.85rem;
  z-index: 1000;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.45rem 0.8rem;
  border: 2.5px solid var(--comic-ink);
  border-radius: var(--comic-radius-pill);
  background: var(--comic-yellow);
  color: var(--comic-ink);
  font-family: var(--font-body);
  font-weight: 800;
  font-size: 0.78rem;
  cursor: pointer;
  box-shadow: var(--comic-shadow-sm);
  transition: transform 0.12s ease, box-shadow 0.12s ease, background-color 0.15s ease;
}

.anon-trigger:hover {
  transform: translate(-1px, -1px);
  box-shadow: var(--comic-shadow);
}

.anon-trigger:active {
  transform: translate(2px, 2px);
  box-shadow: 1px 1px 0px var(--comic-ink);
}

.anon-trigger--open {
  background: var(--comic-cyan);
}

.anon-trigger__icon {
  font-size: 0.95rem;
  line-height: 1;
}

/* ── Popup Panel ── */
.anon-popup {
  position: fixed;
  bottom: 3.6rem;
  left: 0.85rem;
  right: 0.85rem;
  z-index: 999;
  max-height: calc(100vh - 5rem);
  overflow-y: auto;
  padding: 1rem;
  background: var(--comic-paper);
  border: var(--comic-border);
  border-radius: var(--comic-radius);
  box-shadow: var(--comic-shadow-lg);
}

.anon-popup__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.4rem;
}

.anon-popup__title {
  font-family: var(--font-comic);
  font-size: 1.2rem;
  letter-spacing: 0.04em;
  color: var(--comic-ink);
  margin: 0;
}

/* ── Language Toggle ── */
.lang-toggle {
  display: inline-flex;
  align-items: center;
  gap: 0.2rem;
  padding: 0.25rem 0.55rem;
  border: 2px solid var(--comic-ink);
  border-radius: 6px;
  background: #FFFFFF;
  font-family: var(--font-body);
  font-weight: 800;
  font-size: 0.72rem;
  color: var(--comic-text-muted);
  cursor: pointer;
  box-shadow: 2px 2px 0px var(--comic-ink);
}

.lang-toggle span.active {
  color: var(--comic-ink);
  background: var(--comic-yellow);
  padding: 0 0.2rem;
  border-radius: 3px;
}

.lang-toggle__divider {
  opacity: 0.4;
}

.anon-popup__desc {
  font-size: 0.82rem;
  color: var(--comic-text-muted);
  line-height: 1.45;
  margin: 0 0 0.85rem;
}

.anon-field {
  margin-bottom: 0.75rem;
}

.anon-field label {
  display: block;
  font-family: var(--font-comic);
  font-size: 0.95rem;
  letter-spacing: 0.03em;
  margin-bottom: 0.25rem;
  color: var(--comic-ink);
}

.anon-field input,
.anon-field textarea {
  width: 100%;
  padding: 0.55rem 0.75rem;
  font-family: var(--font-body);
  font-size: 0.85rem;
  color: var(--comic-ink);
  background: #FFFFFF;
  border: 2px solid var(--comic-ink);
  border-radius: 6px;
  box-shadow: 2px 2px 0px var(--comic-ink);
  resize: vertical;
}

.anon-field input:focus,
.anon-field textarea:focus {
  outline: none;
  background: var(--comic-yellow-soft);
}

.anon-submit {
  width: 100%;
  margin-top: 0.2rem;
}

.anon-feedback {
  font-size: 0.82rem;
  margin-top: 0.65rem;
  text-align: center;
  font-weight: 700;
  padding: 0.4rem 0.6rem;
  border: 2px solid var(--comic-ink);
  border-radius: 6px;
}

.anon-feedback--success {
  color: #065F46;
  background: #D1FAE5;
}

.anon-feedback--error {
  color: #991B1B;
  background: #FEE2E2;
}

.anon-slide-enter-active,
.anon-slide-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.anon-slide-enter-from,
.anon-slide-leave-to {
  opacity: 0;
  transform: translateY(12px) scale(0.97);
}

@media (min-width: 768px) {
  .anon-trigger {
    bottom: 1.25rem;
    left: 1.25rem;
    padding: 0.55rem 1rem;
    font-size: 0.85rem;
  }

  .anon-popup {
    bottom: 4.5rem;
    left: 1.25rem;
    right: auto;
    width: 350px;
    padding: 1.25rem;
  }
}
</style>
