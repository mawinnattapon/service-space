<script setup lang="ts">
// QR code pattern — programmatic 21×21 grid
const QR_SIZE = 21
const MODULE_PX = 9
const MARGIN = 14
const SVG_SIZE = QR_SIZE * MODULE_PX + MARGIN * 2

// Build finder pattern (7×7) at (startRow, startCol)
function applyFinder(grid: number[][], sr: number, sc: number) {
  for (let r = 0; r < 7; r++) {
    for (let c = 0; c < 7; c++) {
      if (r === 0 || r === 6 || c === 0 || c === 6) grid[sr + r][sc + c] = 1
      else if (r >= 2 && r <= 4 && c >= 2 && c <= 4) grid[sr + r][sc + c] = 1
      else grid[sr + r][sc + c] = 0
    }
  }
}

const qrGrid = computed(() => {
  const grid: number[][] = Array.from({ length: QR_SIZE }, () => Array(QR_SIZE).fill(0))

  // Finder patterns
  applyFinder(grid, 0, 0)      // top-left
  applyFinder(grid, 0, 14)     // top-right
  applyFinder(grid, 14, 0)     // bottom-left

  // Separators (already 0)

  // Timing patterns (row 6 and col 6, cols/rows 8–12)
  for (let i = 8; i <= 12; i++) {
    grid[6][i] = i % 2 === 0 ? 1 : 0
    grid[i][6] = i % 2 === 0 ? 1 : 0
  }

  // Alignment pattern (version 1 has none, let's add one at 16,16)
  for (let r = 15; r <= 19; r++) {
    for (let c = 15; c <= 19; c++) {
      if (r === 15 || r === 19 || c === 15 || c === 19) grid[r][c] = 1
      else if (r === 17 && c === 17) grid[r][c] = 1
      else grid[r][c] = 0
    }
  }

  // Data area — pseudo-random fill
  for (let r = 0; r < QR_SIZE; r++) {
    for (let c = 0; c < QR_SIZE; c++) {
      // Skip reserved areas
      if (r < 9 && c < 9) continue          // top-left finder + format
      if (r < 9 && c > 12) continue         // top-right finder + format
      if (r > 12 && c < 9) continue         // bottom-left finder + format
      if (r === 6 || c === 6) continue       // timing
      if (r >= 15 && c >= 15) continue       // alignment
      // Pseudo-random using a simple hash
      const v = (r * 31 + c * 17 + r * c) % 5
      grid[r][c] = v < 2 ? 1 : 0
    }
  }

  return grid
})

function moduleX(c: number) { return MARGIN + c * MODULE_PX }
function moduleY(r: number) { return MARGIN + r * MODULE_PX }

// Billing data
const billingItems = [
  { category: 'Room Charges', items: [
    { name: 'Deluxe Room (2 nights)', amount: 8400 },
  ]},
  { category: 'Dining', items: [
    { name: 'Gourmet Burger', amount: 520 },
    { name: 'Pasta Carbonara', amount: 390 },
    { name: 'Mango Smoothie × 2', amount: 360 },
  ]},
  { category: 'Services', items: [
    { name: 'Spa Session', amount: 1800 },
    { name: 'Yoga Class', amount: 650 },
  ]},
]

const subtotal = computed(() =>
  billingItems.flatMap(g => g.items).reduce((s, i) => s + i.amount, 0)
)
const tax = computed(() => Math.round(subtotal.value * 0.07))
const total = computed(() => subtotal.value + tax.value)

const checkoutRequested = ref(false)

function requestCheckout() {
  checkoutRequested.value = true
}

function printQr() {
  window.print()
}
</script>

<template>
  <section class="module-section">
    <div class="section-header">
      <h2 class="section-title">Checkout & QR Access</h2>
      <p class="section-subtitle">Review charges, request checkout, or scan to access all services</p>
    </div>

    <!-- Checkout request banner -->
    <div v-if="checkoutRequested" class="checkout-banner">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12" />
      </svg>
      Checkout request received! Front desk will prepare your folio shortly.
    </div>

    <div class="checkout-layout">
      <!-- Billing Summary -->
      <div class="billing-panel">
        <div class="billing-card card">
          <div class="billing-card-header">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="var(--c-primary)" stroke-width="2" stroke-linecap="round">
              <rect x="1" y="4" width="22" height="16" rx="2" ry="2"/>
              <line x1="1" y1="10" x2="23" y2="10"/>
            </svg>
            <span>Billing Summary — Room 301</span>
          </div>

          <div class="billing-body">
            <div v-for="group in billingItems" :key="group.category" class="billing-group">
              <div class="group-label">{{ group.category }}</div>
              <div v-for="item in group.items" :key="item.name" class="billing-row">
                <span>{{ item.name }}</span>
                <span>฿{{ item.amount.toLocaleString() }}</span>
              </div>
            </div>

            <div class="billing-divider" />

            <div class="billing-row sub-row">
              <span>Subtotal</span>
              <span>฿{{ subtotal.toLocaleString() }}</span>
            </div>
            <div class="billing-row sub-row">
              <span>VAT (7%)</span>
              <span>฿{{ tax.toLocaleString() }}</span>
            </div>

            <div class="billing-divider" />

            <div class="billing-row total-row">
              <span>Total Due</span>
              <span class="total-amount">฿{{ total.toLocaleString() }}</span>
            </div>
          </div>

          <!-- Checkout Actions -->
          <div class="billing-actions">
            <button
              class="btn btn-primary btn-block btn-lg"
              :disabled="checkoutRequested"
              @click="requestCheckout"
            >
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/>
                <polyline points="16 17 21 12 16 7"/>
                <line x1="21" y1="12" x2="9" y2="12"/>
              </svg>
              {{ checkoutRequested ? 'Checkout Requested' : 'Request Checkout' }}
            </button>
            <button class="btn btn-ghost btn-block">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
                <rect x="1" y="4" width="22" height="16" rx="2" ry="2"/><line x1="1" y1="10" x2="23" y2="10"/>
              </svg>
              Pay Online
            </button>
          </div>
        </div>
      </div>

      <!-- QR Code Panel -->
      <div class="qr-panel">
        <div class="qr-card card">
          <div class="qr-label-top">SCAN TO ACCESS ALL SERVICES</div>
          <p class="qr-sub">Point your camera at the QR code to instantly access all hotel services</p>

          <!-- QR SVG -->
          <div class="qr-wrapper">
            <svg
              :width="SVG_SIZE"
              :height="SVG_SIZE"
              :viewBox="`0 0 ${SVG_SIZE} ${SVG_SIZE}`"
              xmlns="http://www.w3.org/2000/svg"
              class="qr-svg"
            >
              <rect width="100%" height="100%" fill="white" />
              <rect
                x="4" y="4"
                :width="SVG_SIZE - 8" :height="SVG_SIZE - 8"
                fill="none" stroke="#E2E8F0" stroke-width="1.5" rx="4"
              />
              <template v-for="(row, r) in qrGrid" :key="r">
                <rect
                  v-for="(cell, c) in row"
                  v-if="cell === 1"
                  :key="c"
                  :x="moduleX(c)"
                  :y="moduleY(r)"
                  :width="MODULE_PX - 1"
                  :height="MODULE_PX - 1"
                  rx="1"
                  fill="#1E293B"
                />
              </template>
            </svg>
          </div>

          <div class="qr-info">
            <div class="qr-info-row">
              <span class="qr-info-label">Space ID</span>
              <code class="qr-info-val">RM-301-2026-04</code>
            </div>
            <div class="qr-info-row">
              <span class="qr-info-label">Tenant</span>
              <code class="qr-info-val">MH-RESORT-001</code>
            </div>
            <div class="qr-info-row">
              <span class="qr-info-label">Valid Until</span>
              <code class="qr-info-val">Apr 30, 2026</code>
            </div>
          </div>

          <button class="btn btn-primary btn-block" @click="printQr">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="6 9 6 2 18 2 18 9"/>
              <path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/>
              <rect x="6" y="14" width="12" height="8"/>
            </svg>
            PRINT QR CODE
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.checkout-banner {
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

.checkout-layout {
  display: grid;
  grid-template-columns: 1fr 380px;
  gap: var(--sp-6);
  align-items: start;
}

/* Billing */
.billing-card-header {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  padding: var(--sp-4) var(--sp-5);
  border-bottom: 1px solid var(--c-border);
  font-size: 14px;
  font-weight: 700;
  color: var(--c-text);
}

.billing-body {
  padding: var(--sp-5);
}

.billing-group {
  margin-bottom: var(--sp-4);
}

.group-label {
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--c-text-3);
  margin-bottom: var(--sp-2);
  padding-bottom: var(--sp-1);
  border-bottom: 1px solid var(--c-border-light);
}

.billing-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 6px 0;
  font-size: 14px;
  color: var(--c-text-2);
}

.billing-row span:last-child {
  font-weight: 600;
  color: var(--c-text);
}

.billing-divider {
  height: 1px;
  background: var(--c-border);
  margin: var(--sp-3) 0;
}

.sub-row {
  font-size: 13px;
  color: var(--c-text-3);
}

.sub-row span:last-child {
  color: var(--c-text-2) !important;
  font-weight: 500 !important;
}

.total-row {
  font-size: 17px !important;
  font-weight: 700 !important;
  padding-top: var(--sp-2);
}

.total-amount {
  font-size: 22px !important;
  font-weight: 800 !important;
  color: var(--c-primary) !important;
}

.billing-actions {
  padding: var(--sp-4) var(--sp-5) var(--sp-5);
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  border-top: 1px solid var(--c-border-light);
}

.btn:disabled { opacity: 0.55; cursor: not-allowed; }

/* QR Panel */
.qr-card {
  padding: var(--sp-6);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--sp-4);
  text-align: center;
}

.qr-label-top {
  font-size: 13px;
  font-weight: 800;
  letter-spacing: 0.1em;
  color: var(--c-primary-text);
  background: var(--c-primary-light);
  padding: 6px 18px;
  border-radius: var(--r-full);
}

.qr-sub {
  font-size: 13px;
  color: var(--c-text-3);
  line-height: 1.5;
  max-width: 280px;
}

.qr-wrapper {
  padding: var(--sp-4);
  background: white;
  border-radius: var(--r-lg);
  box-shadow: var(--sh-md);
  border: 1px solid var(--c-border);
}

.qr-svg {
  display: block;
}

.qr-info {
  width: 100%;
  background: var(--c-surface-2);
  border-radius: var(--r-md);
  padding: var(--sp-3) var(--sp-4);
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
}

.qr-info-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.qr-info-label {
  font-size: 12px;
  color: var(--c-text-3);
  font-weight: 500;
}

.qr-info-val {
  font-size: 12px;
  color: var(--c-text);
  font-weight: 600;
  font-family: 'SF Mono', 'Fira Code', monospace;
  background: white;
  padding: 2px 8px;
  border-radius: var(--r-sm);
  border: 1px solid var(--c-border);
}

/* Responsive */
@media (max-width: 1024px) {
  .checkout-layout { grid-template-columns: 1fr; }
  .qr-card { max-width: 400px; margin: 0 auto; }
}
</style>
