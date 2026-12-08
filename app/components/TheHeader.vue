<template>
  <header class="header" :class="{ 'header--scrolled': isScrolled }">
    <div class="header__content">
      <a href="#hero" class="header__logo" @click="closeMenu">
        <span class="logo-badge">Alan Jamlu</span>
      </a>

      <nav class="header__nav" :class="{ 'header__nav--active': isMenuOpen }">
        <a href="#hero" class="nav-link" @click="closeMenu">Home</a>
        <a href="#about" class="nav-link" @click="closeMenu">About</a>
        <a href="#skills" class="nav-link" @click="closeMenu">Skills</a>
        <a href="#projects" class="nav-link" @click="closeMenu">Projects</a>
      </nav>

      <div class="header__actions">
        <a href="#contact" class="btn btn-primary btn-sm" @click="closeMenu">Let's Talk</a>
        <button
          class="menu-toggle"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <svg v-if="!isMenuOpen" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.75" stroke-linecap="square">
            <line x1="3" y1="6" x2="21" y2="6"></line>
            <line x1="3" y1="12" x2="21" y2="12"></line>
            <line x1="3" y1="18" x2="21" y2="18"></line>
          </svg>
          <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.75" stroke-linecap="square">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 30
}

const closeMenu = () => {
  isMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.header {
  position: fixed;
  top: 0.65rem;
  left: 50%;
  transform: translateX(-50%);
  width: calc(100% - 1.25rem);
  max-width: 1100px;
  z-index: 1000;
  padding: 0.5rem 0.75rem;
  background: #FFFFFF;
  border: var(--comic-border);
  border-radius: var(--comic-radius);
  box-shadow: var(--comic-shadow);
  transition: padding 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease;
}

.header--scrolled {
  background: var(--comic-paper);
  box-shadow: var(--comic-shadow-lg);
}

.header__content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
}

.header__logo {
  display: inline-flex;
  align-items: center;
}

.logo-badge {
  font-family: var(--font-comic);
  font-size: 1.25rem;
  letter-spacing: 0.05em;
  color: var(--comic-ink);
  background: var(--comic-yellow);
  border: 2px solid var(--comic-ink);
  border-radius: 6px;
  padding: 0.15rem 0.55rem;
  box-shadow: 2px 2px 0px var(--comic-ink);
  transform: rotate(-1.5deg);
  display: inline-block;
  line-height: 1.1;
}

.header__nav {
  display: flex;
  align-items: center;
  gap: 0.35rem;
}

.nav-link {
  font-family: var(--font-body);
  font-size: 0.875rem;
  font-weight: 700;
  color: var(--comic-ink);
  padding: 0.35rem 0.75rem;
  border-radius: 6px;
  border: 2px solid transparent;
  transition: all 0.15s ease;
}

.nav-link:hover {
  background: var(--comic-cyan);
  border-color: var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
  transform: translate(-1px, -1px);
}

.header__actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.menu-toggle {
  display: none;
  align-items: center;
  justify-content: center;
  background: var(--comic-cyan);
  color: var(--comic-ink);
  border: 2px solid var(--comic-ink);
  border-radius: 6px;
  width: 36px;
  height: 36px;
  cursor: pointer;
  box-shadow: 2px 2px 0px var(--comic-ink);
  transition: transform 0.12s ease, box-shadow 0.12s ease;
}

.menu-toggle:active {
  transform: translate(2px, 2px);
  box-shadow: 0px 0px 0px var(--comic-ink);
}

@media (min-width: 768px) {
  .header {
    top: 1rem;
    width: calc(100% - 2.5rem);
    padding: 0.65rem 1.25rem;
  }

  .logo-badge {
    font-size: 1.5rem;
    padding: 0.2rem 0.7rem;
  }
}

@media (max-width: 767px) {
  .menu-toggle {
    display: inline-flex;
  }

  .header__nav {
    position: absolute;
    top: calc(100% + 0.6rem);
    left: 0;
    width: 100%;
    background: #FFFFFF;
    border: var(--comic-border);
    border-radius: var(--comic-radius);
    box-shadow: var(--comic-shadow-lg);
    flex-direction: column;
    align-items: stretch;
    padding: 0.75rem;
    gap: 0.4rem;
    transform: translateY(-10px);
    opacity: 0;
    pointer-events: none;
    transition: all 0.2s ease;
  }

  .header__nav--active {
    transform: translateY(0);
    opacity: 1;
    pointer-events: auto;
  }

  .nav-link {
    padding: 0.55rem 0.75rem;
    font-size: 0.95rem;
    border: 2px solid var(--comic-ink);
    background: var(--comic-paper);
    text-align: center;
  }

  .nav-link:hover,
  .nav-link:active {
    background: var(--comic-yellow);
  }
}
</style>
