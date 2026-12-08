<template>
  <section id="about" class="about">
    <div class="container">
      <!-- LinkedIn Badge at the top -->
      <div :ref="setRef" class="linkedin-badge-wrapper reveal">
        <div class="linkedin-badge-card">
          <div class="linkedin-badge-container">
            <div class="badge-base LI-profile-badge" data-locale="en_US" data-size="medium" data-theme="light" data-type="VERTICAL" data-vanity="paulinus-alan-sanjaya-jamlu" data-version="v1"><a class="badge-base__link LI-simple-link" href="https://id.linkedin.com/in/paulinus-alan-sanjaya-jamlu?trk=profile-badge">Paulinus Alan Sanjaya Jamlu</a></div>
          </div>
        </div>
      </div>

      <!-- About Me grid -->
      <div class="about__grid">
        <div :ref="setRef" class="about__image-container reveal reveal-left">
          <div class="about__image">
            <img src="../public/profile.jpg" alt="Alan Jamlu Profile" class="img-fluid" />
          </div>
          <div class="about__experience">
            <div class="exp-number">2+</div>
            <div class="exp-text">Years Experience</div>
          </div>
        </div>
        <div class="about__content">
          <h2 :ref="setRef" class="section-title text-gradient reveal stagger-1">About Me</h2>
          <p :ref="setRef" class="about__description reveal stagger-2">
            I'm a Web Developer with a passion for building clean, efficient, and user-friendly web solutions using <span class="underline">Nuxt.js</span> and <span class="underline">Vue.js</span>. My journey in tech is driven by an obsession with <span class="highlight">Frontend Perfection</span>.
          </p>
          <div class="about__stats">
            <div :ref="setRef" class="stat-item stat-item--lavender reveal reveal-scale stagger-3">
              <span class="stat-label">Clients</span>
              <span class="stat-value">5+</span>
            </div>
            <div :ref="setRef" class="stat-item stat-item--orange reveal reveal-scale stagger-4">
              <span class="stat-label">Projects</span>
              <span class="stat-value">12+</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, nextTick } from 'vue'

const { setRef } = useRevealGroup()

onMounted(() => {
  // Re-initialize LinkedIn badge script after component mounts
  // The script needs to be re-executed for the badge to render in SPA navigation
  nextTick(() => {
    const existingScript = document.querySelector('script[src*="platform.linkedin.com/badges"]')
    if (existingScript) {
      existingScript.remove()
    }
    // Remove any previously rendered badge iframes to force re-render
    const badgeContainer = document.querySelector('.LI-profile-badge')
    if (badgeContainer) {
      const iframes = badgeContainer.querySelectorAll('iframe')
      iframes.forEach(iframe => iframe.remove())
      badgeContainer.classList.remove('LI-profile-badge--rendered')
    }
    const script = document.createElement('script')
    script.src = 'https://platform.linkedin.com/badges/js/profile.js'
    script.async = true
    script.defer = true
    script.type = 'text/javascript'
    document.body.appendChild(script)
  })
})
</script>

<style scoped>
/* LinkedIn Badge */
.linkedin-badge-wrapper {
  display: flex;
  justify-content: center;
  margin-bottom: 3.5rem;
}

.linkedin-badge-card {
  background: rgba(255, 255, 255, 0.85);
  border-radius: var(--clay-radius);
  box-shadow: var(--clay-shadow-out), var(--clay-shadow-in);
  border: 1.5px solid rgba(0, 119, 181, 0.12);
  padding: 1.5rem 2rem;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.linkedin-badge-card:hover {
  transform: translateY(-6px) scale(1.02);
  box-shadow: var(--clay-shadow-deep), var(--clay-shadow-in);
  border-color: rgba(0, 119, 181, 0.25);
}

.linkedin-badge-container {
  display: flex;
  justify-content: center;
  min-height: 250px;
}

/* About Grid */
.about__grid {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 4rem;
  align-items: center;
}

.about__image-container {
  position: relative;
}

.about__image {
  aspect-ratio: 1;
  overflow: hidden;
  border-radius: var(--clay-radius);
  box-shadow: var(--clay-shadow-deep), var(--clay-shadow-in);
  border: 2px solid rgba(255, 255, 255, 0.7);
  transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.about__image:hover {
  transform: translateY(-10px) scale(1.02) rotate(-0.5deg);
  box-shadow: 20px 20px 40px rgba(0, 0, 0, 0.12), var(--clay-shadow-in);
  border-color: var(--lavender);
}

.about__image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.about__experience {
  position: absolute;
  bottom: -2rem;
  right: -1rem;
  padding: 1.5rem 2rem;
  background: var(--mint-soft);
  border-radius: var(--clay-radius);
  box-shadow: var(--clay-shadow-out), var(--clay-shadow-in);
  border: 1.5px solid rgba(126, 249, 255, 0.3);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.about__experience:hover {
  transform: translateY(-4px) scale(1.05);
  box-shadow: var(--clay-shadow-deep), var(--clay-shadow-in);
}

.exp-number {
  font-size: 2.5rem;
  font-weight: 800;
  color: #0b4f52;
  line-height: 1;
}

.exp-text {
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #0b4f52;
}

.section-title {
  font-size: clamp(2.25rem, 4vw, 3rem);
  font-weight: 800;
  margin-bottom: 2rem;
}

.about__description {
  font-size: 1.1rem;
  color: var(--text-secondary);
  margin-bottom: 1.5rem;
  line-height: 1.8;
}

.highlight {
  color: var(--text-primary);
  font-weight: 700;
}

.underline {
  border-bottom: 2.5px solid var(--accent-primary);
  display: inline-block;
  padding-bottom: 1px;
}

.about__stats {
  display: flex;
  gap: 1.5rem;
  margin-top: 2.5rem;
}

.stat-item {
  padding: 1.25rem 1.75rem;
  border-radius: var(--clay-radius-sm);
  flex: 1;
  text-align: center;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  box-shadow: var(--clay-shadow-out), var(--clay-shadow-in);
  border: 1.5px solid transparent;
}

.stat-item--lavender {
  background: var(--lavender-soft);
  border-color: rgba(230, 230, 250, 0.5);
}

.stat-item--orange {
  background: var(--orange-soft);
  border-color: rgba(255, 179, 71, 0.3);
}

.stat-item:hover {
  transform: translateY(-6px) scale(1.06);
  box-shadow: var(--clay-shadow-deep), var(--clay-shadow-in);
}

.stat-label {
  display: block;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--text-secondary);
  text-transform: uppercase;
  margin-bottom: 0.3rem;
  letter-spacing: 0.5px;
}

.stat-value {
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--text-primary);
}

.stat-item--lavender .stat-label,
.stat-item--lavender .stat-value { color: #4b4b8b; }

.stat-item--orange .stat-label,
.stat-item--orange .stat-value { color: #7b4300; }

@media (max-width: 992px) {
  .about__grid {
    grid-template-columns: 1fr;
    gap: 4rem;
  }
}
</style>
