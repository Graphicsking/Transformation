<script setup>
import { computed, nextTick, ref } from 'vue'
import {
  ChartNoAxesCombined, CircleCheck, Compass, Globe2,
  GraduationCap, Landmark, Mail, Menu, Phone, PiggyBank, ShieldCheck, Wallet, X,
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

const selectedId = ref('')
const activePriority = computed(() => priorities.find(({ id }) => id === selectedId.value))
const menuOpen = ref(false)
const menuToggle = ref(null)
const emailAction = ref(null)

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
</script>

<template>
  <a class="skip-link" href="#main">Skip to content</a>
  <header id="top" class="site-header" @keydown.esc="menuOpen && closeMenu(true)">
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
        <a href="#planning" @click="closeMenu()">Planning areas</a>
        <a href="#about" @click="closeMenu()">About Elizabeth</a>
        <a class="mobile-contact" href="#contact" @click="closeMenu()">Get in touch</a>
      </nav>

      <a class="button button-header" href="#contact"><Mail :size="16" aria-hidden="true" /> Get in touch</a>
    </div>
  </header>

  <main id="main">
    <section class="hero" aria-labelledby="hero-title">
      <div class="hero-landscape" aria-hidden="true"></div>

      <div class="hero-inner page-width">
        <div class="hero-copy">
          <div class="coverage"><Globe2 :size="15" aria-hidden="true" /> Servicing all 50 states</div>
          <h1 id="hero-title">Build a brighter<br><span>financial future.</span></h1>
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
            <p class="selection-hint" aria-live="polite">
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

    <section id="planning" class="planning-section page-width" aria-labelledby="planning-title">
      <div class="section-intro">
        <p class="eyebrow">Financial planning</p>
        <h2 id="planning-title">Six areas to plan for.</h2>
      </div>

      <ol class="planning-grid" role="list">
        <li v-for="item in priorities" :key="item.id" class="planning-card">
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

    <section id="about" class="about-section page-width" aria-labelledby="about-title">
      <div class="about-card">
        <div class="about-art">
          <img src="/transformation-logo.webp" alt="Transformation. Build, Believe, Become." width="590" height="553" loading="lazy">
        </div>
        <div id="contact" class="about-copy">
          <p class="eyebrow">Licensed Financial Professional</p>
          <h2 id="about-title">Elizabeth<br>Gicharu</h2>
          <p class="about-invite">Let’s talk about your financial goals.</p>
          <address class="contact-links">
            <a :href="`mailto:${email}`"><Mail :size="19" aria-hidden="true" />{{ email }}</a>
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
