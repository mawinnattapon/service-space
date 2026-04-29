<script setup lang="ts">
interface Service {
  id: number; name: string; desc: string; duration: string
  price: number; image: string; slots: number
}

const services: Service[] = [
  { id:1, name:'Royal Spa Treatment',   desc:'Full-body aromatherapy massage with hot stone therapy and gold serum',       duration:'90 min',  price:3800,  slots:3,  image:'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?w=800&q=80&auto=format&fit=crop' },
  { id:2, name:'Private Island Tour',   desc:'Exclusive speedboat excursion to pristine lagoons and coral reefs',           duration:'4 hrs',   price:6500,  slots:6,  image:'https://images.unsplash.com/photo-1559827291-72ee739d0d9a?w=800&q=80&auto=format&fit=crop' },
  { id:3, name:'Sunrise Yoga',          desc:'Guided vinyasa session at the ocean pavilion with a certified instructor',    duration:'60 min',  price:1200,  slots:8,  image:'https://images.unsplash.com/photo-1506126613408-eca07ce68773?w=800&q=80&auto=format&fit=crop' },
  { id:4, name:'In-Suite Private Chef', desc:'A bespoke 5-course dinner curated exclusively for your suite',               duration:'2.5 hrs', price:9800,  slots:1,  image:'https://images.unsplash.com/photo-1556910103-1c02745aae4d?w=800&q=80&auto=format&fit=crop' },
  { id:5, name:'Golden Sunset Cruise',  desc:'Curated champagne cruise at dusk with live classical performance',            duration:'3 hrs',   price:7200,  slots:4,  image:'https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&q=80&auto=format&fit=crop' },
  { id:6, name:'Infinity Pool & Spa',   desc:'Exclusive access to rooftop infinity pool, jacuzzi, and sauna complex',      duration:'Full day',price:950,   slots:12, image:'https://images.unsplash.com/photo-1571896349842-33c89424de2d?w=800&q=80&auto=format&fit=crop' },
]

const selected  = ref<Service | null>(null)
const selDate   = ref('')
const selSlot   = ref('')
const confirmed = ref(false)

const dates = computed(() => {
  const result = []
  const base = new Date(2026, 3, 28)
  for (let i = 0; i < 7; i++) {
    const d = new Date(base); d.setDate(base.getDate() + i)
    result.push({
      value: d.toISOString().split('T')[0],
      label: i === 0 ? 'Today' : i === 1 ? 'Tomorrow'
        : d.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' }),
    })
  }
  return result
})

const timeSlots  = ['08:00','09:00','10:00','11:00','12:00','13:00','14:00','15:00','16:00','17:00','18:00','19:00']
const bookedSlots = ['09:00','12:00','15:00','17:00']

function open(s: Service) { selected.value = s; selDate.value = dates.value[0].value; selSlot.value = '' }
function close() { selected.value = null; selSlot.value = '' }
function confirm() {
  if (!selSlot.value) return
  confirmed.value = true; close()
  setTimeout(() => { confirmed.value = false }, 5000)
}
</script>

<template>
  <section class="module-section">
    <div class="section-header">
      <h2 class="section-title gold-text">Services &amp; Reservations</h2>
      <p class="section-subtitle">Exclusive experiences curated for your stay</p>
    </div>

    <!-- Toast -->
    <div v-if="confirmed" class="toast">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12"/>
      </svg>
      Reservation confirmed. Confirmation details sent to your profile.
    </div>

    <!-- Grid -->
    <div class="services-grid">
      <div v-for="s in services" :key="s.id" class="svc-card card-gold">
        <!-- Visual -->
        <div class="svc-visual">
          <img :src="s.image" :alt="s.name" class="svc-img" loading="lazy" />
          <div class="svc-overlay" />
          <div class="svc-slots-badge">
            <svg width="9" height="9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/>
              <circle cx="9" cy="7" r="4"/>
              <path d="M23 21v-2a4 4 0 0 0-3-3.87"/>
              <path d="M16 3.13a4 4 0 0 1 0 7.75"/>
            </svg>
            {{ s.slots }} slots
          </div>
        </div>
        <!-- Body -->
        <div class="svc-body">
          <div class="svc-meta">
            <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>
            </svg>
            <span>{{ s.duration }}</span>
          </div>
          <h3 class="svc-name">{{ s.name }}</h3>
          <p class="svc-desc">{{ s.desc }}</p>
          <div class="svc-footer">
            <div>
              <span class="svc-price gold-text">฿{{ s.price.toLocaleString() }}</span>
              <span class="svc-per"> / guest</span>
            </div>
            <button class="btn btn-gold btn-sm" @click="open(s)">BOOK NOW</button>
          </div>
        </div>
      </div>
    </div>

    <!-- ── Booking Modal ── -->
    <div v-if="selected" class="overlay" @click.self="close">
      <div class="modal card-gold">
        <div class="modal-hd">
          <div>
            <h3 class="modal-title">{{ selected.name }}</h3>
            <p class="modal-sub">Select preferred date &amp; time</p>
          </div>
          <button class="close-btn" @click="close">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
              <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </button>
        </div>
        <div class="gold-divider" />

        <!-- Date picker -->
        <div class="picker-section">
          <label class="form-label">
            <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <rect x="3" y="4" width="18" height="18" rx="2"/>
              <line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/>
            </svg>
            Select Date
          </label>
          <div class="date-tabs">
            <button
              v-for="d in dates" :key="d.value"
              class="date-tab"
              :class="{ active: selDate === d.value }"
              @click="selDate = d.value; selSlot = ''"
            >{{ d.label }}</button>
          </div>
        </div>

        <!-- Time slots -->
        <div class="picker-section">
          <label class="form-label">
            <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>
            </svg>
            Select Time
          </label>
          <div class="time-grid">
            <button
              v-for="slot in timeSlots" :key="slot"
              class="time-slot"
              :class="{ active: selSlot === slot, booked: bookedSlots.includes(slot) }"
              :disabled="bookedSlots.includes(slot)"
              @click="selSlot = slot"
            >{{ slot }}</button>
          </div>
        </div>

        <!-- Summary -->
        <div class="summary-box">
          <div class="sum-row"><span>Experience</span><span>{{ selected.name }}</span></div>
          <div class="sum-row"><span>Duration</span><span>{{ selected.duration }}</span></div>
          <div class="sum-row"><span>Date</span><span>{{ selDate }}</span></div>
          <div class="sum-row"><span>Time</span><span>{{ selSlot || '—' }}</span></div>
          <div class="gold-divider" />
          <div class="sum-row sum-total">
            <span>Investment</span>
            <span class="gold-text">฿{{ selected.price.toLocaleString() }}</span>
          </div>
        </div>

        <button class="btn btn-gold btn-block btn-lg" :disabled="!selSlot" @click="confirm">
          Confirm Reservation
        </button>
        <p class="modal-note">Complimentary cancellation up to 2 hours prior</p>
      </div>
    </div>

  </section>
</template>

<style scoped>
.toast {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  background: rgba(201,168,76,0.08);
  border: 1px solid var(--border-gold-bright);
  color: var(--gold-light);
  border-radius: var(--r-md);
  padding: var(--sp-3) var(--sp-4);
  font-size: 13px;
  margin-bottom: var(--sp-5);
}

/* Services grid */
.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--sp-5);
}

.svc-card {
  transition: transform 0.22s, box-shadow 0.22s;
  background: var(--surface-2);
}

.svc-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--sh-card), var(--sh-gold-hover);
}

.svc-visual {
  height: 200px;
  position: relative;
  overflow: hidden;
}

.svc-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
  transition: transform 0.5s ease;
}

.svc-card:hover .svc-img {
  transform: scale(1.07);
}

/* Luxury dark overlay */
.svc-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(0,0,0,0.1) 0%,
    rgba(0,0,0,0.55) 100%
  );
  pointer-events: none;
}

.svc-slots-badge {
  position: absolute;
  bottom: 10px; right: 10px;
  display: flex;
  align-items: center;
  gap: 4px;
  background: rgba(0,0,0,0.65);
  backdrop-filter: blur(4px);
  color: var(--gold-light);
  font-size: 10px;
  font-weight: 600;
  padding: 3px 9px;
  border-radius: var(--r-full);
  border: 1px solid var(--border-gold);
  letter-spacing: 0.04em;
  z-index: 2;
}

.svc-body { padding: var(--sp-4) var(--sp-5); }

.svc-meta {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
  color: var(--text-3);
  font-weight: 600;
  letter-spacing: 0.04em;
  margin-bottom: var(--sp-2);
}

.svc-name {
  font-family: var(--font-serif);
  font-size: 16px;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 6px;
  line-height: 1.3;
}

.svc-desc {
  font-size: 12px;
  color: var(--text-3);
  line-height: 1.6;
  margin-bottom: var(--sp-4);
}

.svc-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--sp-2);
}

.svc-price {
  font-family: var(--font-serif);
  font-size: 19px;
  font-weight: 700;
}

.svc-per { font-size: 11px; color: var(--text-3); }

/* Modal overlay */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(6px);
  z-index: 200;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: var(--sp-4);
}

.modal {
  width: 100%;
  max-width: 520px;
  max-height: 90vh;
  overflow-y: auto;
  padding: var(--sp-6);
  background: var(--surface-2);
}

.modal-hd {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: var(--sp-4);
}

.modal-title {
  font-family: var(--font-serif);
  font-size: 20px;
  font-weight: 700;
  color: var(--text);
}

.modal-sub {
  font-size: 12px;
  color: var(--text-3);
  margin-top: 3px;
  letter-spacing: 0.04em;
}

.close-btn {
  width: 30px; height: 30px;
  border-radius: var(--r-md);
  background: var(--surface-3);
  border: 1px solid var(--border);
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  color: var(--text-3);
  transition: all 0.15s;
}

.close-btn:hover { border-color: var(--border-gold); color: var(--gold-light); }

.picker-section { margin-bottom: var(--sp-5); }
.picker-section .form-label {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-bottom: var(--sp-2);
  color: var(--gold-deep);
}

/* Date tabs */
.date-tabs {
  display: flex;
  gap: var(--sp-2);
  overflow-x: auto;
  padding-bottom: 4px;
  scrollbar-width: none;
}
.date-tabs::-webkit-scrollbar { display: none; }

.date-tab {
  padding: 8px 16px;
  border-radius: var(--r-full);
  background: var(--surface-3);
  border: 1px solid var(--border-gold);
  font-family: var(--font-serif);
  font-size: 12px;
  font-weight: 600;
  color: var(--text-3);
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
  letter-spacing: 0.04em;
}

.date-tab:hover { border-color: var(--gold); color: var(--gold-light); }
.date-tab.active {
  background: var(--gold-gradient);
  background-size: 200% auto;
  border-color: transparent;
  color: #0A0807;
  animation: gold-shimmer 5s linear infinite;
}

@keyframes gold-shimmer {
  0%   { background-position: 0% center; }
  100% { background-position: 200% center; }
}

/* Time grid */
.time-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--sp-2);
}

.time-slot {
  padding: 9px;
  border-radius: var(--r-md);
  background: var(--surface-3);
  border: 1px solid var(--border-gold);
  font-size: 12px;
  font-weight: 600;
  color: var(--text-3);
  cursor: pointer;
  transition: all 0.15s;
  text-align: center;
  letter-spacing: 0.02em;
}

.time-slot:hover:not(:disabled) { border-color: var(--gold); color: var(--gold-light); }
.time-slot.active { background: rgba(201,168,76,0.15); border-color: var(--gold); color: var(--gold-light); box-shadow: var(--sh-gold); }
.time-slot.booked { opacity: 0.3; cursor: not-allowed; text-decoration: line-through; }

/* Summary */
.summary-box {
  background: var(--surface-3);
  border: 1px solid var(--border-gold);
  border-radius: var(--r-md);
  padding: var(--sp-4);
  margin-bottom: var(--sp-4);
}

.sum-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--text-3);
  padding: 5px 0;
}

.sum-row span:last-child { font-weight: 600; color: var(--text-2); }

.sum-total { font-size: 15px !important; }
.sum-total span:first-child { font-family: var(--font-serif); color: var(--text) !important; font-weight: 700 !important; }
.sum-total span:last-child { font-family: var(--font-serif); font-size: 18px; }

.btn:disabled { opacity: 0.35; cursor: not-allowed; }

.modal-note {
  font-size: 11px;
  color: var(--text-3);
  text-align: center;
  margin-top: var(--sp-2);
  letter-spacing: 0.04em;
}

/* Responsive */
@media (max-width: 1024px) { .services-grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 640px)  { .services-grid { grid-template-columns: 1fr; } .time-grid { grid-template-columns: repeat(3, 1fr); } }
</style>
