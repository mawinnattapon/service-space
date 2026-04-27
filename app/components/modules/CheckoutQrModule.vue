<script setup lang="ts">
/* ── Programmatic QR Code (21×21 grid) ─── */
const QR   = 21
const MOD  = 9      // px per module
const MAR  = 14     // margin
const SIZE = QR * MOD + MAR * 2

function applyFinder(g: number[][], sr: number, sc: number) {
  for (let r = 0; r < 7; r++) {
    for (let c = 0; c < 7; c++) {
      g[sr+r][sc+c] = (r===0||r===6||c===0||c===6) ? 1
        : (r>=2&&r<=4&&c>=2&&c<=4) ? 1 : 0
    }
  }
}

const qrGrid = computed(() => {
  const g: number[][] = Array.from({length:QR}, () => Array(QR).fill(0))
  applyFinder(g, 0, 0); applyFinder(g, 0, 14); applyFinder(g, 14, 0)
  for (let i = 8; i <= 12; i++) { g[6][i] = i%2===0 ? 1:0; g[i][6] = i%2===0 ? 1:0 }
  for (let r=15;r<=19;r++) for (let c=15;c<=19;c++) {
    g[r][c] = (r===15||r===19||c===15||c===19) ? 1 : (r===17&&c===17) ? 1 : 0
  }
  for (let r=0;r<QR;r++) for (let c=0;c<QR;c++) {
    if (r<9&&c<9||r<9&&c>12||r>12&&c<9) continue
    if (r===6||c===6) continue
    if (r>=15&&c>=15) continue
    g[r][c] = ((r*31+c*17+r*c)%5) < 2 ? 1 : 0
  }
  return g
})

const mx = (c: number) => MAR + c * MOD
const my = (r: number) => MAR + r * MOD

/* ── Billing ─────────────────────────── */
const groups = [
  { cat:'Room Charges', items:[
    { name:'Deluxe Ocean Suite (2 nights)', amt:16800 },
  ]},
  { cat:'Dining', items:[
    { name:'Wagyu Gourmet Burger', amt:1200 },
    { name:'Pasta Carbonara',       amt:880 },
    { name:'Signature Mango Bloom × 2', amt:760 },
  ]},
  { cat:'Spa & Services', items:[
    { name:'Royal Spa Treatment',   amt:3800 },
    { name:'Sunrise Yoga',          amt:1200 },
  ]},
]

const subtotal = computed(() => groups.flatMap(g => g.items).reduce((s,i)=>s+i.amt, 0))
const vat      = computed(() => Math.round(subtotal.value * 0.07))
const total    = computed(() => subtotal.value + vat.value)

const requested = ref(false)

function requestCheckout() { requested.value = true }
function printQr()         { window.print() }
</script>

<template>
  <section class="module-section">
    <div class="section-header">
      <h2 class="section-title gold-text">Checkout &amp; Access QR</h2>
      <p class="section-subtitle">Review your folio, settle payment, or print your access code</p>
    </div>

    <div v-if="requested" class="toast">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12"/>
      </svg>
      Checkout request received. Your personal concierge will be with you shortly.
    </div>

    <div class="checkout-layout">

      <!-- ── Folio ── -->
      <div class="folio-card card-gold">
        <div class="folio-hd">
          <div class="folio-hd-left">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
              <rect x="1" y="4" width="22" height="16" rx="2" ry="2"/>
              <line x1="1" y1="10" x2="23" y2="10"/>
            </svg>
            <span>Guest Folio — Suite 301</span>
          </div>
          <span class="badge badge-gold">PREVIEW</span>
        </div>

        <div class="folio-body">
          <div v-for="group in groups" :key="group.cat" class="folio-group">
            <div class="group-cat">{{ group.cat }}</div>
            <div v-for="item in group.items" :key="item.name" class="folio-row">
              <span class="folio-name">{{ item.name }}</span>
              <span class="folio-amt">฿{{ item.amt.toLocaleString() }}</span>
            </div>
          </div>

          <div class="gold-divider" />
          <div class="folio-row sub-row"><span>Subtotal</span><span>฿{{ subtotal.toLocaleString() }}</span></div>
          <div class="folio-row sub-row"><span>VAT (7%)</span><span>฿{{ vat.toLocaleString() }}</span></div>
          <div class="gold-divider" />
          <div class="folio-row total-row">
            <span>Total Due</span>
            <span class="total-figure gold-text">฿{{ total.toLocaleString() }}</span>
          </div>
        </div>

        <div class="folio-actions">
          <button
            class="btn btn-gold btn-block btn-lg"
            :disabled="requested"
            @click="requestCheckout"
          >
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
              <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/>
              <polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/>
            </svg>
            {{ requested ? 'Checkout Requested' : 'Request Checkout' }}
          </button>
          <button class="btn btn-outline-gold btn-block">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
              <rect x="1" y="4" width="22" height="16" rx="2" ry="2"/>
              <line x1="1" y1="10" x2="23" y2="10"/>
            </svg>
            Pay Online
          </button>
        </div>
      </div>

      <!-- ── QR Panel ── -->
      <div class="qr-panel">
        <!-- Gold frame card -->
        <div class="qr-frame card-gold">
          <!-- Frame corner decorations -->
          <span class="corner c-tl" aria-hidden="true" />
          <span class="corner c-tr" aria-hidden="true" />
          <span class="corner c-bl" aria-hidden="true" />
          <span class="corner c-br" aria-hidden="true" />

          <div class="qr-inner">
            <div class="qr-eyebrow">
              <span class="ey-line" /><span class="ey-text">ACCESS QR</span><span class="ey-line" />
            </div>

            <div class="qr-code-wrap">
              <!-- Polished marble texture behind QR -->
              <div class="qr-marble" aria-hidden="true" />
              <svg
                :width="SIZE" :height="SIZE"
                :viewBox="`0 0 ${SIZE} ${SIZE}`"
                xmlns="http://www.w3.org/2000/svg"
                class="qr-svg"
              >
                <!-- White background -->
                <rect width="100%" height="100%" fill="#F5F1E8" rx="4"/>
                <!-- Finder pattern corner accent -->
                <rect x="2" y="2" :width="SIZE-4" :height="SIZE-4" rx="4" fill="none" stroke="rgba(201,168,76,0.3)" stroke-width="1"/>
                <!-- Modules -->
                <template v-for="(row, r) in qrGrid" :key="r">
                  <rect
                    v-for="(cell, c) in row"
                    v-if="cell === 1"
                    :key="c"
                    :x="mx(c)" :y="my(r)"
                    :width="MOD-1" :height="MOD-1"
                    rx="1"
                    fill="#0D0D12"
                  />
                </template>
              </svg>
            </div>

            <p class="qr-tagline">SCAN TO ACCESS ALL SERVICES</p>

            <div class="qr-meta">
              <div class="qr-meta-row"><span>Space ID</span><code>RM-301-APR-2026</code></div>
              <div class="qr-meta-row"><span>Tenant</span><code>SPACE-RESORT-001</code></div>
              <div class="qr-meta-row"><span>Valid Until</span><code>Apr 30, 2026 · 12:00</code></div>
            </div>

            <div class="gold-divider" />

            <button class="btn btn-gold btn-block" style="font-size:12px;letter-spacing:0.14em;" @click="printQr">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <polyline points="6 9 6 2 18 2 18 9"/>
                <path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/>
                <rect x="6" y="14" width="12" height="8"/>
              </svg>
              PRINT DYNAMIC ACCESS QR
            </button>
          </div>
        </div>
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

.checkout-layout {
  display: grid;
  grid-template-columns: 1fr 400px;
  gap: var(--sp-6);
  align-items: start;
}

/* ── Folio Card ── */
.folio-card { background: var(--surface-2); }

.folio-hd {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--sp-4) var(--sp-5);
  border-bottom: 1px solid var(--border-gold);
}

.folio-hd-left {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  font-family: var(--font-serif);
  font-size: 14px;
  font-weight: 600;
  color: var(--text-2);
}

.folio-hd-left svg { color: var(--gold); }

.folio-body {
  padding: var(--sp-5);
}

.folio-group {
  margin-bottom: var(--sp-5);
}

.group-cat {
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--gold-deep);
  margin-bottom: var(--sp-2);
  padding-bottom: var(--sp-1);
  border-bottom: 1px solid rgba(201,168,76,0.12);
}

.folio-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 7px 0;
  font-size: 14px;
  color: var(--text-2);
}

.folio-name { flex: 1; padding-right: var(--sp-4); }

.folio-amt {
  font-family: var(--font-serif);
  font-weight: 600;
  color: var(--text);
  white-space: nowrap;
}

.sub-row { font-size: 13px; color: var(--text-3); }
.sub-row span:last-child { color: var(--text-2) !important; font-weight: 500; }

.total-row {
  padding-top: var(--sp-3);
}

.total-row span:first-child {
  font-family: var(--font-serif);
  font-size: 17px;
  font-weight: 700;
  color: var(--text);
}

.total-figure {
  font-family: var(--font-serif);
  font-size: 26px !important;
  font-weight: 800 !important;
}

.folio-actions {
  padding: var(--sp-4) var(--sp-5) var(--sp-5);
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  border-top: 1px solid var(--border-gold);
}

.btn:disabled { opacity: 0.4; cursor: not-allowed; animation: none; }

/* ── QR Panel ── */
.qr-frame {
  position: relative;
  background: var(--surface-2);
  padding: 0;
}

/* Gold corner brackets */
.corner {
  position: absolute;
  width: 20px;
  height: 20px;
  z-index: 3;
}

.corner::before, .corner::after {
  content: '';
  position: absolute;
  background: var(--gold);
  border-radius: 1px;
}

.c-tl { top: -1px; left: -1px; }
.c-tl::before { width: 100%; height: 2px; top: 0; left: 0; }
.c-tl::after  { width: 2px; height: 100%; top: 0; left: 0; }

.c-tr { top: -1px; right: -1px; }
.c-tr::before { width: 100%; height: 2px; top: 0; right: 0; }
.c-tr::after  { width: 2px; height: 100%; top: 0; right: 0; }

.c-bl { bottom: -1px; left: -1px; }
.c-bl::before { width: 100%; height: 2px; bottom: 0; left: 0; }
.c-bl::after  { width: 2px; height: 100%; bottom: 0; left: 0; }

.c-br { bottom: -1px; right: -1px; }
.c-br::before { width: 100%; height: 2px; bottom: 0; right: 0; }
.c-br::after  { width: 2px; height: 100%; bottom: 0; right: 0; }

.qr-inner {
  padding: var(--sp-6);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--sp-4);
  text-align: center;
}

/* Eyebrow */
.qr-eyebrow {
  display: flex;
  align-items: center;
  gap: var(--sp-3);
  width: 100%;
}

.ey-line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border-gold-bright));
}

.ey-line:last-child {
  background: linear-gradient(90deg, var(--border-gold-bright), transparent);
}

.ey-text {
  font-size: 9px;
  font-weight: 800;
  letter-spacing: 0.24em;
  color: var(--gold-deep);
  white-space: nowrap;
}

/* QR code wrapper */
.qr-code-wrap {
  position: relative;
  border-radius: var(--r-lg);
  overflow: hidden;
  box-shadow: 0 0 0 6px rgba(201,168,76,0.1), 0 0 0 7px rgba(201,168,76,0.25), var(--sh-card);
}

/* Marble texture underneath QR */
.qr-marble {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 50% 30% at 30% 40%, rgba(201,168,76,0.04) 0%, transparent 60%),
    radial-gradient(ellipse 40% 50% at 70% 70%, rgba(201,168,76,0.03) 0%, transparent 55%);
  pointer-events: none;
  z-index: 1;
}

.qr-svg {
  display: block;
  border-radius: var(--r-lg);
  position: relative;
  z-index: 2;
}

.qr-tagline {
  font-family: var(--font-serif);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--gold-deep);
}

/* QR meta info */
.qr-meta {
  width: 100%;
  background: var(--surface-3);
  border: 1px solid var(--border-gold);
  border-radius: var(--r-md);
  padding: var(--sp-3) var(--sp-4);
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
}

.qr-meta-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.qr-meta-row span {
  font-size: 11px;
  color: var(--text-3);
  letter-spacing: 0.04em;
}

.qr-meta-row code {
  font-size: 11px;
  color: var(--gold-light);
  font-family: 'SF Mono', 'Fira Code', monospace;
  background: rgba(201,168,76,0.08);
  padding: 2px 8px;
  border-radius: var(--r-sm);
  border: 1px solid rgba(201,168,76,0.15);
  letter-spacing: 0.02em;
}

/* Responsive */
@media (max-width: 1100px) {
  .checkout-layout { grid-template-columns: 1fr; }
  .qr-frame { max-width: 420px; margin: 0 auto; }
}
</style>
