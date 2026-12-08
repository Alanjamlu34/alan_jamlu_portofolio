<template>
  <section id="hero" class="hero">
    <div class="container hero__grid">
      <div class="hero__content">
        <div class="hero__badge hero-anim-badge">
          <span class="pulse"></span>
          <span>Available for new projects</span>
        </div>

        <h1 class="hero__title hero-anim-title">
          Building Scalable <br />
          <span class="hero__title-highlight">Digital Experiences</span>
        </h1>

        <p class="hero__subtitle hero-anim-subtitle">
          I'm <span class="highlight">Alan Jamlu</span>, a Fullstack Web Developer specialized in modern frameworks like
          <span class="underline-comic">Nuxt.js</span> &amp; <span class="underline-comic">Vue.js</span>.
          I help brands turn complex ideas into high-performance, landing pages and web applications.
        </p>

        <div class="hero__cta hero-anim-cta">
          <a href="#projects" class="btn btn-primary">See My Work</a>
          <a href="#about" class="btn btn-secondary">More About Me</a>
        </div>
      </div>

      <div class="hero__image-container hero-anim-image">
        <div class="hero__image comic-panel">
          <img src="../public/images/hero-bg.png" alt="Premium Developer Setup" />
          <div class="hero__caption">FULLSTACK DEV // ISSUE #01</div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding-top: 5.25rem;
  padding-bottom: 2rem;
}

.hero__grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
  align-items: center;
}

.hero__content {
  text-align: left;
}

.hero__badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.35rem 0.85rem;
  font-family: var(--font-body);
  font-size: 0.78rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  border-radius: var(--comic-radius-pill);
  margin-bottom: 0.9rem;
  color: var(--comic-ink);
  border: 2px solid var(--comic-ink);
  background: var(--comic-cyan);
  box-shadow: var(--comic-shadow-sm);
}

.pulse {
  width: 8px;
  height: 8px;
  background: var(--comic-green);
  border: 1.5px solid var(--comic-ink);
  border-radius: 50%;
  animation: pulse-animation 1.8s infinite;
}

@keyframes pulse-animation {
  0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(0, 230, 118, 0.7); }
  70% { transform: scale(1.1); box-shadow: 0 0 0 7px rgba(0, 230, 118, 0); }
  100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(0, 230, 118, 0); }
}

.hero__title {
  font-family: var(--font-comic);
  font-size: 1.875rem; /* 30px on mobile (within 28-32px target) */
  line-height: 1.12;
  letter-spacing: 0.04em;
  margin-bottom: 0.85rem;
  color: var(--comic-ink);
}

.hero__title-highlight {
  display: inline-block;
  background: var(--comic-yellow);
  border: 2px solid var(--comic-ink);
  box-shadow: 3px 3px 0px var(--comic-ink);
  padding: 0.1rem 0.5rem;
  margin-top: 0.25rem;
  transform: rotate(-1deg);
}

.hero__subtitle {
  font-size: 0.9rem; /* 14.4px on mobile (within 14-15px target) */
  color: var(--comic-text-muted);
  margin-bottom: 1.25rem;
  line-height: 1.6;
  max-width: 38rem;
}

.highlight {
  color: var(--comic-ink);
  font-weight: 800;
}

.underline-comic {
  font-weight: 700;
  color: var(--comic-ink);
  background: var(--comic-yellow-soft);
  padding: 0 0.25rem;
  border-bottom: 2px solid var(--comic-ink);
}

.hero__cta {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
  max-width: 380px;
}

.hero__image-container {
  display: flex;
  justify-content: center;
}

.hero__image {
  position: relative;
  width: 100%;
  max-width: 460px;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  border-radius: var(--comic-radius);
  border: var(--comic-border);
  box-shadow: var(--comic-shadow-lg);
  background: var(--comic-yellow);
}

.hero__image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.hero__caption {
  position: absolute;
  bottom: 0.5rem;
  right: 0.5rem;
  background: var(--comic-yellow);
  color: var(--comic-ink);
  font-family: var(--font-comic);
  font-size: 0.82rem;
  letter-spacing: 0.06em;
  padding: 0.2rem 0.55rem;
  border: 2px solid var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
}

@media (min-width: 768px) {
  .hero {
    padding-top: 7rem;
    padding-bottom: 3.5rem;
  }

  .hero__grid {
    grid-template-columns: 1.15fr 1fr;
    gap: 2.5rem;
  }

  .hero__title {
    font-size: clamp(2.5rem, 4.5vw, 3.5rem);
  }

  .hero__subtitle {
    font-size: 1.02rem;
    margin-bottom: 1.75rem;
  }

  .hero__cta {
    display: flex;
    max-width: none;
    gap: 1rem;
  }

  .hero__image {
    aspect-ratio: 4 / 3;
  }
}
</style>
