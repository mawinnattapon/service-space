<script setup lang="ts">
const props = defineProps<{
  activeModule: string
}>()

const emit = defineEmits<{
  (e: 'update:activeModule', value: string): void
}>()

const mobileOpen = ref(false)

const navItems = [
  { id: 'home', label: 'HOME' },
  { id: 'ordering', label: 'ORDER DINING' },
  { id: 'maintenance', label: 'REPORT ISSUE' },
  { id: 'services', label: 'SERVICES' },
  { id: 'checkout', label: 'CHECKOUT' },
]

const bottomNavItems = [
  { id: 'home', label: 'Home', icon: 'home' },
  { id: 'ordering', label: 'Dining', icon: 'dining' },
  { id: 'maintenance', label: 'Report', icon: 'wrench' },
  { id: 'services', label: 'Services', icon: 'star' },
  { id: 'checkout', label: 'Checkout', icon: 'cart' },
]

function setModule(id: string) {
  emit('update:activeModule', id)
  mobileOpen.value = false
}
</script>

<template>
  <header class="navbar">
    <div class="navbar-inner">
      <!-- Logo -->
      <button class="navbar-logo" @click="setModule('home')">
        <span class="logo-mark">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none">
            <path d="M12 2L2 7l10 5 10-5-10-5z" fill="#0EA5E9" />
            <path d="M2 17l10 5 10-5M2 12l10 5 10-5" stroke="#0EA5E9" stroke-width="2" stroke-linecap="round" />
          </svg>
        </span>
        <span class="logo-text">SPACE</span>
      </button>

      <!-- Desktop Nav Links -->
      <nav class="navbar-links">
        <button
          v-for="item in navItems"
          :key="item.id"
          class="nav-link"
          :class="{ active: activeModule === item.id }"
          @click="setModule(item.id)"
        >
          {{ item.label }}
        </button>
      </nav>

      <!-- Right Actions -->
      <div class="navbar-actions">
        <button class="icon-btn" title="Notifications" aria-label="Notifications">
          <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9" />
            <path d="M13.73 21a2 2 0 0 1-3.46 0" />
          </svg>
          <span class="notif-dot" />
        </button>
        <button class="avatar-btn" title="Profile" aria-label="Profile">
          <span>G</span>
        </button>
        <!-- Hamburger (mobile only) -->
        <button class="hamburger" :class="{ open: mobileOpen }" aria-label="Menu" @click="mobileOpen = !mobileOpen">
          <span /><span /><span />
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Menu -->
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

  <!-- Bottom Navigation (mobile only) -->
  <nav class="bottom-nav">
    <button
      v-for="item in bottomNavItems"
      :key="item.id"
      class="bottom-nav-item"
      :class="{ active: activeModule === item.id }"
      @click="setModule(item.id)"
    >
      <!-- Home icon -->
      <svg v-if="item.icon === 'home'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z" />
        <polyline points="9 22 9 12 15 12 15 22" />
      </svg>
      <!-- Dining icon -->
      <svg v-else-if="item.icon === 'dining'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
        <path d="M18 8h1a4 4 0 0 1 0 8h-1" />
        <path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z" />
        <line x1="6" y1="1" x2="6" y2="4" />
        <line x1="10" y1="1" x2="10" y2="4" />
        <line x1="14" y1="1" x2="14" y2="4" />
      </svg>
      <!-- Wrench icon -->
      <svg v-else-if="item.icon === 'wrench'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
        <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z" />
      </svg>
      <!-- Star icon -->
      <svg v-else-if="item.icon === 'star'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />
      </svg>
      <!-- Cart icon -->
      <svg v-else-if="item.icon === 'cart'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="9" cy="21" r="1" />
        <circle cx="20" cy="21" r="1" />
        <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6" />
      </svg>
      <span class="bottom-nav-label">{{ item.label }}</span>
    </button>
  </nav>
</template>

<style scoped>
/* ─── Navbar ─────────────────────────────── */
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--c-border);
  box-shadow: 0 1px 0 rgba(0, 0, 0, 0.04);
}

.navbar-inner {
  max-width: 1200px;
  margin: 0 auto;
  height: var(--navbar-h);
  padding: 0 var(--sp-6);
  display: flex;
  align-items: center;
  gap: var(--sp-4);
}

/* Logo */
.navbar-logo {
  display: flex;
  align-items: center;
  gap: 8px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  flex-shrink: 0;
}

.logo-mark {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  background: var(--c-primary-light);
  border-radius: var(--r-md);
}

.logo-text {
  font-size: 16px;
  font-weight: 800;
  color: var(--c-text);
  letter-spacing: 0.08em;
}

/* Desktop nav links */
.navbar-links {
  display: flex;
  align-items: center;
  gap: 2px;
  flex: 1;
  margin-left: var(--sp-6);
}

.nav-link {
  padding: 7px 14px;
  border-radius: var(--r-md);
  background: none;
  border: none;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: var(--c-text-2);
  cursor: pointer;
  transition: all 0.15s;
  white-space: nowrap;
}

.nav-link:hover {
  background: var(--c-surface-2);
  color: var(--c-text);
}

.nav-link.active {
  background: var(--c-primary-light);
  color: var(--c-primary-text);
}

/* Right actions */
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
  background: none;
  border: none;
  color: var(--c-text-2);
  cursor: pointer;
  transition: background 0.15s;
}

.icon-btn:hover {
  background: var(--c-surface-2);
  color: var(--c-text);
}

.notif-dot {
  position: absolute;
  top: 7px;
  right: 7px;
  width: 7px;
  height: 7px;
  background: var(--c-danger);
  border-radius: 50%;
  border: 2px solid white;
}

.avatar-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: var(--c-primary);
  color: #fff;
  font-size: 14px;
  font-weight: 700;
  border: none;
  cursor: pointer;
  transition: box-shadow 0.15s;
}

.avatar-btn:hover {
  box-shadow: var(--sh-primary);
}

/* Hamburger */
.hamburger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 38px;
  height: 38px;
  background: none;
  border: none;
  cursor: pointer;
  border-radius: var(--r-md);
  padding: 8px;
}

.hamburger:hover {
  background: var(--c-surface-2);
}

.hamburger span {
  display: block;
  width: 100%;
  height: 2px;
  background: var(--c-text);
  border-radius: 2px;
  transition: all 0.2s;
  transform-origin: center;
}

.hamburger.open span:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}

.hamburger.open span:nth-child(2) {
  opacity: 0;
}

.hamburger.open span:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

/* Mobile dropdown */
.mobile-menu {
  display: none;
  flex-direction: column;
  background: var(--c-surface);
  border-top: 1px solid var(--c-border);
  overflow: hidden;
  max-height: 0;
  transition: max-height 0.25s ease;
}

.mobile-menu.open {
  max-height: 320px;
}

.mobile-link {
  padding: 14px var(--sp-6);
  background: none;
  border: none;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: var(--c-text-2);
  cursor: pointer;
  text-align: left;
  transition: background 0.15s;
  border-bottom: 1px solid var(--c-border-light);
}

.mobile-link:hover {
  background: var(--c-surface-2);
  color: var(--c-text);
}

.mobile-link.active {
  color: var(--c-primary-text);
  background: var(--c-primary-light);
}

/* ─── Bottom Nav (mobile) ──────────────── */
.bottom-nav {
  display: none;
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 99;
  background: rgba(255, 255, 255, 0.97);
  backdrop-filter: blur(12px);
  border-top: 1px solid var(--c-border);
  box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.06);
  padding-bottom: env(safe-area-inset-bottom);
}

.bottom-nav-item {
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
  color: var(--c-text-3);
  transition: color 0.15s;
}

.bottom-nav-item.active {
  color: var(--c-primary);
}

.bottom-nav-label {
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.02em;
}

/* ─── Responsive ─────────────────────────── */
@media (max-width: 768px) {
  .navbar-links {
    display: none;
  }

  .hamburger {
    display: flex;
  }

  .mobile-menu {
    display: flex;
  }

  .bottom-nav {
    display: flex;
  }
}

@media (max-width: 480px) {
  .navbar-inner {
    padding: 0 var(--sp-4);
  }
}
</style>
