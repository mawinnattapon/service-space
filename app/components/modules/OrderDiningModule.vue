<script setup lang="ts">
interface MenuItem {
  id: number; name: string; desc: string; price: number; category: string
  image: string; tag?: string
}

const activeCategory = ref('all')
const categories = ['all', 'main', 'pasta', 'salad', 'dessert', 'drinks']

const menuItems: MenuItem[] = [
  { id:1, name:'Wagyu Gourmet Burger',   desc:'A5 Wagyu patty, truffle aioli, caramelized onion confit',   price:1200, category:'main',    tag:"Chef's Pick", image:'https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=800&q=80&auto=format&fit=crop' },
  { id:2, name:'Pasta Carbonara',         desc:'Hand-rolled spaghetti, guanciale, 24-month aged Pecorino',  price:880,  category:'pasta',                     image:'https://images.unsplash.com/photo-1621996346565-e3dbc646d9a9?w=800&q=80&auto=format&fit=crop' },
  { id:3, name:'Atlantic Grilled Salmon', desc:'Slow-roasted with lemon beurre blanc, micro-herbs',          price:1450, category:'main',    tag:'Signature',   image:'https://images.unsplash.com/photo-1467003909585-2f8a72700288?w=800&q=80&auto=format&fit=crop' },
  { id:4, name:'Caesar Supreme',          desc:'Baby romaine, house-smoked anchovy, parmesan snow',          price:620,  category:'salad',                     image:'https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?w=800&q=80&auto=format&fit=crop' },
  { id:5, name:'Chocolate Soufflé',       desc:'70% Valrhona, warm center, crème anglaise',                  price:580,  category:'dessert', tag:'Order Ahead', image:'https://images.unsplash.com/photo-1551024601-bec78aea704b?w=800&q=80&auto=format&fit=crop' },
  { id:6, name:'Signature Mango Bloom',   desc:'Fresh Alphonso mango, coconut foam, lychee caviar',          price:380,  category:'drinks',                    image:'https://images.unsplash.com/photo-1546173159-315724a31696?w=800&q=80&auto=format&fit=crop' },
]

const filteredItems = computed(() =>
  activeCategory.value === 'all' ? menuItems : menuItems.filter(i => i.category === activeCategory.value)
)

interface CartItem extends MenuItem { qty: number }
const cart = ref<CartItem[]>([])
const cartOpen = ref(false)
const orderPlaced = ref(false)

const cartCount  = computed(() => cart.value.reduce((s, i) => s + i.qty, 0))
const cartTotal  = computed(() => cart.value.reduce((s, i) => s + i.price * i.qty, 0))

function addToCart(item: MenuItem) {
  const ex = cart.value.find(c => c.id === item.id)
  if (ex) ex.qty++
  else cart.value.push({ ...item, qty: 1 })
}

function removeFromCart(id: number) {
  const idx = cart.value.findIndex(c => c.id === id)
  if (idx !== -1) {
    if (cart.value[idx].qty > 1) cart.value[idx].qty--
    else cart.value.splice(idx, 1)
  }
}

function getQty(id: number) { return cart.value.find(c => c.id === id)?.qty ?? 0 }

function placeOrder() {
  if (!cart.value.length) return
  cart.value = []; cartOpen.value = false
  orderPlaced.value = true
  setTimeout(() => { orderPlaced.value = false }, 4500)
}
</script>

<template>
  <section class="module-section">

    <!-- Header -->
    <div class="dining-hd">
      <div class="section-header" style="margin-bottom:0">
        <h2 class="section-title gold-text">Order Dining</h2>
        <p class="section-subtitle">Culinary excellence delivered to your suite</p>
      </div>
      <button class="cart-btn" :class="{ 'has-items': cartCount > 0 }" @click="cartOpen = !cartOpen">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/>
          <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/>
        </svg>
        <span v-if="cartCount > 0" class="cart-badge">{{ cartCount }}</span>
        My Order
        <span v-if="cartTotal > 0" class="cart-amount">฿{{ cartTotal.toLocaleString() }}</span>
      </button>
    </div>

    <!-- Toast -->
    <div v-if="orderPlaced" class="toast">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12"/>
      </svg>
      Your order has been received. Estimated delivery: 25–35 minutes.
    </div>

    <!-- Category Tabs -->
    <div class="cat-tabs">
      <button
        v-for="cat in categories" :key="cat"
        class="cat-tab"
        :class="{ active: activeCategory === cat }"
        @click="activeCategory = cat"
      >
        {{ cat === 'all' ? 'All Items' : cat.charAt(0).toUpperCase() + cat.slice(1) }}
      </button>
    </div>

    <!-- Layout -->
    <div class="dining-layout" :class="{ 'show-cart': cartOpen && cart.length }">
      <!-- Grid -->
      <div class="menu-grid">
        <div v-for="item in filteredItems" :key="item.id" class="menu-card card-gold">
          <!-- Food visual -->
          <div class="food-visual">
            <img :src="item.image" :alt="item.name" class="food-img" loading="lazy" />
            <div class="food-overlay" />
            <span v-if="item.tag" class="food-tag">{{ item.tag }}</span>
          </div>
          <!-- Body -->
          <div class="menu-body">
            <h3 class="item-name">{{ item.name }}</h3>
            <p class="item-desc">{{ item.desc }}</p>
            <div class="item-row">
              <span class="item-price gold-text">฿{{ item.price.toLocaleString() }}</span>
              <div v-if="getQty(item.id) > 0" class="qty-ctrl">
                <button class="qty-btn" @click="removeFromCart(item.id)">−</button>
                <span class="qty-num">{{ getQty(item.id) }}</span>
                <button class="qty-btn" @click="addToCart(item)">+</button>
              </div>
              <button v-else class="btn btn-gold btn-sm" @click="addToCart(item)">+ Add</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Cart Panel -->
      <div v-if="cartOpen && cart.length" class="cart-panel card">
        <div class="cart-hd">
          <h3 class="cart-title">Your Order</h3>
          <button class="close-btn" @click="cartOpen = false">✕</button>
        </div>
        <div class="gold-divider" />
        <div class="cart-items">
          <div v-for="item in cart" :key="item.id" class="cart-row">
            <div class="cart-info">
              <span class="cart-name">{{ item.name }}</span>
              <span class="cart-sub-price">฿{{ (item.price * item.qty).toLocaleString() }}</span>
            </div>
            <div class="qty-ctrl">
              <button class="qty-btn" @click="removeFromCart(item.id)">−</button>
              <span class="qty-num">{{ item.qty }}</span>
              <button class="qty-btn" @click="addToCart(item)">+</button>
            </div>
          </div>
        </div>
        <div class="gold-divider" />
        <div class="cart-summary">
          <div class="sum-row"><span>Subtotal</span><span>฿{{ cartTotal.toLocaleString() }}</span></div>
          <div class="sum-row"><span>Service (10%)</span><span>฿{{ Math.round(cartTotal * 0.1).toLocaleString() }}</span></div>
          <div class="sum-row sum-total">
            <span>Total</span>
            <span class="gold-text">฿{{ Math.round(cartTotal * 1.1).toLocaleString() }}</span>
          </div>
        </div>
        <button class="btn btn-gold btn-block" @click="placeOrder">Place Order</button>
        <p class="cart-note">Charged to your suite at checkout</p>
      </div>
    </div>

  </section>
</template>

<style scoped>
.dining-hd {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  margin-bottom: var(--sp-5);
  gap: var(--sp-4);
  flex-wrap: wrap;
}

.cart-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  background: var(--surface-3);
  border: 1px solid var(--border-gold);
  border-radius: var(--r-lg);
  font-size: 13px;
  font-weight: 600;
  color: var(--text-2);
  cursor: pointer;
  position: relative;
  transition: all 0.2s;
  letter-spacing: 0.04em;
}

.cart-btn.has-items {
  border-color: var(--gold);
  color: var(--gold-light);
  box-shadow: var(--sh-gold);
}

.cart-btn:hover {
  background: var(--surface-4);
  border-color: var(--gold);
  color: var(--gold-light);
}

.cart-badge {
  position: absolute;
  top: -6px; right: -6px;
  width: 18px; height: 18px;
  background: var(--gold);
  color: #0A0807;
  border-radius: 50%;
  font-size: 10px;
  font-weight: 800;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid var(--surface);
}

.cart-amount {
  background: rgba(201,168,76,0.15);
  border-radius: var(--r-full);
  padding: 2px 8px;
  font-size: 12px;
  color: var(--gold);
}

/* Toast */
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
  margin-bottom: var(--sp-4);
}

/* Category tabs */
.cat-tabs {
  display: flex;
  gap: var(--sp-2);
  margin-bottom: var(--sp-5);
  overflow-x: auto;
  padding-bottom: 4px;
  scrollbar-width: none;
}
.cat-tabs::-webkit-scrollbar { display: none; }

.cat-tab {
  padding: 8px 18px;
  border-radius: var(--r-full);
  background: var(--surface-2);
  border: 1px solid var(--border);
  font-family: var(--font-serif);
  font-size: 12px;
  font-weight: 600;
  color: var(--text-3);
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
  letter-spacing: 0.04em;
}

.cat-tab:hover { border-color: var(--border-gold); color: var(--gold-light); }
.cat-tab.active {
  background: var(--gold-gradient);
  background-size: 200% auto;
  border-color: transparent;
  color: #0A0807;
  font-weight: 700;
  animation: gold-shimmer 5s linear infinite;
}

@keyframes gold-shimmer {
  0%   { background-position: 0% center; }
  100% { background-position: 200% center; }
}

/* Dining layout */
.dining-layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-6);
}

.dining-layout.show-cart {
  grid-template-columns: 1fr 320px;
}

/* Menu grid */
.menu-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--sp-4);
  align-content: start;
}

.menu-card {
  transition: transform 0.2s, box-shadow 0.2s;
  background: var(--surface-2);
}

.menu-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--sh-card), var(--sh-gold);
}

.food-visual {
  height: 180px;
  position: relative;
  overflow: hidden;
}

.food-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
  transition: transform 0.4s ease;
}

.menu-card:hover .food-img {
  transform: scale(1.06);
}

/* Dark luxury overlay: bottom-to-top gradient for text legibility */
.food-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(0,0,0,0.08) 0%,
    rgba(0,0,0,0.45) 100%
  );
  pointer-events: none;
}

.food-tag {
  position: absolute;
  top: 10px; left: 10px;
  background: rgba(201,168,76,0.15);
  border: 1px solid var(--border-gold-bright);
  color: var(--gold-light);
  font-family: var(--font-serif);
  font-size: 10px;
  font-weight: 600;
  padding: 3px 10px;
  border-radius: var(--r-full);
  letter-spacing: 0.06em;
  z-index: 2;
}

.menu-body { padding: var(--sp-4); }

.item-name {
  font-family: var(--font-serif);
  font-size: 15px;
  font-weight: 700;
  color: var(--text);
  margin-bottom: 5px;
  line-height: 1.3;
}

.item-desc {
  font-size: 12px;
  color: var(--text-3);
  line-height: 1.5;
  margin-bottom: var(--sp-3);
}

.item-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--sp-2);
}

.item-price {
  font-family: var(--font-serif);
  font-size: 17px;
  font-weight: 700;
}

/* Qty control */
.qty-ctrl {
  display: flex;
  align-items: center;
  gap: 6px;
}

.qty-btn {
  width: 26px; height: 26px;
  border-radius: 50%;
  background: rgba(201,168,76,0.1);
  border: 1px solid var(--border-gold);
  color: var(--gold);
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.15s;
}

.qty-btn:hover {
  background: rgba(201,168,76,0.2);
  border-color: var(--gold);
}

.qty-num {
  font-size: 14px;
  font-weight: 700;
  color: var(--gold-light);
  min-width: 14px;
  text-align: center;
}

/* Cart panel */
.cart-panel {
  padding: var(--sp-5);
  align-self: start;
  position: sticky;
  top: calc(var(--navbar-h) + 16px);
  background: var(--surface-2);
}

.cart-hd {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--sp-3);
}

.cart-title {
  font-family: var(--font-serif);
  font-size: 16px;
  font-weight: 700;
  color: var(--gold-light);
}

.close-btn {
  background: none;
  border: none;
  color: var(--text-3);
  font-size: 14px;
  cursor: pointer;
  width: 26px; height: 26px;
  border-radius: var(--r-sm);
  display: flex; align-items: center; justify-content: center;
}

.close-btn:hover { background: var(--surface-3); color: var(--text-2); }

.cart-items {
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  max-height: 260px;
  overflow-y: auto;
}

.cart-row {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.cart-info {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: var(--sp-2);
}

.cart-name {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-2);
  line-height: 1.3;
}

.cart-sub-price {
  font-family: var(--font-serif);
  font-size: 13px;
  font-weight: 700;
  color: var(--gold);
  white-space: nowrap;
}

.cart-summary {
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
  margin-bottom: var(--sp-4);
}

.sum-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--text-3);
}

.sum-row span:last-child { color: var(--text-2); font-weight: 600; }

.sum-total {
  font-size: 15px !important;
  font-family: var(--font-serif);
  padding-top: var(--sp-2);
  border-top: 1px solid var(--border-gold);
  margin-top: var(--sp-2);
}

.sum-total span:first-child { color: var(--text) !important; font-weight: 700; }

.cart-note {
  font-size: 11px;
  color: var(--text-3);
  text-align: center;
  margin-top: var(--sp-2);
  letter-spacing: 0.04em;
}

/* Responsive */
@media (max-width: 1024px) {
  .menu-grid { grid-template-columns: repeat(2, 1fr); }
  .dining-layout.show-cart { grid-template-columns: 1fr; }
  .cart-panel { position: static; }
}

@media (max-width: 640px) {
  .menu-grid { grid-template-columns: 1fr; }
}
</style>
