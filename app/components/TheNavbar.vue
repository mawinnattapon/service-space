<script setup lang="ts">
const props = defineProps<{ activeModule: string }>()
const emit = defineEmits<{ (e: 'update:activeModule', value: string): void }>()

const mobileOpen = ref(false)

const navItems = [
  { id: 'home',        label: 'HOME' },
  { id: 'ordering',   label: 'ORDER DINING' },
  { id: 'maintenance',label: 'REPORT ISSUE' },
  { id: 'services',   label: 'SERVICES' },
  { id: 'checkout',   label: 'CHECKOUT' },
]

const bottomItems = [
  { id: 'home',        label: 'Home',     icon: 'home' },
  { id: 'ordering',   label: 'Dining',   icon: 'dining' },
  { id: 'maintenance',label: 'Report',   icon: 'wrench' },
  { id: 'services',   label: 'Services', icon: 'star' },
  { id: 'checkout',   label: 'Checkout', icon: 'cart' },
]

function setModule(id: string) {
  emit('update:activeModule', id)
  mobileOpen.value = false
}
</script>

<template>
  <header class="navbar">
    <!-- Top chrome bar -->
    <div class="navbar-inner">

      <!-- ── Logo Emblem ── -->
      <button class="logo-btn" @click="setModule('home')">
        <span class="logo-emblem">
          <svg width="28" height="28" viewBox="0 0 28 28" fill="none">
            <!-- Outer diamond -->
            <path d="M14 2 L26 10 L22 26 L6 26 L2 10 Z"
              fill="none" stroke="url(#g1)" stroke-width="1.2"/>
            <!-- Inner diamond -->
            <path d="M14 7 L21 11.5 L18.5 21 L9.5 21 L7 11.5 Z"
              fill="rgba(201,168,76,0.07)" stroke="url(#g1)" stroke-width="0.8"/>
            <!-- Center gem -->
            <path d="M14 11 L17.5 13.5 L16 18 L12 18 L10.5 13.5 Z"
              fill="url(#g1)"/>
            <!-- Top crown points -->
            <path d="M14 2 L14 5 M2 10 L5 11 M26 10 L23 11"
              stroke="url(#g1)" stroke-width="1.2" stroke-linecap="round"/>
            <defs>
              <linearGradient id="g1" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%"   stop-color="#7A5010"/>
                <stop offset="40%"  stop-color="#C9A84C"/>
                <stop offset="65%"  stop-color="#F0D888"/>
                <stop offset="100%" stop-color="#7A5010"/>
              </linearGradient>
            </defs>
          </svg>
        </span>
        <span class="logo-text">
          <span class="logo-brand">SPACE</span>
          <span class="logo-sub">LUXURY RESORT</span>
        </span>
      </button>

      <!-- ── Desktop Nav ── -->
      <nav class="navbar-links">
        <template v-for="(item, i) in navItems" :key="item.id">
          <span v-if="i > 0" class="nav-sep" aria-hidden="true" />
          <button
            class="nav-link"
            :class="{ active: activeModule === item.id }"
            @click="setModule(item.id)"
          >
            {{ item.label }}
          </button>
        </template>
      </nav>

      <!-- ── Right Actions ── -->
      <div class="navbar-actions">
        <button class="icon-btn" title="Notifications">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
            <path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/>
            <path d="M13.73 21a2 2 0 0 1-3.46 0"/>
          </svg>
          <span class="notif-dot" />
        </button>
        <button class="avatar-btn" title="Profile">G</button>
        <button class="hamburger" :class="{ open: mobileOpen }" aria-label="Menu" @click="mobileOpen = !mobileOpen">
          <span /><span /><span />
        </button>
      </div>
    </div>

    <!-- Gold accent line -->
    <div class="navbar-line" />

    <!-- ── Mobile Dropdown ── -->
    <div class="mobile-menu" :class="{ open: mobileOpen }">
      <button
        v-for="item in navItems"
        :key="item.id"
        class="mobile-link"
        :class="{ active: activeModule === item.id }"
        @click="setModule(item.id)"
      >
        {{ item.label }}
      </button>
    </div>
  </header>

  <!-- ── Bottom Nav (mobile) ── -->
  <nav class="bottom-nav">
    <button
      v-for="item in bottomItems"
      :key="item.id"
      class="bnav-item"
      :class="{ active: activeModule === item.id }"
      @click="setModule(item.id)"
    >
      <svg v-if="item.icon === 'home'" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>
        <polyline points="9 22 9 12 15 12 15 22"/>
      </svg>
      <svg v-else-if="item.icon === 'dining'" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
        <path d="M18 8h1a4 4 0 0 1 0 8h-1"/><path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z"/>
        <line x1="6" y1="1" x2="6" y2="4"/><line x1="10" y1="1" x2="10" y2="4"/><line x1="14" y1="1" x2="14" y2="4"/>
      </svg>
      <svg v-else-if="item.icon === 'wrench'" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
        <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
      </svg>
      <svg v-else-if="item.icon === 'star'" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
      </svg>
      <svg v-else-if="item.icon === 'cart'" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/>
        <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/>
      </svg>
      <span class="bnav-label">{{ item.label }}</span>
    </button>
  </nav>
</template>

<style scoped>
/* ─── Navbar ─────────────────────────────── */
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(8, 8, 12, 0.96);
  backdrop-filter: blur(20px) saturate(150%);
}

.navbar-inner {
  max-width: 1240px;
  margin: 0 auto;
  height: var(--navbar-h);
  padding: 0 var(--sp-6);
  display: flex;
  align-items: center;
  gap: var(--sp-4);
}

/* Gold accent line at bottom of navbar */
.navbar-line {
  height: 1px;
  background: linear-gradient(90deg,
    transparent 0%,
    rgba(201,168,76,0.08) 10%,
    rgba(201,168,76,0.35) 40%,
    rgba(201,168,76,0.35) 60%,
    rgba(201,168,76,0.08) 90%,
    transparent 100%
  );
}

/* ── Logo ── */
.logo-btn {
  display: flex;
  align-items: center;
  gap: 10px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  flex-shrink: 0;
}

.logo-emblem {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: linear-gradient(135deg, #0D0D14, #181822);
  border: 1px solid var(--border-gold);
  border-radius: 10px;
  box-shadow: var(--sh-gold);
}

.logo-text {
  display: flex;
  flex-direction: column;
  line-height: 1;
}

.logo-brand {
  font-family: var(--font-serif);
  font-size: 16px;
  font-weight: 700;
  color: var(--gold-light);
  letter-spacing: 0.12em;
}

.logo-sub {
  font-size: 8px;
  font-weight: 600;
  letter-spacing: 0.2em;
  color: var(--text-3);
  text-transform: uppercase;
  margin-top: 3px;
}

/* ── Desktop Nav Links ── */
.navbar-links {
  display: flex;
  align-items: center;
  gap: 0;
  flex: 1;
  margin-left: var(--sp-8);
}

.nav-sep {
  width: 1px;
  height: 14px;
  background: linear-gradient(to bottom, transparent, rgba(201,168,76,0.3), transparent);
  flex-shrink: 0;
}

.nav-link {
  position: relative;
  padding: 8px 16px;
  background: none;
  border: none;
  font-family: var(--font-serif);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--text-3);
  cursor: pointer;
  transition: color 0.2s;
  white-space: nowrap;
}

.nav-link:hover {
  color: var(--gold-light);
}

.nav-link.active {
  color: var(--gold);
}

/* Gold underline on active */
.nav-link.active::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 16px;
  right: 16px;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
  border-radius: 1px;
}

/* ── Right Actions ── */
.navbar-actions {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  margin-left: auto;
}

.icon-btn {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 38px;
  height: 38px;
  border-radius: var(--r-md);
  background: var(--surface-2);
  border: 1px solid var(--border);
  color: var(--text-2);
  cursor: pointer;
  transition: all 0.2s;
}

.icon-btn:hover {
  border-color: var(--border-gold);
  color: var(--gold-light);
  box-shadow: var(--sh-gold);
}

.notif-dot {
  position: absolute;
  top: 8px; right: 8px;
  width: 6px; height: 6px;
  background: var(--gold);
  border-radius: 50%;
  border: 1.5px solid var(--surface);
}

.avatar-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--gold-darker), var(--gold));
  color: #0A0807;
  font-family: var(--font-serif);
  font-size: 15px;
  font-weight: 700;
  border: none;
  cursor: pointer;
  transition: box-shadow 0.2s;
}

.avatar-btn:hover { box-shadow: var(--sh-gold-hover); }

/* ── Hamburger ── */
.hamburger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 38px; height: 38px;
  background: var(--surface-2);
  border: 1px solid var(--border);
  cursor: pointer;
  border-radius: var(--r-md);
  padding: 9px;
}

.hamburger span {
  display: block;
  width: 100%; height: 1.5px;
  background: var(--text-2);
  border-radius: 2px;
  transition: all 0.2s;
  transform-origin: center;
}

.hamburger.open span:nth-child(1) { transform: translateY(6.5px) rotate(45deg); }
.hamburger.open span:nth-child(2) { opacity: 0; }
.hamburger.open span:nth-child(3) { transform: translateY(-6.5px) rotate(-45deg); }

/* ── Mobile Dropdown ── */
.mobile-menu {
  display: none;
  flex-direction: column;
  background: var(--surface);
  border-top: 1px solid var(--border-gold);
  overflow: hidden;
  max-height: 0;
  transition: max-height 0.3s ease;
}

.mobile-menu.open { max-height: 360px; }

.mobile-link {
  padding: 15px var(--sp-6);
  background: none;
  border: none;
  font-family: var(--font-serif);
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--text-3);
  cursor: pointer;
  text-align: left;
  border-bottom: 1px solid var(--border);
  transition: all 0.15s;
}

.mobile-link:hover { color: var(--gold-light); background: var(--surface-2); }
.mobile-link.active { color: var(--gold); background: rgba(201,168,76,0.05); }

/* ── Bottom Nav ── */
.bottom-nav {
  display: none;
  position: fixed;
  bottom: 0; left: 0; right: 0;
  z-index: 99;
  background: rgba(8, 8, 12, 0.97);
  backdrop-filter: blur(20px);
  border-top: 1px solid var(--border-gold);
  padding-bottom: env(safe-area-inset-bottom);
}

.bnav-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  padding: 10px 4px;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--text-3);
  transition: color 0.2s;
}

.bnav-item.active { color: var(--gold); }

.bnav-label {
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .navbar-links { display: none; }
  .hamburger { display: flex; }
  .mobile-menu { display: flex; }
  .bottom-nav { display: flex; }
}

@media (max-width: 480px) {
  .navbar-inner { padding: 0 var(--sp-4); }
}
</style>
