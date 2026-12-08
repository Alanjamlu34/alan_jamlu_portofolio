<template>
  <section id="contact" class="contact">
    <div class="container container--small">
      <div :ref="setRef" class="section-header reveal">
        <h2 class="comic-section-title comic-highlight-bar">Let's Collaborate</h2>
        <p class="section-subtitle">
          Interested in working together? Send me a message and let's discuss your vision.
        </p>
      </div>

      <div :ref="setRef" class="contact__grid comic-panel reveal stagger-1">
        <div class="contact-left-col">
          <form @submit.prevent="sendMessage" class="contact__form">
            <div class="form-group">
              <label for="username">Username</label>
              <p class="form-note">
                Your username does not have to be your real name, but it is good to know who sent me a message!
              </p>
              <input
                v-model="formUsername"
                type="text"
                id="username"
                placeholder="Anonymous"
                required
                maxlength="50"
              />
            </div>

            <div class="form-group">
              <label for="message">Message</label>
              <textarea
                v-model="formMessage"
                id="message"
                rows="4"
                placeholder="send me an anonimous message, thought, question, or anything you want to share with me."
                required
              ></textarea>
            </div>

            <button type="submit" :disabled="sending" class="btn btn-primary btn-full">
              {{ sending ? 'Sending...' : 'Send Message' }}
            </button>

            <p v-if="successMsg" class="success-message">{{ successMsg }}</p>
            <p v-if="errorMsg" class="error-message">{{ errorMsg }}</p>
          </form>
        </div>

        <div class="contact__info">
          <div :ref="setRef" class="info-card info-card--yellow reveal reveal-right stagger-2">
            <h3>Direct Contact</h3>
            <div class="contact-item">
              <span>alanjamlu34@gmail.com</span>
            </div>
            <a href="https://wa.me/6281338827474" target="_blank" rel="noopener" class="btn btn-whatsapp">
              WhatsApp Me
            </a>
          </div>

          <div :ref="setRef" class="info-card info-card--cyan reveal reveal-right stagger-3">
            <h3>Social Profiles</h3>
            <div class="social-grid">
              <a href="https://www.linkedin.com/in/paulinus-alan-sanjaya-jamlu/" target="_blank" rel="noopener" class="social-link">LinkedIn</a>
              <a href="https://github.com/Alanjamlu34" target="_blank" rel="noopener" class="social-link">Github</a>
              <a href="https://letterboxd.com/tisian/" target="_blank" rel="noopener" class="social-link">Letterboxd</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const { setRef } = useRevealGroup()

const formUsername = ref('')
const formMessage = ref('')
const sending = ref(false)
const successMsg = ref('')
const errorMsg = ref('')

const recentMessages = ref([])
const loadingMessages = ref(true)

const fetchRecentMessages = async () => {
  try {
    const data = await $fetch('/api/chat-recent')
    recentMessages.value = data
  } catch (error) {
    console.error('Failed to fetch recent messages:', error)
  } finally {
    loadingMessages.value = false
  }
}

onMounted(() => {
  fetchRecentMessages()
})

const sendMessage = async () => {
  if (!formMessage.value.trim() || !formUsername.value.trim()) return

  sending.value = true
  successMsg.value = ''
  errorMsg.value = ''

  try {
    await $fetch('/api/chat', {
      method: 'POST',
      body: {
        username: formUsername.value.trim(),
        chat: formMessage.value.trim()
      }
    })
    successMsg.value = 'Message sent successfully!'
    formUsername.value = ''
    formMessage.value = ''
    setTimeout(() => (successMsg.value = ''), 5000)

    await fetchRecentMessages()
  } catch (error) {
    console.error('Failed to send message:', error)
    errorMsg.value = 'Failed to send message. Please try again.'
  } finally {
    sending.value = false
  }
}
</script>

<style scoped>
.container--small {
  max-width: 920px;
}

.section-header {
  text-align: center;
  margin-bottom: 1.5rem;
}

.section-subtitle {
  font-size: 0.9rem;
  color: var(--comic-text-muted);
  margin-top: 0.65rem;
}

.contact__grid {
  display: grid;
  grid-template-columns: 1fr;
  padding: 1rem;
  gap: 1.25rem;
  background: #FFFFFF;
}

.form-group {
  margin-bottom: 0.9rem;
}

.form-group label {
  display: block;
  font-family: var(--font-comic);
  font-size: 1.05rem;
  letter-spacing: 0.04em;
  margin-bottom: 0.2rem;
  color: var(--comic-ink);
}

.form-note {
  font-size: 0.78rem;
  color: var(--comic-text-muted);
  margin: 0 0 0.45rem;
  line-height: 1.4;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.65rem 0.85rem;
  background: var(--comic-paper);
  border: 2px solid var(--comic-ink);
  border-radius: var(--comic-radius-sm);
  color: var(--comic-ink);
  font-family: var(--font-body);
  font-size: 0.875rem;
  box-shadow: 2px 2px 0px var(--comic-ink);
  transition: transform 0.12s ease, box-shadow 0.12s ease, background-color 0.15s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  background: #FFFFFF;
  box-shadow: 4px 4px 0px var(--comic-ink);
  transform: translate(-1px, -1px);
}

.btn-full {
  width: 100%;
}

.success-message {
  color: #065F46;
  background: #D1FAE5;
  border: 2px solid var(--comic-ink);
  border-radius: 6px;
  padding: 0.45rem 0.75rem;
  font-size: 0.82rem;
  margin-top: 0.75rem;
  text-align: center;
  font-weight: 700;
}

.error-message {
  color: #991B1B;
  background: #FEE2E2;
  border: 2px solid var(--comic-ink);
  border-radius: 6px;
  padding: 0.45rem 0.75rem;
  font-size: 0.82rem;
  margin-top: 0.75rem;
  text-align: center;
  font-weight: 700;
}

.contact__info {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.info-card {
  padding: 1rem;
  border-radius: var(--comic-radius-sm);
  border: var(--comic-border);
  box-shadow: var(--comic-shadow);
}

.info-card--yellow {
  background: var(--comic-yellow-soft);
}

.info-card--cyan {
  background: var(--comic-cyan-soft);
}

.info-card h3 {
  font-family: var(--font-comic);
  font-size: 1.2rem;
  letter-spacing: 0.04em;
  margin-bottom: 0.5rem;
  color: var(--comic-ink);
}

.contact-item {
  font-size: 0.875rem;
  font-weight: 700;
  color: var(--comic-ink);
  margin-bottom: 0.75rem;
  overflow-wrap: anywhere;
}

.btn-whatsapp {
  background: var(--comic-green);
  color: var(--comic-ink);
  font-size: 0.95rem;
  padding: 0.5rem 1rem;
}

.btn-whatsapp:hover {
  background: #33EB91;
}

.social-grid {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.social-link {
  font-size: 0.82rem;
  font-weight: 800;
  padding: 0.4rem 0.75rem;
  background: #FFFFFF;
  border-radius: 6px;
  border: 2px solid var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
  color: var(--comic-ink);
}

.social-link:hover {
  background: var(--comic-yellow);
  transform: translate(-1px, -1px);
  box-shadow: 3px 3px 0px var(--comic-ink);
}

@media (min-width: 768px) {
  .section-header {
    margin-bottom: 2.5rem;
  }

  .section-subtitle {
    font-size: 1.05rem;
  }

  .contact__grid {
    grid-template-columns: 1.4fr 1fr;
    padding: 1.75rem;
    gap: 1.75rem;
  }

  .info-card {
    padding: 1.25rem;
  }
}
</style>
