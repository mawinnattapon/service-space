<script setup lang="ts">
interface Ticket {
  id: string; category: string; description: string
  status: 'Open' | 'In-Progress' | 'Resolved'; time: string
}

const categories = [
  { value: '',          label: 'Select category…' },
  { value: 'ac',        label: 'Air Conditioning' },
  { value: 'plumbing',  label: 'Plumbing' },
  { value: 'electrical',label: 'Electrical' },
  { value: 'wifi',      label: 'WiFi / Internet' },
  { value: 'tv',        label: 'TV / Entertainment' },
  { value: 'cleaning',  label: 'Housekeeping' },
  { value: 'other',     label: 'Other' },
]

const form = reactive({ category: '', description: '', imageName: '' })
const submitting = ref(false)
const submitted  = ref(false)

const tickets = ref<Ticket[]>([
  { id:'TK-001', category:'Air Conditioning', description:'AC not cooling bedroom area properly', status:'In-Progress', time:'10:15 AM' },
  { id:'TK-002', category:'WiFi / Internet',  description:'Intermittent connection on personal laptop', status:'Open', time:'08:30 AM' },
  { id:'TK-003', category:'Plumbing',         description:'Low water pressure in bathroom shower', status:'Resolved', time:'Yesterday' },
])

function handleFile(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0]
  if (file) form.imageName = file.name
}

async function submitTicket() {
  if (!form.category || !form.description.trim()) return
  submitting.value = true
  await new Promise(r => setTimeout(r, 900))
  tickets.value.unshift({
    id: `TK-00${tickets.value.length + 1}`,
    category: categories.find(c => c.value === form.category)?.label ?? form.category,
    description: form.description,
    status: 'Open',
    time: 'Just now',
  })
  Object.assign(form, { category: '', description: '', imageName: '' })
  submitting.value = false
  submitted.value = true
  setTimeout(() => { submitted.value = false }, 4500)
}

const statusClass: Record<string, string> = {
  'Open':        'badge-danger',
  'In-Progress': 'badge-warning',
  'Resolved':    'badge-success',
}
</script>

<template>
  <section class="module-section">
    <div class="section-header">
      <h2 class="section-title gold-text">Report Issue</h2>
      <p class="section-subtitle">Submit a maintenance request — we respond within 30 minutes</p>
    </div>

    <!-- Success toast -->
    <div v-if="submitted" class="toast">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12"/>
      </svg>
      Ticket submitted. Our team will attend to your request shortly.
    </div>

    <div class="report-layout">
      <!-- ── Form ── -->
      <div class="form-card card-gold">
        <div class="form-card-hd">
          <span class="hd-icon">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
              <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
            </svg>
          </span>
          <span class="hd-title">New Maintenance Request</span>
        </div>
        <div class="form-body">
          <div class="form-group">
            <label class="form-label">Issue Category</label>
            <select v-model="form.category" class="form-select">
              <option v-for="c in categories" :key="c.value" :value="c.value">{{ c.label }}</option>
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">Description</label>
            <textarea
              v-model="form.description"
              class="form-textarea"
              placeholder="Please describe the issue in detail…"
              rows="4"
            />
          </div>
          <div class="form-group">
            <label class="form-label">Attach Evidence (optional)</label>
            <label class="upload-zone" :class="{ filled: !!form.imageName }">
              <input type="file" accept="image/*" class="upload-input" @change="handleFile" />
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                <rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/>
                <polyline points="21 15 16 10 5 21"/>
              </svg>
              <span>{{ form.imageName || 'Upload Image' }}</span>
            </label>
          </div>
          <button
            class="btn btn-gold btn-block"
            :disabled="!form.category || !form.description.trim() || submitting"
            style="font-size:12px; letter-spacing:0.14em;"
            @click="submitTicket"
          >
            <span v-if="submitting" class="spinner" />
            <svg v-else width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
              <line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/>
            </svg>
            {{ submitting ? 'Submitting…' : 'SUBMIT TICKET' }}
          </button>
        </div>
      </div>

      <!-- ── Ticket Tracker ── -->
      <div class="tickets-col">
        <div class="tickets-hd">
          <h3 class="tickets-title gold-text">My Tickets</h3>
          <span class="badge badge-gold">{{ tickets.length }}</span>
        </div>

        <!-- Desktop table -->
        <div class="ticket-table card">
          <table>
            <thead>
              <tr>
                <th>ID</th><th>Category</th><th>Description</th><th>Status</th><th>Time</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="t in tickets" :key="t.id">
                <td class="col-id">{{ t.id }}</td>
                <td>{{ t.category }}</td>
                <td class="col-desc">{{ t.description }}</td>
                <td><span class="badge" :class="statusClass[t.status]">{{ t.status }}</span></td>
                <td class="col-time">{{ t.time }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Mobile cards -->
        <div class="mobile-tickets">
          <div v-for="t in tickets" :key="t.id" class="m-ticket card">
            <div class="mt-row">
              <code class="col-id">{{ t.id }}</code>
              <span class="badge" :class="statusClass[t.status]">{{ t.status }}</span>
            </div>
            <p class="mt-cat">{{ t.category }}</p>
            <p class="mt-desc">{{ t.description }}</p>
            <span class="col-time" style="display:block;margin-top:4px;">{{ t.time }}</span>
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

.report-layout {
  display: grid;
  grid-template-columns: 360px 1fr;
  gap: var(--sp-6);
  align-items: start;
}

/* Form card */
.form-card {
  background: var(--surface-2);
  overflow: visible;
}

.form-card-hd {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  padding: var(--sp-4) var(--sp-5);
  border-bottom: 1px solid var(--border-gold);
}

.hd-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px; height: 28px;
  background: rgba(201,168,76,0.1);
  border: 1px solid var(--border-gold);
  border-radius: var(--r-sm);
  color: var(--gold);
}

.hd-title {
  font-family: var(--font-serif);
  font-size: 14px;
  font-weight: 600;
  color: var(--text-2);
  letter-spacing: 0.02em;
}

.form-body {
  padding: var(--sp-5);
  display: flex;
  flex-direction: column;
  gap: var(--sp-4);
}

/* Upload */
.upload-zone {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: var(--sp-2);
  padding: var(--sp-5);
  border: 1px dashed rgba(201,168,76,0.3);
  border-radius: var(--r-md);
  cursor: pointer;
  transition: all 0.2s;
  color: var(--text-3);
  font-size: 13px;
  font-weight: 500;
  background: var(--surface-3);
}

.upload-zone:hover, .upload-zone.filled {
  border-color: var(--gold);
  background: rgba(201,168,76,0.05);
  color: var(--gold-light);
}

.upload-input { display: none; }

.spinner {
  width: 13px; height: 13px;
  border: 2px solid rgba(10,8,7,0.3);
  border-top-color: #0A0807;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

@keyframes spin { to { transform: rotate(360deg); } }

/* Tickets panel */
.tickets-hd {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  margin-bottom: var(--sp-4);
}

.tickets-title {
  font-family: var(--font-serif);
  font-size: 18px;
  font-weight: 700;
}

/* Table */
.ticket-table { overflow-x: auto; background: var(--surface-2); }

.ticket-table table {
  width: 100%;
  border-collapse: collapse;
}

.ticket-table th {
  padding: var(--sp-3) var(--sp-4);
  text-align: left;
  font-size: 9px;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--gold-deep);
  background: rgba(201,168,76,0.05);
  border-bottom: 1px solid var(--border-gold);
}

.ticket-table td {
  padding: var(--sp-3) var(--sp-4);
  font-size: 13px;
  color: var(--text-2);
  border-bottom: 1px solid var(--border);
  vertical-align: middle;
}

.ticket-table tr:last-child td { border-bottom: none; }
.ticket-table tr:hover td { background: rgba(201,168,76,0.03); }

.col-id {
  font-family: monospace;
  font-size: 12px !important;
  color: var(--gold) !important;
  font-weight: 700 !important;
  letter-spacing: 0.04em;
}

.col-desc {
  max-width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.col-time {
  color: var(--text-3) !important;
  font-size: 11px !important;
  white-space: nowrap;
  letter-spacing: 0.02em;
}

/* Mobile */
.mobile-tickets { display: none; }

.m-ticket {
  padding: var(--sp-4);
  margin-bottom: var(--sp-3);
  background: var(--surface-2);
}

.mt-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}

.mt-cat {
  font-family: var(--font-serif);
  font-size: 14px;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 4px;
}

.mt-desc {
  font-size: 12px;
  color: var(--text-3);
  line-height: 1.4;
}

/* Responsive */
@media (max-width: 1024px) {
  .report-layout { grid-template-columns: 1fr; }
}

@media (max-width: 640px) {
  .ticket-table { display: none; }
  .mobile-tickets { display: block; }
}
</style>
