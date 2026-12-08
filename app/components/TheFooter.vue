<template>
  <footer class="footer">
    <div :ref="setRef" class="container footer__content reveal">
      <div class="footer__brand">
        <h2 class="text-gradient">Alan Jamlu</h2>
        <p>I build solutions that solve business problems and provide delightful user experiences.</p>
      </div>
      <div class="footer__socials">
        <a href="https://www.linkedin.com/in/paulinus-alan-sanjaya-jamlu/" target="_blank" class="social-pill" title="LinkedIn">LinkedIn</a>
        <a href="https://github.com/Alanjamlu34" target="_blank" class="social-pill" title="Github">Github</a>
        <a href="https://letterboxd.com/tisian/" target="_blank" class="social-pill" title="Letterboxd">Letterboxd</a>
      </div>
    </div>
    <div :ref="setRef" class="container footer__note reveal stagger-1">
      <div class="important-note">
        <h3>Service Focus & Important Note</h3>
        <p>
          I build websites ranging from <strong>one-page static sites</strong> to small- and medium-sized full-stack web applications.
        </p>
        <p>
          <em>Please note:</em> I do not take on large-scale web applications. Their complexity and deployment needs fall outside my current scope.
        </p>
      </div>
    </div>
    <div :ref="setRef" class="footer__bottom container reveal stagger-2">
      <p>&copy; 2026 Alan Jamlu. All rights reserved.</p>
      <div class="footer__links">
        <a href="#">Privacy Policy</a>
        <a href="#">Terms of Service</a>
      </div>
    </div>
  </footer>
</template>

<script setup>
const { setRef } = useRevealGroup()
</script>

<style scoped>
.footer {
  padding: 6rem 0 3rem;
  background: linear-gradient(180deg, var(--bg-primary), rgba(230, 230, 250, 0.2));
  border-top: none;
  position: relative;
}

.footer__content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 4rem;
}

.footer__brand {
  max-width: 400px;
}

.footer__brand h2 {
  font-size: 2rem;
  font-weight: 800;
  margin-bottom: 1rem;
}

.footer__brand p {
  color: var(--text-secondary);
  font-size: 1rem;
  line-height: 1.7;
}

.footer__socials {
  display: flex;
  gap: 1rem;
}

.social-pill {
  font-weight: 600;
  font-size: 0.9rem;
  color: var(--text-secondary);
  padding: 0.6rem 1.3rem;
  border-radius: var(--clay-radius-pill);
  background: white;
  box-shadow: var(--clay-shadow-out), var(--clay-shadow-in);
  border: 1.5px solid rgba(255, 255, 255, 0.7);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.social-pill:hover {
  transform: translateY(-4px) scale(1.06);
  color: var(--accent-primary);
  box-shadow: var(--clay-shadow-deep), var(--clay-shadow-in);
  background: var(--lavender-soft);
}

.footer__note {
  margin-bottom: 3rem;
}

.important-note {
  padding: 2rem 2.5rem;
  border-radius: var(--clay-radius);
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1.5px solid rgba(255, 255, 255, 0.7);
  box-shadow: var(--clay-shadow-deep), var(--clay-shadow-in);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  max-width: 800px;
  margin: 0 auto;
}

.important-note:hover {
  transform: translateY(-4px) scale(1.01);
  box-shadow: 20px 20px 45px rgba(0, 0, 0, 0.1), var(--clay-shadow-in);
}

.important-note h3 {
  font-size: 1.1rem;
  color: var(--accent-primary);
  margin-bottom: 0.75rem;
  font-weight: 700;
}

.important-note p {
  color: var(--text-secondary);
  font-size: 0.92rem;
  margin-bottom: 0.5rem;
  line-height: 1.6;
}

.important-note p:last-child {
  margin-bottom: 0;
}

.footer__bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 3rem;
  border-top: 1.5px solid rgba(255, 255, 255, 0.5);
  color: var(--text-secondary);
  font-size: 0.9rem;
}

.footer__links {
  display: flex;
  gap: 2rem;
}

.footer__links a {
  color: var(--text-secondary);
  transition: color 0.3s ease;
}

.footer__links a:hover {
  color: var(--accent-primary);
}

@media (max-width: 768px) {
  .footer__content {
    flex-direction: column;
    text-align: center;
    gap: 3rem;
  }
  
  .footer__bottom {
    flex-direction: column;
    gap: 1.5rem;
    text-align: center;
  }
}

@media (max-width: 480px) {
  .footer {
    padding: 3rem 0 2rem;
  }

  .footer__content {
    gap: 1.5rem;
    margin-bottom: 2rem;
  }

  .footer__brand h2 {
    font-size: 1.75rem;
  }

  .footer__socials {
    gap: 0.5rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  .social-pill {
    padding: 0.5rem 0.9rem;
  }

  .important-note {
    padding: 1.25rem;
  }

  .footer__note {
    margin-bottom: 2rem;
  }

  .footer__bottom {
    padding-top: 2rem;
  }

  .footer__links {
    gap: 1rem;
  }
}
</style>
