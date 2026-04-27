<script setup lang="ts">
const emit = defineEmits<{ (e: 'navigate', module: string): void }>()

const quickActions = [
  { id: 'ordering',    label: 'Order Dining',  sub: 'In-room cuisine',  icon: 'dining' },
  { id: 'maintenance', label: 'Report Issue',   sub: 'Facility support', icon: 'wrench' },
  { id: 'services',    label: 'Book Services',  sub: 'Spa & activities', icon: 'star' },
  { id: 'checkout',    label: 'Checkout',       sub: 'Billing & access', icon: 'cart' },
]

const stats = [
  { label: 'Active Orders',  value: '2', badge: 'In Progress', cls: 'badge-warning' },
  { label: 'Open Tickets',   value: '1', badge: 'Open',        cls: 'badge-danger' },
  { label: 'Bookings',       value: '3', badge: 'Confirmed',   cls: 'badge-success' },
]

const activity = [
  { time: '10:32 AM',  text: 'Gourmet Burger order confirmed',     dot: 'gold' },
  { time: '09:15 AM',  text: 'AC maintenance ticket submitted',     dot: 'danger' },
  { time: 'Yesterday', text: 'Spa Session booked for 2:00 PM',      dot: 'success' },
]
</script>

<template>
  <section class="module-section">

    <!-- ── Hero ── -->
    <div class="hero">
      <!-- Marble texture overlay -->
      <div class="hero-marble" aria-hidden="true" />
      <!-- Decorative rings -->
      <div class="hero-rings" aria-hidden="true">
        <div class="ring r1" /><div class="ring r2" /><div class="ring r3" />
      </div>

      <div class="hero-content">
        <div class="hero-eyebrow">
          <span class="eyebrow-line" /><span>SUITE 301 · DELUXE OCEAN VIEW</span><span class="eyebrow-line" />
        </div>
        <h1 class="hero-title">
          Welcome back,<br>
          <span class="gold-text">Distinguished Guest</span>
        </h1>
        <p class="hero-meta">Apr 28 – Apr 30, 2026 &ensp;·&ensp; 2 Nights Remaining</p>
        <div class="hero-actions">
          <button class="btn btn-gold btn-lg" @click="emit('navigate', 'services')">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="4" width="18" height="18" rx="2"/>
              <line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>
            </svg>
            Reserve Now
          </button>
          <button class="btn btn-outline-gold btn-lg" @click="emit('navigate', 'ordering')">
            Order Dining
          </button>
        </div>
      </div>
    </div>

    <!-- ── Quick Actions ── -->
    <div class="qa-header">
      <span class="qa-line" /><span class="qa-title">SERVICES</span><span class="qa-line" />
    </div>
    <div class="qa-grid">
      <button
        v-for="action in quickActions"
        :key="action.id"
        class="qa-card card-gold"
        @click="emit('navigate', action.id)"
      >
        <span class="qa-icon">
          <svg v-if="action.icon === 'dining'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
            <path d="M18 8h1a4 4 0 0 1 0 8h-1"/><path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z"/>
            <line x1="6" y1="1" x2="6" y2="4"/><line x1="10" y1="1" x2="10" y2="4"/><line x1="14" y1="1" x2="14" y2="4"/>
          </svg>
          <svg v-else-if="action.icon === 'wrench'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
            <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
          </svg>
          <svg v-else-if="action.icon === 'star'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/>
          </svg>
          <svg v-else-if="action.icon === 'cart'" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/>
            <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/>
          </svg>
        </span>
        <span class="qa-info">
          <span class="qa-label">{{ action.label }}</span>
          <span class="qa-sub">{{ action.sub }}</span>
        </span>
        <svg class="qa-arrow" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M9 18l6-6-6-6"/></svg>
      </button>
    </div>

    <!-- ── Lower ── -->
    <div class="lower-grid">
      <!-- Stats -->
      <div class="stats-col">
        <h3 class="col-title gold-text">Current Status</h3>
        <div class="stats-list">
          <div v-for="s in stats" :key="s.label" class="stat-card card">
            <div>
              <div class="stat-val">{{ s.value }}</div>
              <div class="stat-label">{{ s.label }}</div>
            </div>
            <span class="badge" :class="s.cls">{{ s.badge }}</span>
          </div>
        </div>
      </div>

      <!-- Activity -->
      <div class="activity-col">
        <h3 class="col-title gold-text">Recent Activity</h3>
        <div class="activity-card card">
          <div v-for="(a, i) in activity" :key="i" class="act-row">
            <span class="act-dot" :class="a.dot" />
            <div class="act-body">
              <p class="act-text">{{ a.text }}</p>
              <span class="act-time">{{ a.time }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

  </section>
</template>

<style scoped>
/* ── Hero ── */
.hero {
  position: relative;
  background: linear-gradient(135deg, #0B0B12 0%, #12121A 40%, #0D0D15 70%, #0A0A10 100%);
  border-radius: var(--r-xl);
  padding: var(--sp-12) var(--sp-12);
  overflow: hidden;
  border: 1px solid var(--border-gold);
  box-shadow: var(--sh-card), var(--sh-gold);
  margin-bottom: var(--sp-8);
}

/* Marble texture: subtle radial gradients */
.hero-marble {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 60% 40% at 80% 20%, rgba(201,168,76,0.04) 0%, transparent 60%),
    radial-gradient(ellipse 40% 60% at 20% 80%, rgba(201,168,76,0.03) 0%, transparent 55%),
    repeating-linear-gradient(
      105deg,
      transparent,
      transparent 38px,
      rgba(255,255,255,0.008) 38px,
      rgba(255,255,255,0.008) 39px
    );
  pointer-events: none;
}

/* Decorative rings */
.hero-rings {
  position: absolute;
  right: -80px;
  top: -80px;
  pointer-events: none;
}

.ring {
  position: absolute;
  border-radius: 50%;
  border: 1px solid rgba(201, 168, 76, 0.1);
}
.r1 { width: 220px; height: 220px; top: 40px;  right: 40px; }
.r2 { width: 340px; height: 340px; top: -20px; right: -20px; }
.r3 { width: 460px; height: 460px; top: -80px; right: -80px; border-color: rgba(201,168,76,0.05); }

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 600px;
}

.hero-eyebrow {
  display: flex;
  align-items: center;
  gap: var(--sp-3);
  margin-bottom: var(--sp-4);
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gold-deep);
}

.eyebrow-line {
  flex: 0 0 24px;
  height: 1px;
  background: var(--gold-deep);
  opacity: 0.6;
}

.hero-title {
  font-family: var(--font-serif);
  font-size: 42px;
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
  color: var(--text);
  margin-bottom: var(--sp-3);
}

.hero-meta {
  font-size: 13px;
  color: var(--text-3);
  letter-spacing: 0.06em;
  margin-bottom: var(--sp-6);
}

.hero-actions {
  display: flex;
  gap: var(--sp-3);
  flex-wrap: wrap;
}

/* ── Quick Actions ── */
.qa-header {
  display: flex;
  align-items: center;
  gap: var(--sp-4);
  margin-bottom: var(--sp-5);
}

.qa-line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border-gold));
}

.qa-line:last-child {
  background: linear-gradient(90deg, var(--border-gold), transparent);
}

.qa-title {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.22em;
  color: var(--text-3);
  white-space: nowrap;
}

.qa-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--sp-4);
  margin-bottom: var(--sp-8);
}

.qa-card {
  display: flex;
  align-items: center;
  gap: var(--sp-3);
  padding: var(--sp-4) var(--sp-4);
  cursor: pointer;
  transition: all 0.2s;
  text-align: left;
  background: var(--surface-2);
}

.qa-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--sh-card), var(--sh-gold);
}

.qa-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 42px;
  height: 42px;
  border-radius: var(--r-md);
  background: rgba(201, 168, 76, 0.08);
  border: 1px solid var(--border-gold);
  color: var(--gold);
  flex-shrink: 0;
}

.qa-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.qa-label {
  font-family: var(--font-serif);
  font-size: 14px;
  font-weight: 600;
  color: var(--text);
  line-height: 1;
}

.qa-sub {
  font-size: 11px;
  color: var(--text-3);
}

.qa-arrow { color: var(--gold-deep); flex-shrink: 0; }

/* ── Lower ── */
.lower-grid {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: var(--sp-6);
}

.col-title {
  font-family: var(--font-serif);
  font-size: 16px;
  font-weight: 700;
  margin-bottom: var(--sp-4);
}

/* Stats */
.stats-list { display: flex; flex-direction: column; gap: var(--sp-3); }

.stat-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--sp-4) var(--sp-5);
  background: var(--surface-2);
}

.stat-val {
  font-family: var(--font-serif);
  font-size: 32px;
  font-weight: 700;
  color: var(--gold);
  line-height: 1;
  letter-spacing: -0.02em;
}

.stat-label {
  font-size: 12px;
  color: var(--text-3);
  margin-top: 3px;
  letter-spacing: 0.04em;
}

/* Activity */
.activity-card {
  padding: var(--sp-2);
  background: var(--surface-2);
}

.act-row {
  display: flex;
  gap: var(--sp-3);
  padding: var(--sp-4) var(--sp-3);
  border-bottom: 1px solid var(--border);
}

.act-row:last-child { border-bottom: none; }

.act-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  margin-top: 5px;
  flex-shrink: 0;
}

.act-dot.gold    { background: var(--gold); box-shadow: 0 0 6px rgba(201,168,76,0.5); }
.act-dot.danger  { background: var(--danger-text); }
.act-dot.success { background: var(--success-text); }

.act-text {
  font-size: 13px;
  color: var(--text-2);
  line-height: 1.4;
}

.act-time {
  font-size: 11px;
  color: var(--text-3);
  margin-top: 3px;
  display: block;
  letter-spacing: 0.04em;
}

/* Responsive */
@media (max-width: 1024px) {
  .qa-grid { grid-template-columns: repeat(2, 1fr); }
  .lower-grid { grid-template-columns: 1fr; }
  .hero { padding: var(--sp-8) var(--sp-8); }
  .hero-title { font-size: 32px; }
  .hero-rings { display: none; }
}

@media (max-width: 640px) {
  .hero { padding: var(--sp-6) var(--sp-5); }
  .hero-title { font-size: 26px; }
  .qa-grid { gap: var(--sp-3); }
}
</style>
