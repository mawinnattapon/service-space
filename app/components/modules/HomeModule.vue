<script setup lang="ts">
const emit = defineEmits<{
  (e: 'navigate', module: string): void
}>()

const quickActions = [
  { id: 'ordering', label: 'Order Dining', icon: 'dining', color: '#0EA5E9', bg: '#E0F2FE' },
  { id: 'maintenance', label: 'Report Issue', icon: 'wrench', color: '#F59E0B', bg: '#FEF3C7' },
  { id: 'services', label: 'Book Services', icon: 'star', color: '#10B981', bg: '#D1FAE5' },
  { id: 'checkout', label: 'Checkout', icon: 'cart', color: '#8B5CF6', bg: '#EDE9FE' },
]

const stats = [
  { label: 'Active Orders', value: '2', badge: 'In Progress', badgeClass: 'badge-warning' },
  { label: 'Open Tickets', value: '1', badge: 'Open', badgeClass: 'badge-danger' },
  { label: 'Bookings', value: '3', badge: 'Confirmed', badgeClass: 'badge-success' },
]

const recentActivity = [
  { time: '10:32 AM', text: 'Gourmet Burger order confirmed', type: 'success' },
  { time: '09:15 AM', text: 'AC issue ticket submitted', type: 'warning' },
  { time: 'Yesterday', text: 'Spa Session booked for tomorrow 2PM', type: 'info' },
]
</script>

<template>
  <section class="module-section">
    <!-- Welcome Hero -->
    <div class="hero-card">
      <div class="hero-content">
        <div class="hero-badge badge badge-primary">Room 301</div>
        <h1 class="hero-title">Welcome back, <span class="accent">Guest</span></h1>
        <p class="hero-sub">Your stay: Apr 28 – Apr 30, 2026 &nbsp;·&nbsp; 2 Nights</p>
        <div class="hero-actions">
          <button class="btn btn-primary btn-lg" @click="emit('navigate', 'services')">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="4" width="18" height="18" rx="2" ry="2" />
              <line x1="16" y1="2" x2="16" y2="6" />
              <line x1="8" y1="2" x2="8" y2="6" />
              <line x1="3" y1="10" x2="21" y2="10" />
            </svg>
            RESERVE NOW
          </button>
          <button class="btn btn-ghost btn-lg" @click="emit('navigate', 'ordering')">
            Order Dining
          </button>
        </div>
      </div>
      <div class="hero-visual" aria-hidden="true">
        <div class="hero-circle c1" />
        <div class="hero-circle c2" />
        <div class="hero-circle c3" />
      </div>
    </div>

    <!-- Quick Actions -->
    <div class="section-header" style="margin-top: 32px">
      <h2 class="section-title">Quick Actions</h2>
    </div>
    <div class="quick-grid">
      <button
        v-for="action in quickActions"
        :key="action.id"
        class="quick-card"
        @click="emit('navigate', action.id)"
      >
        <span class="quick-icon" :style="{ background: action.bg, color: action.color }">
          <svg v-if="action.icon === 'dining'" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <path d="M18 8h1a4 4 0 0 1 0 8h-1" /><path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z" />
            <line x1="6" y1="1" x2="6" y2="4" /><line x1="10" y1="1" x2="10" y2="4" /><line x1="14" y1="1" x2="14" y2="4" />
          </svg>
          <svg v-else-if="action.icon === 'wrench'" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z" />
          </svg>
          <svg v-else-if="action.icon === 'star'" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />
          </svg>
          <svg v-else-if="action.icon === 'cart'" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="9" cy="21" r="1" /><circle cx="20" cy="21" r="1" />
            <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6" />
          </svg>
        </span>
        <span class="quick-label">{{ action.label }}</span>
        <svg class="quick-arrow" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
          <path d="M9 18l6-6-6-6" />
        </svg>
      </button>
    </div>

    <!-- Stats + Activity -->
    <div class="lower-grid">
      <!-- Stats -->
      <div>
        <h2 class="section-title" style="margin-bottom: 16px">Current Status</h2>
        <div class="stats-list">
          <div v-for="stat in stats" :key="stat.label" class="stat-item card">
            <div class="stat-left">
              <div class="stat-value">{{ stat.value }}</div>
              <div class="stat-label">{{ stat.label }}</div>
            </div>
            <span class="badge" :class="stat.badgeClass">{{ stat.badge }}</span>
          </div>
        </div>
      </div>

      <!-- Recent Activity -->
      <div>
        <h2 class="section-title" style="margin-bottom: 16px">Recent Activity</h2>
        <div class="activity-list card">
          <div v-for="(item, i) in recentActivity" :key="i" class="activity-item">
            <span class="activity-dot" :class="item.type" />
            <div class="activity-body">
              <p class="activity-text">{{ item.text }}</p>
              <span class="activity-time">{{ item.time }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* Hero */
.hero-card {
  position: relative;
  background: linear-gradient(135deg, #0EA5E9 0%, #0284C7 50%, #0369A1 100%);
  border-radius: var(--r-xl);
  padding: var(--sp-10) var(--sp-10);
  overflow: hidden;
  color: white;
  box-shadow: var(--sh-primary);
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 560px;
}

.hero-badge {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border-radius: var(--r-full);
  margin-bottom: var(--sp-3);
  display: inline-flex;
}

.hero-title {
  font-size: 36px;
  font-weight: 800;
  line-height: 1.2;
  letter-spacing: -0.03em;
  margin-bottom: var(--sp-2);
}

.accent {
  opacity: 0.85;
}

.hero-sub {
  font-size: 14px;
  opacity: 0.75;
  margin-bottom: var(--sp-6);
}

.hero-actions {
  display: flex;
  gap: var(--sp-3);
  flex-wrap: wrap;
}

.hero-actions .btn-primary {
  background: white;
  color: var(--c-primary-text);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.hero-actions .btn-primary:hover {
  background: #f0f9ff;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.2);
}

.hero-actions .btn-ghost {
  background: rgba(255, 255, 255, 0.15);
  color: white;
  border-color: rgba(255, 255, 255, 0.3);
}

.hero-actions .btn-ghost:hover {
  background: rgba(255, 255, 255, 0.25);
}

/* Decorative circles */
.hero-visual {
  position: absolute;
  right: -60px;
  top: -60px;
  width: 320px;
  height: 320px;
  pointer-events: none;
}

.hero-circle {
  position: absolute;
  border-radius: 50%;
  border: 1.5px solid rgba(255, 255, 255, 0.15);
}

.c1 { width: 200px; height: 200px; top: 40px; right: 40px; }
.c2 { width: 300px; height: 300px; top: -10px; right: -10px; }
.c3 { width: 140px; height: 140px; top: 80px; right: 100px; background: rgba(255,255,255,0.05); }

/* Quick Actions */
.quick-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--sp-4);
  margin-bottom: var(--sp-8);
}

.quick-card {
  display: flex;
  align-items: center;
  gap: var(--sp-3);
  padding: var(--sp-4) var(--sp-4);
  background: var(--c-surface);
  border: 1.5px solid var(--c-border);
  border-radius: var(--r-lg);
  cursor: pointer;
  transition: all 0.15s;
  text-align: left;
}

.quick-card:hover {
  border-color: var(--c-primary);
  box-shadow: var(--sh-md);
  transform: translateY(-2px);
}

.quick-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border-radius: var(--r-md);
  flex-shrink: 0;
}

.quick-label {
  font-size: 14px;
  font-weight: 600;
  color: var(--c-text);
  flex: 1;
}

.quick-arrow {
  color: var(--c-text-3);
  flex-shrink: 0;
}

/* Lower grid */
.lower-grid {
  display: grid;
  grid-template-columns: 1fr 1.6fr;
  gap: var(--sp-6);
}

/* Stats */
.stats-list {
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
}

.stat-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--sp-4) var(--sp-5);
}

.stat-value {
  font-size: 28px;
  font-weight: 800;
  color: var(--c-text);
  line-height: 1;
  letter-spacing: -0.02em;
}

.stat-label {
  font-size: 13px;
  color: var(--c-text-3);
  margin-top: 2px;
  font-weight: 500;
}

/* Activity */
.activity-list {
  padding: var(--sp-4);
}

.activity-item {
  display: flex;
  gap: var(--sp-3);
  padding: var(--sp-3) 0;
  border-bottom: 1px solid var(--c-border-light);
}

.activity-item:last-child {
  border-bottom: none;
}

.activity-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  margin-top: 5px;
  flex-shrink: 0;
}

.activity-dot.success { background: var(--c-success); }
.activity-dot.warning { background: var(--c-warning); }
.activity-dot.info { background: var(--c-primary); }

.activity-text {
  font-size: 13px;
  color: var(--c-text);
  font-weight: 500;
  line-height: 1.4;
}

.activity-time {
  font-size: 12px;
  color: var(--c-text-3);
  margin-top: 2px;
  display: block;
}

/* Responsive */
@media (max-width: 1024px) {
  .quick-grid { grid-template-columns: repeat(2, 1fr); }
  .lower-grid { grid-template-columns: 1fr; }
  .hero-title { font-size: 28px; }
  .hero-card { padding: var(--sp-8) var(--sp-6); }
  .hero-visual { display: none; }
}

@media (max-width: 640px) {
  .quick-grid { grid-template-columns: repeat(2, 1fr); gap: var(--sp-3); }
  .hero-title { font-size: 24px; }
}
</style>
