<script setup lang="ts">
interface Ticket {
  id: string
  category: string
  description: string
  status: 'Open' | 'In-Progress' | 'Resolved'
  time: string
}

const categories = [
  { value: '', label: 'Select category...' },
  { value: 'ac', label: 'Air Conditioning' },
  { value: 'plumbing', label: 'Plumbing' },
  { value: 'electrical', label: 'Electrical' },
  { value: 'wifi', label: 'WiFi / Internet' },
  { value: 'tv', label: 'TV / Remote' },
  { value: 'cleaning', label: 'Housekeeping' },
  { value: 'other', label: 'Other' },
]

const form = reactive({
  category: '',
  description: '',
  image: null as File | null,
  imageName: '',
})

const submitted = ref(false)
const submitting = ref(false)

const tickets = ref<Ticket[]>([
  { id: 'TK-001', category: 'Air Conditioning', description: 'AC not cooling properly in bedroom area', status: 'In-Progress', time: '10:15 AM' },
  { id: 'TK-002', category: 'WiFi / Internet', description: 'Slow internet connection on laptop', status: 'Open', time: '08:30 AM' },
  { id: 'TK-003', category: 'Plumbing', description: 'Water pressure low in bathroom shower', status: 'Resolved', time: 'Yesterday' },
])

function handleImageUpload(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0]
  if (file) {
    form.image = file
    form.imageName = file.name
  }
}

async function submitTicket() {
  if (!form.category || !form.description.trim()) return
  submitting.value = true
  await new Promise(r => setTimeout(r, 800))

  const newTicket: Ticket = {
    id: `TK-00${tickets.value.length + 1}`,
    category: categories.find(c => c.value === form.category)?.label ?? form.category,
    description: form.description,
    status: 'Open',
    time: 'Just now',
  }
  tickets.value.unshift(newTicket)
  form.category = ''
  form.description = ''
  form.image = null
  form.imageName = ''
  submitting.value = false
  submitted.value = true
  setTimeout(() => { submitted.value = false }, 4000)
}

const statusClass: Record<string, string> = {
  'Open': 'badge-danger',
  'In-Progress': 'badge-warning',
  'Resolved': 'badge-success',
}
</script>

<template>
  <section class="module-section">
    <div class="section-header">
      <h2 class="section-title">Report Issue</h2>
      <p class="section-subtitle">Submit a maintenance request and we'll respond promptly</p>
    </div>

    <!-- Success toast -->
    <div v-if="submitted" class="toast-success">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12" />
      </svg>
      Ticket submitted! Our team will respond within 30 minutes.
    </div>

    <div class="report-layout">
      <!-- Form -->
      <div class="form-card card">
        <div class="form-card-header">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--c-primary)" stroke-width="2" stroke-linecap="round">
            <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z" />
          </svg>
          <span>New Maintenance Request</span>
        </div>
        <div class="form-body">
          <div class="form-group">
            <label class="form-label">Category *</label>
            <select v-model="form.category" class="form-select">
              <option v-for="cat in categories" :key="cat.value" :value="cat.value">{{ cat.label }}</option>
            </select>
          </div>

          <div class="form-group">
            <label class="form-label">Description *</label>
            <textarea
              v-model="form.description"
              class="form-textarea"
              placeholder="Please describe the issue in detail..."
              rows="4"
            />
          </div>

          <div class="form-group">
            <label class="form-label">Attach Photo (optional)</label>
            <label class="upload-zone" :class="{ 'has-file': !!form.imageName }">
              <input type="file" accept="image/*" class="upload-input" @change="handleImageUpload" />
              <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="3" width="18" height="18" rx="2" ry="2" />
                <circle cx="8.5" cy="8.5" r="1.5" />
                <polyline points="21 15 16 10 5 21" />
              </svg>
              <span v-if="form.imageName" class="upload-filename">{{ form.imageName }}</span>
              <span v-else>Click to upload image</span>
            </label>
          </div>

          <button
            class="btn btn-primary btn-block"
            :disabled="!form.category || !form.description.trim() || submitting"
            @click="submitTicket"
          >
            <svg v-if="!submitting" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
              <line x1="22" y1="2" x2="11" y2="13" /><polygon points="22 2 15 22 11 13 2 9 22 2" />
            </svg>
            <span v-if="submitting" class="spinner" />
            {{ submitting ? 'Submitting...' : 'SUBMIT TICKET' }}
          </button>
        </div>
      </div>

      <!-- Ticket Tracker -->
      <div class="tickets-panel">
        <div class="tickets-header">
          <h3 class="tickets-title">My Tickets</h3>
          <span class="badge badge-primary">{{ tickets.length }}</span>
        </div>

        <!-- Desktop table -->
        <div class="ticket-table card">
          <table>
            <thead>
              <tr>
                <th>ID</th>
                <th>Category</th>
                <th>Description</th>
                <th>Status</th>
                <th>Time</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="ticket in tickets" :key="ticket.id">
                <td class="ticket-id">{{ ticket.id }}</td>
                <td>{{ ticket.category }}</td>
                <td class="ticket-desc">{{ ticket.description }}</td>
                <td><span class="badge" :class="statusClass[ticket.status]">{{ ticket.status }}</span></td>
                <td class="ticket-time">{{ ticket.time }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Mobile cards -->
        <div class="ticket-cards">
          <div v-for="ticket in tickets" :key="ticket.id" class="ticket-card card">
            <div class="tc-row">
              <span class="ticket-id">{{ ticket.id }}</span>
              <span class="badge" :class="statusClass[ticket.status]">{{ ticket.status }}</span>
            </div>
            <p class="tc-category">{{ ticket.category }}</p>
            <p class="tc-desc">{{ ticket.description }}</p>
            <span class="ticket-time">{{ ticket.time }}</span>
          </div>
        </div>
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

.report-layout {
  display: grid;
  grid-template-columns: 360px 1fr;
  gap: var(--sp-6);
  align-items: start;
}

/* Form card */
.form-card {
  overflow: visible;
}

.form-card-header {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  padding: var(--sp-4) var(--sp-5);
  border-bottom: 1px solid var(--c-border);
  font-size: 14px;
  font-weight: 700;
  color: var(--c-text);
}

.form-body {
  padding: var(--sp-5);
  display: flex;
  flex-direction: column;
  gap: var(--sp-4);
}

/* Upload zone */
.upload-zone {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: var(--sp-2);
  padding: var(--sp-5);
  border: 2px dashed var(--c-border);
  border-radius: var(--r-md);
  cursor: pointer;
  transition: all 0.15s;
  color: var(--c-text-3);
  font-size: 13px;
  font-weight: 500;
}

.upload-zone:hover, .upload-zone.has-file {
  border-color: var(--c-primary);
  background: var(--c-primary-light);
  color: var(--c-primary-text);
}

.upload-input {
  display: none;
}

.upload-filename {
  font-weight: 600;
  color: var(--c-primary-text);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.spinner {
  width: 14px;
  height: 14px;
  border: 2px solid rgba(255,255,255,0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

@keyframes spin { to { transform: rotate(360deg); } }

/* Tickets panel */
.tickets-header {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  margin-bottom: var(--sp-4);
}

.tickets-title {
  font-size: 18px;
  font-weight: 700;
}

/* Table */
.ticket-table {
  overflow-x: auto;
}

.ticket-table table {
  width: 100%;
  border-collapse: collapse;
}

.ticket-table th {
  padding: var(--sp-3) var(--sp-4);
  text-align: left;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--c-text-3);
  background: var(--c-surface-2);
  border-bottom: 1px solid var(--c-border);
}

.ticket-table td {
  padding: var(--sp-3) var(--sp-4);
  font-size: 13px;
  color: var(--c-text-2);
  border-bottom: 1px solid var(--c-border-light);
  vertical-align: middle;
}

.ticket-table tr:last-child td { border-bottom: none; }
.ticket-table tr:hover td { background: var(--c-surface-2); }

.ticket-id {
  font-weight: 700;
  color: var(--c-primary-text) !important;
  font-family: monospace;
  font-size: 12px !important;
}

.ticket-desc {
  max-width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.ticket-time {
  color: var(--c-text-3) !important;
  font-size: 12px !important;
  white-space: nowrap;
}

/* Mobile ticket cards */
.ticket-cards { display: none; }

.ticket-card {
  padding: var(--sp-4);
  margin-bottom: var(--sp-3);
}

.tc-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}

.tc-category {
  font-size: 14px;
  font-weight: 600;
  color: var(--c-text);
  margin-bottom: 4px;
}

.tc-desc {
  font-size: 13px;
  color: var(--c-text-2);
  margin-bottom: 6px;
}

/* Responsive */
@media (max-width: 1024px) {
  .report-layout {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .ticket-table { display: none; }
  .ticket-cards { display: block; }
}
</style>
