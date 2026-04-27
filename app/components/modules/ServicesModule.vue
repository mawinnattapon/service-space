<script setup lang="ts">
interface Service {
  id: number
  name: string
  desc: string
  duration: string
  price: number
  gradient: string
  icon: string
  available: number
}

const services: Service[] = [
  { id: 1, name: 'Spa Session', desc: 'Full body Thai massage with aromatherapy oils', duration: '90 min', price: 1800, gradient: 'linear-gradient(135deg,#a78bfa,#7c3aed)', icon: '💆', available: 4 },
  { id: 2, name: 'Island Tour', desc: 'Half-day snorkeling and island hopping adventure', duration: '4 hrs', price: 2400, gradient: 'linear-gradient(135deg,#38bdf8,#0284c7)', icon: '🚤', available: 8 },
  { id: 3, name: 'Yoga Class', desc: 'Morning vinyasa yoga session at the ocean pavilion', duration: '60 min', price: 650, gradient: 'linear-gradient(135deg,#4ade80,#16a34a)', icon: '🧘', available: 12 },
  { id: 4, name: 'Private Chef', desc: 'In-room dining experience with personal chef', duration: '2 hrs', price: 4500, gradient: 'linear-gradient(135deg,#fbbf24,#d97706)', icon: '👨‍🍳', available: 2 },
  { id: 5, name: 'Sunset Cruise', desc: 'Romantic dinner cruise at golden hour', duration: '3 hrs', price: 3200, gradient: 'linear-gradient(135deg,#fb923c,#ea580c)', icon: '🌅', available: 6 },
  { id: 6, name: 'Gym & Pool', desc: 'Unlimited access to fitness center and infinity pool', duration: 'Full day', price: 350, gradient: 'linear-gradient(135deg,#22d3ee,#0891b2)', icon: '🏊', available: 20 },
]

const selectedService = ref<Service | null>(null)
const selectedDate = ref('')
const selectedSlot = ref('')
const bookingConfirmed = ref(false)

// Generate next 7 days
const dates = computed(() => {
  const result = []
  const now = new Date(2026, 3, 28) // Apr 28 2026
  for (let i = 0; i < 7; i++) {
    const d = new Date(now)
    d.setDate(now.getDate() + i)
    result.push({
      value: d.toISOString().split('T')[0],
      label: i === 0 ? 'Today' : i === 1 ? 'Tomorrow' : d.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric' }),
    })
  }
  return result
})

const timeSlots = ['08:00', '09:00', '10:00', '11:00', '12:00', '13:00', '14:00', '15:00', '16:00', '17:00', '18:00', '19:00']
const bookedSlots = ['09:00', '12:00', '15:00', '17:00']

function openBooking(service: Service) {
  selectedService.value = service
  selectedDate.value = dates.value[0].value
  selectedSlot.value = ''
}

function closeBooking() {
  selectedService.value = null
  selectedSlot.value = ''
}

function confirmBooking() {
  if (!selectedSlot.value) return
  bookingConfirmed.value = true
  closeBooking()
  setTimeout(() => { bookingConfirmed.value = false }, 5000)
}
</script>

<template>
  <section class="module-section">
    <div class="section-header">
      <h2 class="section-title">Services & Reservations</h2>
      <p class="section-subtitle">Book exclusive experiences during your stay</p>
    </div>

    <!-- Booking confirmed toast -->
    <div v-if="bookingConfirmed" class="toast-success">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12" />
      </svg>
      Booking confirmed! Check your email for details.
    </div>

    <!-- Service Cards -->
    <div class="services-grid">
      <div v-for="service in services" :key="service.id" class="service-card card">
        <div class="service-img" :style="{ background: service.gradient }">
          <span class="service-icon">{{ service.icon }}</span>
          <div class="service-avail">
            <svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
              <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/>
              <path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/>
            </svg>
            {{ service.available }} slots left
          </div>
        </div>
        <div class="service-body">
          <div class="service-meta">
            <span class="service-duration">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
                <circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>
              </svg>
              {{ service.duration }}
            </span>
          </div>
          <h3 class="service-name">{{ service.name }}</h3>
          <p class="service-desc">{{ service.desc }}</p>
          <div class="service-footer">
            <div>
              <span class="service-price">฿{{ service.price.toLocaleString() }}</span>
              <span class="service-per"> / person</span>
            </div>
            <button class="btn btn-primary btn-sm" @click="openBooking(service)">
              BOOK NOW
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Booking Modal -->
    <div v-if="selectedService" class="modal-overlay" @click.self="closeBooking">
      <div class="modal card">
        <div class="modal-header">
          <div>
            <h3 class="modal-title">{{ selectedService.name }}</h3>
            <p class="modal-sub">Select date and time slot</p>
          </div>
          <button class="modal-close" @click="closeBooking">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
              <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </button>
        </div>

        <!-- Date Picker -->
        <div class="picker-section">
          <label class="form-label">Select Date</label>
          <div class="date-tabs">
            <button
              v-for="d in dates"
              :key="d.value"
              class="date-tab"
              :class="{ active: selectedDate === d.value }"
              @click="selectedDate = d.value; selectedSlot = ''"
            >
              {{ d.label }}
            </button>
          </div>
        </div>

        <!-- Time Slots -->
        <div class="picker-section">
          <label class="form-label">Select Time</label>
          <div class="time-grid">
            <button
              v-for="slot in timeSlots"
              :key="slot"
              class="time-slot"
              :class="{
                active: selectedSlot === slot,
                booked: bookedSlots.includes(slot),
              }"
              :disabled="bookedSlots.includes(slot)"
              @click="selectedSlot = slot"
            >
              {{ slot }}
            </button>
          </div>
        </div>

        <!-- Summary -->
        <div class="booking-summary">
          <div class="summary-row">
            <span>Service</span><span>{{ selectedService.name }}</span>
          </div>
          <div class="summary-row">
            <span>Duration</span><span>{{ selectedService.duration }}</span>
          </div>
          <div class="summary-row">
            <span>Date</span><span>{{ selectedDate }}</span>
          </div>
          <div class="summary-row">
            <span>Time</span><span>{{ selectedSlot || '—' }}</span>
          </div>
          <div class="summary-row total-row">
            <span>Total</span><span>฿{{ selectedService.price.toLocaleString() }}</span>
          </div>
        </div>

        <button
          class="btn btn-primary btn-block btn-lg"
          :disabled="!selectedSlot"
          @click="confirmBooking"
        >
          Confirm Booking
        </button>
        <p class="booking-note">Free cancellation up to 2 hours before</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.toast-success {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  background: var(--c-success-light);
  color: var(--c-success-text);
  border: 1px solid var(--c-success);
  border-radius: var(--r-md);
  padding: var(--sp-3) var(--sp-4);
  font-size: 14px;
  font-weight: 500;
  margin-bottom: var(--sp-5);
}

/* Services grid */
.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--sp-5);
}

.service-card {
  transition: transform 0.15s, box-shadow 0.15s;
}

.service-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--sh-lg);
}

.service-img {
  height: 160px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.service-icon {
  font-size: 56px;
  filter: drop-shadow(0 4px 12px rgba(0,0,0,0.2));
}

.service-avail {
  position: absolute;
  bottom: 10px;
  right: 10px;
  display: flex;
  align-items: center;
  gap: 4px;
  background: rgba(0,0,0,0.5);
  color: white;
  font-size: 11px;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: var(--r-full);
  backdrop-filter: blur(4px);
}

.service-body {
  padding: var(--sp-4);
}

.service-meta {
  margin-bottom: var(--sp-2);
}

.service-duration {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: var(--c-text-3);
  font-weight: 600;
}

.service-name {
  font-size: 16px;
  font-weight: 700;
  color: var(--c-text);
  margin-bottom: 4px;
}

.service-desc {
  font-size: 13px;
  color: var(--c-text-2);
  line-height: 1.5;
  margin-bottom: var(--sp-4);
}

.service-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--sp-2);
}

.service-price {
  font-size: 18px;
  font-weight: 800;
  color: var(--c-primary);
}

.service-per {
  font-size: 12px;
  color: var(--c-text-3);
}

/* Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.5);
  backdrop-filter: blur(4px);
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
}

.modal-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: var(--sp-5);
}

.modal-title {
  font-size: 20px;
  font-weight: 800;
}

.modal-sub {
  font-size: 13px;
  color: var(--c-text-3);
  margin-top: 2px;
}

.modal-close {
  width: 32px;
  height: 32px;
  border-radius: var(--r-md);
  background: var(--c-surface-2);
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--c-text-2);
  transition: background 0.15s;
}

.modal-close:hover { background: var(--c-border); }

/* Picker */
.picker-section {
  margin-bottom: var(--sp-5);
}

.picker-section .form-label {
  margin-bottom: var(--sp-2);
  display: block;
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
  background: var(--c-surface-2);
  border: 1.5px solid var(--c-border);
  font-size: 13px;
  font-weight: 600;
  color: var(--c-text-2);
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.15s;
}

.date-tab:hover { border-color: var(--c-primary); color: var(--c-primary-text); }
.date-tab.active { background: var(--c-primary); border-color: var(--c-primary); color: white; }

/* Time grid */
.time-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--sp-2);
}

.time-slot {
  padding: 9px;
  border-radius: var(--r-md);
  background: var(--c-surface-2);
  border: 1.5px solid var(--c-border);
  font-size: 13px;
  font-weight: 600;
  color: var(--c-text-2);
  cursor: pointer;
  transition: all 0.15s;
  text-align: center;
}

.time-slot:hover:not(:disabled) { border-color: var(--c-primary); color: var(--c-primary-text); }
.time-slot.active { background: var(--c-primary); border-color: var(--c-primary); color: white; }
.time-slot.booked { background: var(--c-surface-2); color: var(--c-text-3); cursor: not-allowed; text-decoration: line-through; opacity: 0.5; }

/* Booking summary */
.booking-summary {
  background: var(--c-surface-2);
  border-radius: var(--r-md);
  padding: var(--sp-4);
  margin-bottom: var(--sp-4);
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
}

.summary-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--c-text-2);
}

.summary-row span:last-child { font-weight: 600; color: var(--c-text); }

.total-row {
  padding-top: var(--sp-2);
  border-top: 1.5px solid var(--c-border);
  margin-top: var(--sp-2);
  font-size: 15px !important;
  font-weight: 700 !important;
}

.total-row span { color: var(--c-text) !important; }
.total-row span:last-child { color: var(--c-primary) !important; font-size: 17px; }

.btn:disabled { opacity: 0.45; cursor: not-allowed; }

.booking-note {
  font-size: 12px;
  color: var(--c-text-3);
  text-align: center;
  margin-top: var(--sp-2);
}

/* Responsive */
@media (max-width: 1024px) {
  .services-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 640px) {
  .services-grid { grid-template-columns: 1fr; }
  .time-grid { grid-template-columns: repeat(3, 1fr); }
}
</style>
