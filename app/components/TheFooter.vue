<template>
  <footer class="footer">
    <div :ref="setRef" class="container footer__content reveal">
      <div class="footer__brand">
        <h2 class="footer__logo">Alan Jamlu</h2>
        <p>I build solutions that solve business problems and provide delightful user experiences.</p>
      </div>

      <div class="footer__socials">
        <a href="https://www.linkedin.com/in/paulinus-alan-sanjaya-jamlu/" target="_blank" rel="noopener" class="social-pill" title="LinkedIn">LinkedIn</a>
        <a href="https://github.com/Alanjamlu34" target="_blank" rel="noopener" class="social-pill" title="Github">Github</a>
        <a href="https://letterboxd.com/tisian/" target="_blank" rel="noopener" class="social-pill" title="Letterboxd">Letterboxd</a>
      </div>
    </div>

    <!-- Comic Book "Editor's Note" Box -->
    <div :ref="setRef" class="container footer__note reveal stagger-1">
      <div class="editors-note">
        <div class="editors-note__badge">EDITOR'S NOTE!</div>
        <h3 class="editors-note__title">Service Focus &amp; Important Note</h3>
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
  padding: 2.25rem 0 4.5rem;
  background: var(--comic-paper-alt);
  border-top: var(--comic-border);
  position: relative;
}

.footer__content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1.15rem;
  margin-bottom: 1.5rem;
}

.footer__brand {
  max-width: 420px;
}

.footer__logo {
  font-family: var(--font-comic);
  font-size: 1.65rem;
  letter-spacing: 0.05em;
  display: inline-block;
  background: var(--comic-yellow);
  border: 2px solid var(--comic-ink);
  box-shadow: 3px 3px 0px var(--comic-ink);
  padding: 0.15rem 0.65rem;
  margin-bottom: 0.65rem;
  transform: rotate(-1deg);
}

.footer__brand p {
  color: var(--comic-text-muted);
  font-size: 0.875rem;
  line-height: 1.55;
  margin: 0;
}

.footer__socials {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
  justify-content: center;
}

.social-pill {
  font-weight: 800;
  font-size: 0.82rem;
  color: var(--comic-ink);
  padding: 0.4rem 0.85rem;
  border-radius: 6px;
  background: #FFFFFF;
  border: 2px solid var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
}

.social-pill:hover {
  background: var(--comic-cyan);
  transform: translate(-1px, -1px);
  box-shadow: 3px 3px 0px var(--comic-ink);
}

/* ── Editor's Note Comic Caption Box ── */
.footer__note {
  margin-bottom: 1.5rem;
}

.editors-note {
  position: relative;
  max-width: 720px;
  margin: 0 auto;
  padding: 1.35rem 1rem 1rem;
  background: #FFFFFF;
  border: var(--comic-border);
  border-radius: var(--comic-radius-sm);
  box-shadow: var(--comic-shadow);
}

.editors-note__badge {
  position: absolute;
  top: -0.75rem;
  left: 0.85rem;
  background: var(--comic-yellow);
  color: var(--comic-ink);
  font-family: var(--font-comic);
  font-size: 0.88rem;
  letter-spacing: 0.06em;
  padding: 0.12rem 0.6rem;
  border: 2px solid var(--comic-ink);
  box-shadow: 2px 2px 0px var(--comic-ink);
  transform: rotate(-1.5deg);
}

.editors-note__title {
  font-family: var(--font-comic-note);
  font-size: 0.98rem;
  font-weight: 700;
  color: var(--comic-ink);
  margin: 0 0 0.4rem;
}

.editors-note p {
  font-family: var(--font-comic-note);
  color: var(--comic-text-muted);
  font-size: 0.85rem;
  margin: 0 0 0.4rem;
  line-height: 1.45;
}

.editors-note p:last-child {
  margin-bottom: 0;
}

.footer__bottom {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  text-align: center;
  padding-top: 1.25rem;
  border-top: 2px dashed var(--comic-ink);
  color: var(--comic-text-muted);
  font-size: 0.82rem;
  font-weight: 600;
}

.footer__bottom p {
  margin: 0;
}

.footer__links {
  display: flex;
  justify-content: center;
  gap: 1.25rem;
}

.footer__links a:hover {
  color: var(--comic-ink);
  text-decoration: underline;
}

@media (min-width: 768px) {
  .footer {
    padding: 3.5rem 0 2.5rem;
  }

  .footer__content {
    flex-direction: row;
    justify-content: space-between;
    text-align: left;
    margin-bottom: 2.25rem;
  }

  .editors-note {
    padding: 1.6rem 1.5rem 1.25rem;
  }

  .editors-note__title {
    font-size: 1.1rem;
  }

  .editors-note p {
    font-size: 0.94rem;
  }

  .footer__bottom {
    flex-direction: row;
    justify-content: space-between;
    text-align: left;
    padding-top: 1.5rem;
  }
}
</style>
