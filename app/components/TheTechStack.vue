<template>
  <section id="skills" class="skills">
    <div class="container">
      <div class="section-header">
        <h2 :ref="setRef" class="comic-section-title comic-highlight-bar reveal">Tech Stack</h2>
        <p :ref="setRef" class="section-subtitle reveal stagger-1">
          The tools and technologies I use to bring ideas to life.
        </p>
      </div>

      <div class="skills__grid">
        <div
          v-for="(skill, index) in skills"
          :key="skill.name"
          :ref="setRef"
          class="skill-card reveal reveal-scale"
          :class="['skill-card--' + skill.tint, 'stagger-' + (index + 2)]"
        >
          <div class="skill-card__icon-wrap">
            <img :src="skill.iconUrl" :alt="skill.name" class="skill-card__icon-img" />
          </div>
          <h3 class="skill-card__name">{{ skill.name }}</h3>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const { setRef } = useRevealGroup()

const skills = [
  { name: 'JavaScript (Vue/Nuxt)', tint: 'yellow', iconUrl: 'https://images.unsplash.com/photo-1633356122544-f134324a6cee?w=200&h=200&fit=crop' },
  { name: 'Python (Flask)', tint: 'cyan', iconUrl: 'https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Python-logo-notext.svg/500px-Python-logo-notext.svg.png' },
  { name: 'MySQL', tint: 'cream', iconUrl: 'https://www.liblogo.com/img-logo/my425m198-mysql-logo-mysql-logo-free-icon-of-vector-logo.png' },
  { name: 'Tensorflow', tint: 'pink', iconUrl: 'https://upload.wikimedia.org/wikipedia/commons/thumb/a/ab/TensorFlow_logo.svg/1280px-TensorFlow_logo.svg.png' },
]
</script>

<style scoped>
.section-header {
  text-align: center;
  margin-bottom: 1.5rem;
}

.section-subtitle {
  font-size: 0.9rem; /* 14.4px on mobile */
  color: var(--comic-text-muted);
  margin-top: 0.65rem;
}

/* Always 2 columns on mobile */
.skills__grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}

.skill-card {
  padding: 0.95rem 0.65rem;
  border-radius: var(--comic-radius);
  border: var(--comic-border);
  box-shadow: var(--comic-shadow);
  text-align: center;
  background: #FFFFFF;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.skill-card:hover {
  transform: translate(-2px, -2px);
  box-shadow: var(--comic-shadow-lg);
}

.skill-card--yellow {
  background: var(--comic-yellow-soft);
}

.skill-card--cyan {
  background: var(--comic-cyan-soft);
}

.skill-card--cream {
  background: #FFF9E6;
}

.skill-card--pink {
  background: var(--comic-pink-soft);
}

.skill-card__icon-wrap {
  width: 48px;
  height: 48px;
  margin: 0 auto 0.65rem;
  border-radius: 8px;
  overflow: hidden;
  background: #FFFFFF;
  border: 2px solid var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6px;
}

.skill-card__icon-img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.skill-card__name {
  font-family: var(--font-body);
  font-size: 0.85rem;
  font-weight: 800;
  color: var(--comic-ink);
  line-height: 1.25;
}

@media (min-width: 768px) {
  .section-header {
    margin-bottom: 2.5rem;
  }

  .section-subtitle {
    font-size: 1.05rem;
  }

  .skills__grid {
    grid-template-columns: repeat(4, 1fr);
    gap: 1.25rem;
  }

  .skill-card {
    padding: 1.5rem 1rem;
  }

  .skill-card__icon-wrap {
    width: 64px;
    height: 64px;
    margin-bottom: 1rem;
  }

  .skill-card__name {
    font-size: 1rem;
  }
}
</style>
