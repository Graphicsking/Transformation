<script setup>
import { computed, nextTick, onMounted, onUnmounted, ref } from 'vue'
import {
  ChartNoAxesCombined, CircleCheck, Compass, Globe2,
  GraduationCap, Landmark, Mail, Menu, Pause, Phone, PiggyBank, Play, Plus, ShieldCheck, Wallet, X,
} from 'lucide-vue-next'

const email = 'wealth.transformation@outlook.com'
const phone = '+1 (978) 758-4747'
const phoneLink = 'tel:+19787584747'
const priorities = [
  { id: 'cash-flow', title: 'Increase Cash Flow', icon: Wallet, details: ['Earn additional income', 'Manage expenses'] },
  { id: 'college', title: 'College Planning', icon: GraduationCap, details: ["Prepare for your children's future"] },
  { id: 'emergency', title: 'Emergency Fund', icon: PiggyBank, details: ['Save 3–6 months of income', 'Prepare for unexpected expenses'] },
  { id: 'protection', title: 'Proper Protection', icon: ShieldCheck, details: ['Protect against loss of income', 'Safeguard family assets'] },
  { id: 'build', title: 'Build Wealth', icon: ChartNoAxesCombined, details: ['Outpace inflation and reduce taxes', 'Get professional money management'] },
  { id: 'preserve', title: 'Preserve Wealth', icon: Landmark, details: ['Minimize taxation', 'Build a lasting family legacy'] },
]

const steps = [
  { title: 'Pick a priority', description: 'Choose the planning area you’d like to focus on first.' },
  { title: 'Personalize your email', description: 'Open a draft with your chosen topic. Add a goal or question you’d like to discuss.' },
  { title: 'Start the conversation', description: 'Send your note to Elizabeth, or give her a call if you prefer to talk.' },
]

const questions = [
  { question: 'What can I talk to Elizabeth about?', answer: 'You can ask about cash flow, college planning, emergency savings, protecting your income and assets, building wealth, or preserving wealth for your family.' },
  { question: 'Do I need to pick a priority before reaching out?', answer: 'You can email or call Elizabeth anytime. Choosing a priority adds the topic to your email draft, and you can mention any other topics you’d like to discuss.' },
  { question: 'What should I include in my first message?', answer: 'Share the goal you’re working toward and one question you’d like to discuss first.' },
  { question: 'Can I reach out from anywhere in the United States?', answer: 'Yes. Elizabeth serves clients in all 50 states.' },
]

const selectedId = ref('')
const activePriority = computed(() => priorities.find(({ id }) => id === selectedId.value))
const menuOpen = ref(false)
const menuToggle = ref(null)
const emailAction = ref(null)
const prefersReducedMotion = ref(true)
const motionOverride = ref(null)
const heroMotion = computed(() => motionOverride.value ?? (prefersReducedMotion.value ? 'off' : 'playing'))
let motionPreference
let revealObserver

function updateMotionPreference(event) {
  prefersReducedMotion.value = event.matches
  motionOverride.value = null
}

function toggleHeroMotion() {
  motionOverride.value = heroMotion.value === 'playing' ? 'paused' : 'playing'
}

onMounted(() => {
  motionPreference = window.matchMedia('(prefers-reduced-motion: reduce)')
  updateMotionPreference(motionPreference)
  motionPreference.addEventListener?.('change', updateMotionPreference)

  if (!window.IntersectionObserver || prefersReducedMotion.value) return

  revealObserver = new IntersectionObserver(entries => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue
      entry.target.classList.add('is-revealed')
      revealObserver.unobserve(entry.target)
    }
  }, { threshold: 0.1 })

  document.querySelectorAll('[data-reveal]').forEach(element => revealObserver.observe(element))
})

onUnmounted(() => {
  motionPreference?.removeEventListener?.('change', updateMotionPreference)
  revealObserver?.disconnect()
})

const emailLink = computed(() => {
  const subject = activePriority.value
    ? `Financial planning inquiry: ${activePriority.value.title}`
    : 'Financial planning inquiry'
  const body = activePriority.value
    ? `Hi Elizabeth,\n\nI'd like to talk about my financial planning priority: ${activePriority.value.title}.\n\nThank you.`
    : "Hi Elizabeth,\n\nI'd like to talk about my financial planning priorities.\n\nThank you."
  return `mailto:${email}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
})

function togglePriority(id) {
  selectedId.value = selectedId.value === id ? '' : id
}

async function chooseFromCard(id) {
  selectedId.value = id
  await nextTick()
  emailAction.value.focus({ preventScroll: true })
  document.getElementById('priority').scrollIntoView({ block: 'start' })
}

function closeMenu(restoreFocus = false) {
  menuOpen.value = false
  if (restoreFocus) menuToggle.value?.focus()
}

function navigateFromMenu(event) {
  if (!menuOpen.value) return
  const target = document.getElementById(event.currentTarget.hash.slice(1))
  closeMenu()
  target?.focus({ preventScroll: true })
}
</script>

<template>
  <div id="top"></div>
  <a class="skip-link" href="#main">Skip to content</a>
  <header class="site-header" @keydown.esc="menuOpen && closeMenu(true)">
    <div class="header-inner page-width">
      <a class="brand" href="#top" aria-label="Transformation home" @click="closeMenu()">
        <img src="/transformation-mark.webp" width="34" height="34" alt="">
        <span>Transformation</span>
      </a>

      <button
        ref="menuToggle"
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        aria-controls="site-navigation"
        :aria-label="menuOpen ? 'Close menu' : 'Open menu'"
        @click="menuOpen = !menuOpen"
      >
        <X v-if="menuOpen" :size="23" aria-hidden="true" />
        <Menu v-else :size="23" aria-hidden="true" />
      </button>

      <nav id="site-navigation" :class="['site-nav', { 'is-open': menuOpen }]" aria-label="Main navigation">
        <a href="#planning" @click="navigateFromMenu">Planning areas</a>
        <a href="#how-it-works" @click="navigateFromMenu">How it works</a>
        <a href="#faq" @click="navigateFromMenu">FAQ</a>
        <a href="#about" @click="navigateFromMenu">About Elizabeth</a>
        <a class="mobile-contact" href="#contact" @click="navigateFromMenu">Get in touch</a>
      </nav>

      <a class="button button-outline header-contact" href="#contact"><Mail :size="16" aria-hidden="true" /> Get in touch</a>
    </div>
  </header>

  <main id="main" tabindex="-1">
    <section class="hero" :data-motion="heroMotion" aria-labelledby="hero-title">
      <div class="hero-landscape" aria-hidden="true"></div>
      <div class="hero-lightfield" aria-hidden="true"></div>

      <div class="hero-inner page-width">
        <div class="hero-copy">
          <div class="hero-meta">
            <div class="coverage"><Globe2 :size="15" aria-hidden="true" /> Servicing all 50 states</div>
            <button class="motion-toggle" type="button" @click="toggleHeroMotion">
              <Pause v-if="heroMotion === 'playing'" :size="15" aria-hidden="true" />
              <Play v-else :size="15" aria-hidden="true" />
              {{ heroMotion === 'playing' ? 'Pause motion' : 'Play motion' }}
            </button>
          </div>
          <h1 id="hero-title">Build a brighter<br><span class="hero-headline-accent">financial future.</span></h1>
          <div class="hero-accent-line" aria-hidden="true"></div>
          <p>Meet Elizabeth Gicharu, Licensed Financial Professional.<br class="desktop-break"> Let’s build a plan around what matters most to you.</p>
        </div>

        <section id="priority" class="priority-panel" aria-labelledby="priority-title">
          <div class="priority-heading">
            <span class="icon-tile heading-icon"><Compass :size="23" :stroke-width="1.65" aria-hidden="true" /></span>
            <div>
              <h2 id="priority-title">What’s Most Important to You?</h2>
              <p>Let’s identify your top priority for financial planning.</p>
            </div>
          </div>

          <div class="priority-options" role="group" aria-label="Choose a financial planning priority">
            <button
              v-for="item in priorities"
              :key="item.id"
              type="button"
              class="priority-option"
              :aria-pressed="selectedId === item.id"
              @click="togglePriority(item.id)"
            >
              <component :is="item.icon" :size="16" :stroke-width="1.7" aria-hidden="true" />
              {{ item.title }}
            </button>
          </div>

          <div class="priority-actions">
            <p class="selection-hint" aria-live="polite" aria-atomic="true">
              <CircleCheck v-if="activePriority" :size="16" aria-hidden="true" />
              {{ activePriority ? `Selected: ${activePriority.title}` : 'Choose one topic to personalize your email.' }}
            </p>
            <a ref="emailAction" class="button button-gold" :href="emailLink">
              <Mail :size="17" aria-hidden="true" /> Email Elizabeth
            </a>
          </div>
        </section>

        <a class="explore-link" href="#planning">
          Explore planning areas
        </a>
      </div>
    </section>

    <section id="planning" class="planning-section page-width" aria-labelledby="planning-title" tabindex="-1">
      <div class="section-intro" data-reveal>
        <p class="eyebrow">Financial planning</p>
        <h2 id="planning-title">Six areas to plan for.</h2>
      </div>

      <ol class="planning-grid" role="list">
        <li v-for="item in priorities" :key="item.id" class="planning-card" data-reveal>
          <span class="icon-tile"><component :is="item.icon" :size="24" :stroke-width="1.65" aria-hidden="true" /></span>
          <h3>{{ item.title }}</h3>
          <ul class="planning-details">
            <li v-for="detail in item.details" :key="detail">{{ detail }}</li>
          </ul>
          <button
            class="card-action"
            type="button"
            :aria-label="`Choose ${item.title} as your priority`"
            @click="chooseFromCard(item.id)"
          >
            Choose this priority
          </button>
        </li>
      </ol>
    </section>

    <section id="how-it-works" class="process-section page-width" aria-labelledby="process-title" tabindex="-1">
      <div class="process-shell">
        <div class="section-intro" data-reveal>
          <p class="eyebrow">How it works</p>
          <h2 id="process-title">Start with what matters to you.</h2>
          <a class="button button-outline" href="#priority"><Compass :size="17" aria-hidden="true" /> Choose a priority</a>
        </div>

        <ol class="process-steps" role="list">
          <li v-for="(step, index) in steps" :key="step.title" data-reveal>
            <span class="step-number" aria-hidden="true">{{ index + 1 }}</span>
            <div>
              <h3>{{ step.title }}</h3>
              <p>{{ step.description }}</p>
            </div>
          </li>
        </ol>
      </div>
    </section>

    <section id="faq" class="faq-section page-width" aria-labelledby="faq-title" tabindex="-1">
      <div class="section-intro" data-reveal>
        <h2 id="faq-title">Frequently asked questions</h2>
      </div>
      <div class="faq-list">
        <details v-for="item in questions" :key="item.question" name="planning-faq" class="faq-item" data-reveal>
          <summary>
            {{ item.question }}
            <Plus :size="20" aria-hidden="true" />
          </summary>
          <p class="faq-answer">{{ item.answer }}</p>
        </details>
      </div>
    </section>

    <section id="about" class="about-section page-width" aria-labelledby="about-title" tabindex="-1">
      <div class="about-card" data-reveal>
        <div class="about-art">
          <img src="/transformation-logo.webp" alt="Transformation. Build, Believe, Become." width="590" height="553" loading="lazy">
        </div>
        <div id="contact" class="about-copy" tabindex="-1">
          <p class="eyebrow">Licensed Financial Professional</p>
          <h2 id="about-title">Elizabeth<br>Gicharu</h2>
          <p class="about-invite">Let’s talk about your financial goals.</p>
          <address class="contact-links">
            <a :href="`mailto:${email}`"><Mail :size="19" aria-hidden="true" /><span>{{ email }}</span></a>
            <a :href="phoneLink"><Phone :size="19" aria-hidden="true" />{{ phone }}</a>
          </address>
          <p class="about-coverage"><Globe2 :size="16" aria-hidden="true" /> Servicing all 50 states</p>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="footer-inner page-width">
      <a class="brand" href="#top" aria-label="Transformation, back to top">
        <img src="/transformation-mark.webp" width="30" height="30" alt="">
        <span>Transformation</span>
      </a>
      <p>Build, Believe, Become.</p>
      <a class="footer-contact" href="#contact">Get in touch</a>
    </div>
  </footer>
</template>
