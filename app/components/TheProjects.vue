<template>
  <section id="projects" class="projects">
    <div class="container">
      <div class="section-header">
        <h2 :ref="setRef" class="comic-section-title comic-highlight-bar reveal">Featured Projects</h2>
        <p :ref="setRef" class="section-subtitle reveal stagger-1">
          Real-world solutions I've developed from concept to deployment.
        </p>
      </div>

      <div class="projects__grid">
        <article
          v-for="(project, index) in projects"
          :key="project.id"
          :ref="setRef"
          class="project-card reveal"
          :class="'stagger-' + (index + 2)"
        >
          <div class="project-card__image">
            <img :src="project.image" :alt="project.title" />
            <span class="project-card__badge">PROJECT #0{{ project.id }}</span>
          </div>

          <div class="project-card__content">
            <div class="project-card__tags">
              <span v-for="tag in project.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>

            <h3 class="project-card__title">{{ project.title }}</h3>
            <p class="project-card__description">{{ project.description }}</p>

            <div class="project-card__actions">
              <a :href="project.demo" target="_blank" rel="noopener" class="btn btn-primary btn-sm">Live Demo</a>
              <a :href="project.github" target="_blank" rel="noopener" class="btn btn-secondary btn-sm">Github</a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
const { setRef } = useRevealGroup()

const projects = [
  {
    id: 1,
    title: 'Personal Project',
    description: 'My previous web project showcasing my bussines.',
    image: 'https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?q=80&w=1032&auto=format&fit=crop',
    tags: ['Portfolio', 'Vue', 'Nuxt'],
    demo: 'https://alan-jamlu.vercel.app/',
    github: 'https://github.com/Alanjamlu34'
  }
]
</script>

<style scoped>
.section-header {
  text-align: center;
  margin-bottom: 1.5rem;
}

.section-subtitle {
  font-size: 0.9rem;
  color: var(--comic-text-muted);
  margin-top: 0.65rem;
}

.projects__grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.25rem;
}

.project-card {
  border-radius: var(--comic-radius);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  background: #FFFFFF;
  border: var(--comic-border);
  box-shadow: var(--comic-shadow-lg);
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.project-card:hover {
  transform: translate(-2px, -2px);
  box-shadow: 8px 8px 0px var(--comic-ink);
}

.project-card__image {
  position: relative;
  aspect-ratio: 16 / 9;
  overflow: hidden;
  border-bottom: var(--comic-border);
  background: var(--comic-yellow-soft);
}

.project-card__image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.project-card__badge {
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  background: var(--comic-yellow);
  color: var(--comic-ink);
  font-family: var(--font-comic);
  font-size: 0.8rem;
  letter-spacing: 0.05em;
  padding: 0.15rem 0.5rem;
  border: 2px solid var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
}

.project-card__content {
  padding: 1rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.project-card__tags {
  display: flex;
  gap: 0.4rem;
  margin-bottom: 0.65rem;
  flex-wrap: wrap;
}

.tag {
  font-size: 0.72rem;
  font-weight: 800;
  text-transform: uppercase;
  color: var(--comic-ink);
  background: var(--comic-cyan-soft);
  padding: 0.2rem 0.55rem;
  border-radius: 6px;
  border: 1.5px solid var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
}

.project-card__title {
  font-family: var(--font-comic);
  font-size: 1.35rem;
  letter-spacing: 0.04em;
  margin-bottom: 0.35rem;
  color: var(--comic-ink);
}

.project-card__description {
  font-size: 0.875rem;
  color: var(--comic-text-muted);
  line-height: 1.55;
  margin-bottom: 1rem;
  flex: 1;
}

.project-card__actions {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.6rem;
}

@media (min-width: 768px) {
  .section-header {
    margin-bottom: 2.5rem;
  }

  .section-subtitle {
    font-size: 1.05rem;
  }

  .projects__grid {
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 1.75rem;
  }

  .project-card__content {
    padding: 1.35rem;
  }

  .project-card__title {
    font-size: 1.65rem;
  }

  .project-card__description {
    font-size: 0.98rem;
  }
}
</style>
