<template>
  <section id="about" class="about">
    <div class="container">
      <div class="about__grid">
        <div :ref="setRef" class="about__image-container reveal reveal-left">
          <div class="about__image comic-panel">
            <img src="../public/profile.jpg" alt="Alan Jamlu Profile" class="img-fluid" />
          </div>
          <div class="about__experience">
            <div class="exp-number">2+</div>
            <div class="exp-text">Years Experience</div>
          </div>
        </div>

        <div class="about__content">
          <h2 :ref="setRef" class="comic-section-title comic-highlight-bar reveal stagger-1">About Me</h2>
          <p :ref="setRef" class="about__description reveal stagger-2">
            I'm a Web Developer with a passion for building clean, efficient, and user-friendly web solutions using
            <span class="underline-comic">Nuxt.js</span> and <span class="underline-comic">Vue.js</span>.
            My journey in tech is driven by an obsession with <span class="highlight">Frontend Perfection</span>.
          </p>

          <!-- Stats united in 1 compact row grid -->
          <div class="about__stats">
            <div :ref="setRef" class="stat-item stat-item--yellow reveal reveal-scale stagger-3">
              <span class="stat-value">5+</span>
              <span class="stat-label">Clients</span>
            </div>
            <div :ref="setRef" class="stat-item stat-item--cyan reveal reveal-scale stagger-4">
              <span class="stat-value">12+</span>
              <span class="stat-label">Projects</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const { setRef } = useRevealGroup()
</script>

<style scoped>
.about__grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.75rem;
  align-items: center;
}

.about__image-container {
  position: relative;
  max-width: 240px;
  margin: 0 auto;
  width: 100%;
}

.about__image {
  aspect-ratio: 1;
  overflow: hidden;
  border-radius: var(--comic-radius);
  border: var(--comic-border);
  box-shadow: var(--comic-shadow-lg);
  background: #FFFFFF;
}

.about__image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.about__experience {
  position: absolute;
  bottom: -0.75rem;
  right: -0.5rem;
  padding: 0.5rem 0.85rem;
  background: var(--comic-yellow);
  border: 2.5px solid var(--comic-ink);
  border-radius: var(--comic-radius-sm);
  box-shadow: var(--comic-shadow);
  transform: rotate(2deg);
  text-align: center;
}

.exp-number {
  font-family: var(--font-comic);
  font-size: 1.5rem;
  color: var(--comic-ink);
  line-height: 1;
}

.exp-text {
  font-family: var(--font-body);
  font-size: 0.65rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--comic-ink);
}

.about__content {
  text-align: left;
}

.about__description {
  font-size: 0.9rem; /* 14.4px on mobile */
  color: var(--comic-text-muted);
  margin-top: 1rem;
  margin-bottom: 1.15rem;
  line-height: 1.6;
}

.highlight {
  color: var(--comic-ink);
  font-weight: 800;
}

.underline-comic {
  font-weight: 700;
  color: var(--comic-ink);
  background: var(--comic-cyan-soft);
  padding: 0 0.25rem;
  border-bottom: 2px solid var(--comic-ink);
}

/* 1-row 2-column stats grid */
.about__stats {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}

.stat-item {
  padding: 0.75rem 0.85rem;
  border-radius: var(--comic-radius-sm);
  border: var(--comic-border);
  box-shadow: var(--comic-shadow);
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.stat-item:hover {
  transform: translate(-2px, -2px);
  box-shadow: var(--comic-shadow-lg);
}

.stat-item--yellow {
  background: var(--comic-yellow-soft);
}

.stat-item--cyan {
  background: var(--comic-cyan-soft);
}

.stat-value {
  font-family: var(--font-comic);
  font-size: 1.65rem;
  line-height: 1;
  color: var(--comic-ink);
  margin-bottom: 0.15rem;
}

.stat-label {
  font-family: var(--font-body);
  font-size: 0.72rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--comic-ink);
}

@media (min-width: 768px) {
  .about__grid {
    grid-template-columns: 0.9fr 1.2fr;
    gap: 3rem;
  }

  .about__image-container {
    max-width: 340px;
  }

  .about__experience {
    bottom: -1rem;
    right: -1rem;
    padding: 0.85rem 1.25rem;
  }

  .exp-number {
    font-size: 2.1rem;
  }

  .exp-text {
    font-size: 0.72rem;
  }

  .about__description {
    font-size: 1.05rem;
    margin-top: 1.25rem;
    margin-bottom: 1.5rem;
  }

  .stat-item {
    padding: 1rem 1.25rem;
  }

  .stat-value {
    font-size: 2rem;
  }
}
</style>
