<template>
  <div class="app-wrapper">
    <TheHeader />
    <main>
      <TheHero />
      <TheAboutMe />
      <TheTechStack />
      <TheProjects />
      <TheContact />
    </main>
    <TheFooter />
    <TheChat />
    <AnonMessagePopup />
  </div>
</template>

<script setup>
import '~/assets/css/main.css'

// Meta tags for SEO
useHead({
  title: 'Alan Jamlu | Fullstack Web Developer',
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    { name: 'description', content: 'Portfolio of Alan Jamlu, a Fullstack Web Developer specializing in Nuxt.js, Vue.js, and modern JavaScript applications.' },
    { name: 'keywords', content: 'Alan Jamlu, Web Developer, Fullstack, Nuxt.js, Vue.js, JavaScript, Portfolio' }
  ],
  link: [
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' }
  ],
  script: [
    {
      src: 'https://platform.linkedin.com/badges/js/profile.js',
      async: true,
      defer: true,
      type: 'text/javascript'
    }
  ]
})
</script>

<style>
.app-wrapper {
  overflow-x: hidden;
  position: relative;
  min-height: 100vh;
  z-index: 0;
  background-color: var(--comic-paper);
  background-image: radial-gradient(rgba(0, 0, 0, 0.085) 1px, transparent 1px);
  background-size: 14px 14px;
}

/* Custom scrollbar — comic ink style */
::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background: var(--comic-paper);
  border-left: 2px solid var(--comic-ink);
}

::-webkit-scrollbar-thumb {
  background: var(--comic-yellow);
  border: 2px solid var(--comic-ink);
}

::-webkit-scrollbar-thumb:hover {
  background: var(--comic-cyan);
}
</style>
