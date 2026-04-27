<script setup lang="ts">
interface MenuItem {
  id: number
  name: string
  desc: string
  price: number
  category: string
  gradient: string
  tag?: string
}

const activeCategory = ref('all')

const categories = ['all', 'main', 'pasta', 'salad', 'dessert', 'drinks']

const menuItems: MenuItem[] = [
  { id: 1, name: 'Gourmet Burger', desc: 'Wagyu beef, caramelized onion, truffle aioli', price: 520, category: 'main', gradient: 'linear-gradient(135deg,#f97316,#ea580c)', tag: 'Popular' },
  { id: 2, name: 'Pasta Carbonara', desc: 'Guanciale, egg yolk, Pecorino Romano', price: 390, category: 'pasta', gradient: 'linear-gradient(135deg,#fbbf24,#f59e0b)' },
  { id: 3, name: 'Grilled Salmon', desc: 'Atlantic salmon, lemon butter, seasonal veg', price: 680, category: 'main', gradient: 'linear-gradient(135deg,#fb923c,#f97316)', tag: 'Chef Special' },
  { id: 4, name: 'Caesar Salad', desc: 'Romaine, croutons, parmesan, house dressing', price: 280, category: 'salad', gradient: 'linear-gradient(135deg,#4ade80,#22c55e)' },
  { id: 5, name: 'Tiramisu', desc: 'Classic Italian, espresso soaked ladyfingers', price: 220, category: 'dessert', gradient: 'linear-gradient(135deg,#a78bfa,#8b5cf6)' },
  { id: 6, name: 'Mango Smoothie', desc: 'Fresh mango, coconut milk, honey', price: 180, category: 'drinks', gradient: 'linear-gradient(135deg,#fde68a,#fbbf24)' },
]

const filteredItems = computed(() =>
  activeCategory.value === 'all' ? menuItems : menuItems.filter(i => i.category === activeCategory.value)
)

interface CartItem extends MenuItem { qty: number }
const cart = ref<CartItem[]>([])
const cartOpen = ref(false)

const cartCount = computed(() => cart.value.reduce((s, i) => s + i.qty, 0))
const cartTotal = computed(() => cart.value.reduce((s, i) => s + i.price * i.qty, 0))

function addToCart(item: MenuItem) {
  const existing = cart.value.find(c => c.id === item.id)
  if (existing) {
    existing.qty++
  } else {
    cart.value.push({ ...item, qty: 1 })
  }
}

function removeFromCart(id: number) {
  const idx = cart.value.findIndex(c => c.id === id)
  if (idx !== -1) {
    if (cart.value[idx].qty > 1) cart.value[idx].qty--
    else cart.value.splice(idx, 1)
  }
}

function getQty(id: number) {
  return cart.value.find(c => c.id === id)?.qty ?? 0
}

const orderPlaced = ref(false)

function placeOrder() {
  if (cart.value.length === 0) return
  orderPlaced.value = true
  cart.value = []
  cartOpen.value = false
  setTimeout(() => { orderPlaced.value = false }, 4000)
}
</script>

<template>
  <section class="module-section">
    <!-- Header -->
    <div class="dining-header">
      <div class="section-header">
        <h2 class="section-title">Order Dining</h2>
        <p class="section-subtitle">Fresh meals delivered to your room</p>
      </div>
      <button class="cart-fab" @click="cartOpen = !cartOpen">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="9" cy="21" r="1" /><circle cx="20" cy="21" r="1" />
          <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6" />
        </svg>
        <span v-if="cartCount > 0" class="cart-count">{{ cartCount }}</span>
        <span>My Cart</span>
        <span v-if="cartTotal > 0" class="cart-total-badge">฿{{ cartTotal.toLocaleString() }}</span>
      </button>
    </div>

    <!-- Success Toast -->
    <div v-if="orderPlaced" class="toast-success">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12" />
      </svg>
      Order placed! Estimated delivery: 25–35 minutes
    </div>

    <!-- Category Tabs -->
    <div class="category-tabs">
      <button
        v-for="cat in categories"
        :key="cat"
        class="cat-tab"
        :class="{ active: activeCategory === cat }"
        @click="activeCategory = cat"
      >
        {{ cat === 'all' ? 'All Items' : cat.charAt(0).toUpperCase() + cat.slice(1) }}
      </button>
    </div>

    <!-- Menu Grid + Cart Panel -->
    <div class="dining-layout" :class="{ 'cart-visible': cartOpen && cart.length > 0 }">
      <!-- Menu Grid -->
      <div class="menu-grid">
        <div v-for="item in filteredItems" :key="item.id" class="menu-card card">
          <!-- Food Image -->
          <div class="food-img" :style="{ background: item.gradient }">
            <span v-if="item.tag" class="food-tag">{{ item.tag }}</span>
            <div class="food-icon">🍽</div>
          </div>
          <!-- Info -->
          <div class="menu-card-body">
            <h3 class="item-name">{{ item.name }}</h3>
            <p class="item-desc">{{ item.desc }}</p>
            <div class="item-footer">
              <span class="item-price">฿{{ item.price }}</span>
              <div class="qty-ctrl" v-if="getQty(item.id) > 0">
                <button class="qty-btn" @click="removeFromCart(item.id)">−</button>
                <span class="qty-num">{{ getQty(item.id) }}</span>
                <button class="qty-btn" @click="addToCart(item)">+</button>
              </div>
              <button v-else class="btn btn-primary btn-sm" @click="addToCart(item)">
                + Add
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Cart Panel -->
      <div v-if="cartOpen && cart.length > 0" class="cart-panel card">
        <div class="cart-header">
          <h3 class="cart-title">My Order</h3>
          <button class="cart-close" @click="cartOpen = false">✕</button>
        </div>
        <div class="cart-items">
          <div v-for="item in cart" :key="item.id" class="cart-row">
            <div class="cart-item-info">
              <span class="cart-item-name">{{ item.name }}</span>
              <span class="cart-item-price">฿{{ (item.price * item.qty).toLocaleString() }}</span>
            </div>
            <div class="qty-ctrl">
              <button class="qty-btn" @click="removeFromCart(item.id)">−</button>
              <span class="qty-num">{{ item.qty }}</span>
              <button class="qty-btn" @click="addToCart(item)">+</button>
            </div>
          </div>
        </div>
        <div class="divider" />
        <div class="cart-summary">
          <div class="cart-sum-row">
            <span>Subtotal</span>
            <span>฿{{ cartTotal.toLocaleString() }}</span>
          </div>
          <div class="cart-sum-row">
            <span>Service Charge (10%)</span>
            <span>฿{{ Math.round(cartTotal * 0.1).toLocaleString() }}</span>
          </div>
          <div class="cart-sum-row total">
            <span>Total</span>
            <span>฿{{ Math.round(cartTotal * 1.1).toLocaleString() }}</span>
          </div>
        </div>
        <button class="btn btn-primary btn-block" @click="placeOrder">
          Place Order
        </button>
        <p class="cart-note">Charged to your room upon checkout</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.dining-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: var(--sp-5);
  gap: var(--sp-4);
  flex-wrap: wrap;
}

.cart-fab {
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 10px 18px;
  background: var(--c-primary);
  color: white;
  border: none;
  border-radius: var(--r-lg);
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  position: relative;
  transition: background 0.15s, box-shadow 0.15s;
  white-space: nowrap;
}

.cart-fab:hover {
  background: var(--c-primary-hover);
  box-shadow: var(--sh-primary);
}

.cart-count {
  position: absolute;
  top: -6px;
  right: -6px;
  width: 18px;
  height: 18px;
  background: var(--c-danger);
  color: white;
  border-radius: 50%;
  font-size: 10px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid white;
}

.cart-total-badge {
  background: rgba(255, 255, 255, 0.2);
  border-radius: var(--r-full);
  padding: 2px 8px;
  font-size: 12px;
}

/* Toast */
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
  margin-bottom: var(--sp-4);
}

/* Category tabs */
.category-tabs {
  display: flex;
  gap: var(--sp-2);
  margin-bottom: var(--sp-5);
  overflow-x: auto;
  padding-bottom: 4px;
  scrollbar-width: none;
}

.category-tabs::-webkit-scrollbar { display: none; }

.cat-tab {
  padding: 8px 18px;
  border-radius: var(--r-full);
  background: var(--c-surface);
  border: 1.5px solid var(--c-border);
  font-size: 13px;
  font-weight: 600;
  color: var(--c-text-2);
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.15s;
}

.cat-tab:hover {
  border-color: var(--c-primary);
  color: var(--c-primary-text);
}

.cat-tab.active {
  background: var(--c-primary);
  border-color: var(--c-primary);
  color: white;
}

/* Layout */
.dining-layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--sp-6);
}

.dining-layout.cart-visible {
  grid-template-columns: 1fr 320px;
}

/* Menu grid */
.menu-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--sp-4);
  align-content: start;
}

/* Menu card */
.menu-card {
  transition: transform 0.15s, box-shadow 0.15s;
}

.menu-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--sh-md);
}

.food-img {
  height: 150px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.food-icon {
  font-size: 48px;
  filter: drop-shadow(0 4px 8px rgba(0,0,0,0.15));
}

.food-tag {
  position: absolute;
  top: 10px;
  left: 10px;
  background: white;
  color: var(--c-text);
  font-size: 11px;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: var(--r-full);
  box-shadow: var(--sh-sm);
}

.menu-card-body {
  padding: var(--sp-4);
}

.item-name {
  font-size: 15px;
  font-weight: 700;
  color: var(--c-text);
  margin-bottom: 4px;
}

.item-desc {
  font-size: 12px;
  color: var(--c-text-3);
  line-height: 1.5;
  margin-bottom: var(--sp-3);
}

.item-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--sp-2);
}

.item-price {
  font-size: 16px;
  font-weight: 800;
  color: var(--c-primary);
}

/* Qty control */
.qty-ctrl {
  display: flex;
  align-items: center;
  gap: 6px;
}

.qty-btn {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: var(--c-primary-light);
  color: var(--c-primary-text);
  border: none;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s;
}

.qty-btn:hover {
  background: var(--c-primary);
  color: white;
}

.qty-num {
  font-size: 14px;
  font-weight: 700;
  color: var(--c-text);
  min-width: 16px;
  text-align: center;
}

/* Cart panel */
.cart-panel {
  padding: var(--sp-5);
  align-self: start;
  position: sticky;
  top: calc(var(--navbar-h) + 16px);
}

.cart-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--sp-4);
}

.cart-title {
  font-size: 16px;
  font-weight: 700;
}

.cart-close {
  background: none;
  border: none;
  color: var(--c-text-3);
  font-size: 16px;
  cursor: pointer;
  width: 28px;
  height: 28px;
  border-radius: var(--r-sm);
}

.cart-close:hover { background: var(--c-surface-2); }

.cart-items {
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  max-height: 280px;
  overflow-y: auto;
}

.cart-row {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.cart-item-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.cart-item-name {
  font-size: 13px;
  font-weight: 600;
  color: var(--c-text);
}

.cart-item-price {
  font-size: 13px;
  font-weight: 700;
  color: var(--c-primary);
}

.cart-summary {
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
  margin-bottom: var(--sp-4);
}

.cart-sum-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--c-text-2);
}

.cart-sum-row.total {
  font-size: 15px;
  font-weight: 700;
  color: var(--c-text);
  padding-top: var(--sp-2);
  border-top: 1.5px solid var(--c-border);
  margin-top: var(--sp-2);
}

.cart-note {
  font-size: 11px;
  color: var(--c-text-3);
  text-align: center;
  margin-top: var(--sp-2);
}

/* Responsive */
@media (max-width: 1024px) {
  .menu-grid { grid-template-columns: repeat(2, 1fr); }
  .dining-layout.cart-visible { grid-template-columns: 1fr; }
  .cart-panel { position: static; }
}

@media (max-width: 640px) {
  .menu-grid { grid-template-columns: 1fr; }
}
</style>
