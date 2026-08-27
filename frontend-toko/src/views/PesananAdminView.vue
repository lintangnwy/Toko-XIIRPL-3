<script setup>
import { ref, onMounted, computed } from 'vue'
import AdminLayout from '../components/AdminLayout.vue'
import api from '../utils/api.js'

const pesanans   = ref([])
const pelanggans = ref([])
const produks    = ref([])
const loading    = ref(true)
const saving     = ref(false)
const loadingDetail = ref(false)
const search     = ref('')

const showForm   = ref(false)
const isEdit     = ref(false)
const showDetail = ref(false)
const detail     = ref(null)

const form = ref({
  id_pesanan: null,
  id_pelanggan: '',
  tanggal: '',
  items: [{ id_produk: '', jumlah: 1 }],
})

// ── computed ──
const filtered = computed(() => {
  const q = search.value.trim().toLowerCase()
  return q
    ? pesanans.value.filter(p => p.pelanggan?.nama_pelanggan?.toLowerCase().includes(q))
    : pesanans.value
})

const formTotal = computed(() =>
  form.value.items.reduce((s, item) => {
    const p = produks.value.find(x => x.id === Number(item.id_produk))
    return s + (p ? p.harga_barang * item.jumlah : 0)
  }, 0)
)

// ── helpers ──
const today   = () => new Date().toISOString().split('T')[0]
const rupiah  = (n) => 'Rp\u00a0' + Number(n || 0).toLocaleString('id-ID')
const fmtDate = (d) => d ? new Date(d).toLocaleDateString('id-ID', { day:'2-digit', month:'short', year:'numeric' }) : '-'
const total   = (list) => (list || []).reduce((s, p) => s + p.harga_barang * p.pivot.jumlah, 0)

// ── fetch ──
async function loadPesanan() {
  loading.value = true
  try { pesanans.value = (await api.get('/pesanan')).data.data }
  catch (e) { console.error(e) }
  finally { loading.value = false }
}
async function loadSupport() {
  const [rp, rk] = await Promise.all([api.get('/pelanggan'), api.get('/produk')])
  pelanggans.value = rp.data.data
  produks.value    = rk.data.data
}
onMounted(() => { loadPesanan(); loadSupport() })

// ── form ──
function addItem()   { form.value.items.push({ id_produk: '', jumlah: 1 }) }
function rmItem(i)   { if (form.value.items.length > 1) form.value.items.splice(i, 1) }

function openAdd() {
  isEdit.value = false
  form.value = {
    id_pesanan: null,
    id_pelanggan: pelanggans.value[0]?.id_pelanggan || '',
    tanggal: today(),
    items: [{ id_produk: produks.value[0]?.id || '', jumlah: 1 }],
  }
  showForm.value = true
}

function openEdit(pesanan) {
  isEdit.value = true
  form.value = {
    id_pesanan:   pesanan.id_pesanan,
    id_pelanggan: pesanan.id_pelanggan,
    tanggal:      pesanan.tanggal,
    items:        pesanan.produk.map(p => ({ id_produk: p.id, jumlah: p.pivot.jumlah })),
  }
  showForm.value = true
}

async function openDetail(pesanan) {
  showDetail.value = true
  detail.value     = null
  loadingDetail.value = true
  try { detail.value = (await api.get(`/pesanan/${pesanan.id_pesanan}`)).data.data }
  catch { alert('Gagal memuat detail') }
  finally { loadingDetail.value = false }
}

async function save() {
  if (form.value.items.some(i => !i.id_produk || i.jumlah < 1)) {
    alert('Lengkapi semua item.'); return
  }
  saving.value = true
  try {
    const payload = { id_pelanggan: form.value.id_pelanggan, tanggal: form.value.tanggal, items: form.value.items }
    if (isEdit.value) await api.put(`/pesanan/${form.value.id_pesanan}`, payload)
    else              await api.post('/pesanan', payload)
    showForm.value = false
    loadPesanan()
  } catch (e) {
    alert(e.response?.data?.message || 'Gagal menyimpan')
  } finally {
    saving.value = false
  }
}

async function remove(id) {
  if (!confirm('Hapus pesanan ini?')) return
  try { await api.delete(`/pesanan/${id}`); loadPesanan() }
  catch (e) { alert(e.response?.data?.message || 'Gagal menghapus') }
}
</script>

<template>
  <AdminLayout>
    <div class="fade-in">

      <!-- Header -->
      <div class="page-head">
        <div>
          <h2 class="page-title">Pesanan</h2>
          <p class="page-desc">{{ pesanans.length }} transaksi tercatat</p>
        </div>
        <button v-if="!showForm" @click="openAdd" class="btn btn-primary">Tambah Pesanan</button>
      </div>

      <!-- Form -->
      <transition name="drop">
        <div v-if="showForm" class="card form-card">
          <div class="card-head">
            <span class="card-label">{{ isEdit ? 'Edit Pesanan' : 'Pesanan Baru' }}</span>
            <button class="icon-btn" @click="showForm = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
            </button>
          </div>

          <form @submit.prevent="save" class="card-body">
            <div class="grid grid-cols-2">
              <div class="form-group">
                <label class="form-label">Pelanggan</label>
                <select v-model="form.id_pelanggan" class="form-control" required>
                  <option value="" disabled>Pilih pelanggan…</option>
                  <option v-for="p in pelanggans" :key="p.id_pelanggan" :value="p.id_pelanggan">
                    {{ p.nama_pelanggan }}
                  </option>
                </select>
              </div>
              <div class="form-group">
                <label class="form-label">Tanggal</label>
                <input type="date" v-model="form.tanggal" class="form-control" required>
              </div>
            </div>

            <!-- Items -->
            <div class="items-box">
              <div class="items-top">
                <span class="items-label">Item Produk</span>
                <button type="button" @click="addItem" class="add-btn">+ Tambah baris</button>
              </div>

              <div class="items-body">
                <div v-for="(item, idx) in form.items" :key="idx" class="item-row">
                  <span class="item-num">{{ idx + 1 }}</span>
                  <select v-model="item.id_produk" class="form-control" required>
                    <option value="" disabled>Pilih produk…</option>
                    <option v-for="prod in produks" :key="prod.id" :value="prod.id">
                      {{ prod.nama_barang }} — {{ rupiah(prod.harga_barang) }}
                    </option>
                  </select>
                  <div class="qty-group">
                    <label class="form-label" style="margin:0 0 .2rem">Qty</label>
                    <input type="number" v-model.number="item.jumlah" class="form-control qty-inp" min="1" required>
                  </div>
                  <button type="button" @click="rmItem(idx)" class="rm-btn" :disabled="form.items.length === 1">
                    <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
                  </button>
                </div>
              </div>

              <div class="items-total">
                <span class="items-total-label">Total</span>
                <span class="items-total-val">{{ rupiah(formTotal) }}</span>
              </div>
            </div>

            <div class="form-foot">
              <button type="button" @click="showForm = false" class="btn btn-secondary">Batal</button>
              <button type="submit" class="btn btn-primary" :disabled="saving">
                {{ saving ? 'Menyimpan...' : (isEdit ? 'Simpan' : 'Buat Pesanan') }}
              </button>
            </div>
          </form>
        </div>
      </transition>

      <!-- Table -->
      <div class="card">
        <div class="card-toolbar">
          <div class="search-wrap">
            <svg class="search-ic" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input v-model="search" class="search-inp" placeholder="Cari nama pelanggan…">
          </div>
          <span class="tbl-count">{{ filtered.length }} data</span>
        </div>

        <div v-if="loading" class="empty">
          <div class="spinner"></div>
          <span>Memuat data…</span>
        </div>

        <div v-else class="table-responsive">
          <table>
            <thead>
              <tr>
                <th style="width:48px">No</th>
                <th>Pelanggan</th>
                <th>Tanggal</th>
                <th>Item</th>
                <th>Total</th>
                <th style="width:180px; text-align:right">Aksi</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(ps, i) in filtered" :key="ps.id_pesanan">
                <td class="row-no">{{ i + 1 }}</td>
                <td class="row-name">{{ ps.pelanggan?.nama_pelanggan || '-' }}</td>
                <td class="row-sub">{{ fmtDate(ps.tanggal) }}</td>
                <td>
                  <span class="chip">{{ ps.produk?.length || 0 }} produk</span>
                </td>
                <td class="row-total">{{ rupiah(total(ps.produk)) }}</td>
                <td>
                  <div class="d-flex gap-2" style="justify-content:flex-end">
                    <button @click="openDetail(ps)" class="tbl-btn">Detail</button>
                    <button @click="openEdit(ps)"   class="tbl-btn">Edit</button>
                    <button @click="remove(ps.id_pesanan)" class="tbl-btn tbl-btn-danger">Hapus</button>
                  </div>
                </td>
              </tr>
              <tr v-if="!filtered.length">
                <td colspan="6">
                  <div class="empty">
                    <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" style="color:var(--text-3)" stroke-linecap="round"><polyline points="9 11 12 14 22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>
                    <span>{{ search ? 'Tidak ditemukan.' : 'Belum ada pesanan.' }}</span>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- Modal Detail -->
    <transition name="modal-fade">
      <div v-if="showDetail" class="overlay" @click.self="showDetail = false">
        <div class="modal">
          <div class="modal-head">
            <div>
              <p class="modal-title">Detail Pesanan</p>
              <p v-if="detail" class="modal-sub"># {{ detail.id_pesanan }} &middot; {{ fmtDate(detail.tanggal) }}</p>
            </div>
            <button class="icon-btn" @click="showDetail = false">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
            </button>
          </div>

          <div class="modal-body">
            <div v-if="loadingDetail" class="empty">
              <div class="spinner"></div><span>Memuat…</span>
            </div>
            <template v-else-if="detail">
              <div class="detail-meta">
                <div class="meta-item">
                  <span class="meta-key">Pelanggan</span>
                  <span class="meta-val">{{ detail.pelanggan?.nama_pelanggan }}</span>
                </div>
                <div class="meta-item">
                  <span class="meta-key">Tanggal</span>
                  <span class="meta-val">{{ fmtDate(detail.tanggal) }}</span>
                </div>
              </div>

              <table class="detail-tbl">
                <thead>
                  <tr>
                    <th>Produk</th>
                    <th style="text-align:center; width:60px">Qty</th>
                    <th style="text-align:right">Harga</th>
                    <th style="text-align:right">Subtotal</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="p in detail.produk" :key="p.id">
                    <td>{{ p.nama_barang }}</td>
                    <td style="text-align:center; color:var(--text-2)">{{ p.pivot.jumlah }}</td>
                    <td style="text-align:right; color:var(--text-2); font-size:.85rem">{{ rupiah(p.harga_barang) }}</td>
                    <td style="text-align:right; font-weight:600">{{ rupiah(p.harga_barang * p.pivot.jumlah) }}</td>
                  </tr>
                </tbody>
              </table>

              <div class="detail-total">
                <span>Total</span>
                <span class="detail-total-val">{{ rupiah(total(detail.produk)) }}</span>
              </div>
            </template>
          </div>

          <div class="modal-foot">
            <button @click="showDetail = false" class="btn btn-secondary">Tutup</button>
          </div>
        </div>
      </div>
    </transition>
  </AdminLayout>
</template>

<style scoped>
/* page */
.page-head  { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:1.5rem; }
.page-title { font-size:1.25rem; font-weight:700; color:var(--text); margin:0 0 .15rem; }
.page-desc  { font-size:.8125rem; color:var(--text-2); margin:0; }

/* card */
.card {
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-xs);
  overflow:hidden;
  margin-bottom:1.25rem;
}
.form-card { margin-bottom:1.25rem; }

.card-head {
  display:flex; align-items:center; justify-content:space-between;
  padding:.875rem 1.25rem;
  border-bottom:1px solid var(--border);
  background:var(--surface-2);
}
.card-label { font-size:.875rem; font-weight:600; color:var(--text); }
.card-body  { padding:1.25rem; }

.icon-btn {
  width:28px; height:28px; border-radius:var(--radius-md);
  display:flex; align-items:center; justify-content:center;
  background:transparent; border:1px solid var(--border); color:var(--text-2);
  transition:background var(--transition);
}
.icon-btn:hover { background:var(--surface-2); }

/* form footer */
.form-foot {
  display:flex; gap:.5rem; justify-content:flex-end;
  padding-top:1rem; margin-top:.5rem;
  border-top:1px solid var(--border);
}

/* items builder */
.items-box {
  border:1px solid var(--border);
  border-radius:var(--radius-md);
  overflow:hidden;
  margin-bottom:.25rem;
}
.items-top {
  display:flex; justify-content:space-between; align-items:center;
  padding:.625rem 1rem;
  background:var(--surface-2);
  border-bottom:1px solid var(--border);
}
.items-label { font-size:.8125rem; font-weight:600; color:var(--text); }
.add-btn {
  font-size:.78rem; font-weight:500; padding:.25rem .625rem;
  border-radius:var(--radius-sm); border:1px solid var(--primary-border);
  background:var(--primary-light); color:var(--primary); cursor:pointer;
  font-family:inherit; transition:background var(--transition);
}
.add-btn:hover { background:#dbeafe; }

.items-body { padding:.75rem; display:flex; flex-direction:column; gap:.5rem; }

.item-row {
  display:flex; align-items:center; gap:.625rem;
  padding:.625rem .75rem;
  background:var(--surface-2);
  border:1px solid var(--border);
  border-radius:var(--radius-md);
}
.item-num {
  width:22px; height:22px; border-radius:50%;
  background:var(--border); color:var(--text-2);
  font-size:.7rem; font-weight:700;
  display:flex; align-items:center; justify-content:center;
  flex-shrink:0;
}
.qty-group { display:flex; flex-direction:column; }
.qty-inp   { width:72px; }
.rm-btn {
  width:26px; height:26px; border-radius:var(--radius-sm); flex-shrink:0;
  background:var(--danger-light); border:1px solid var(--danger-border);
  color:var(--danger); display:flex; align-items:center; justify-content:center;
  transition:background var(--transition);
}
.rm-btn:hover:not(:disabled) { background:#fee2e2; }
.rm-btn:disabled { opacity:.35; cursor:not-allowed; }

.items-total {
  display:flex; justify-content:space-between; align-items:center;
  padding:.625rem 1rem;
  border-top:1px solid var(--border);
  background:var(--surface-2);
}
.items-total-label { font-size:.8125rem; font-weight:500; color:var(--text-2); }
.items-total-val   { font-size:.9375rem; font-weight:700; color:var(--text); }

/* toolbar */
.card-toolbar {
  display:flex; align-items:center; justify-content:space-between;
  padding:.75rem 1.25rem; border-bottom:1px solid var(--border); gap:1rem;
}
.search-wrap { position:relative; flex:1; max-width:280px; }
.search-ic { position:absolute; left:.625rem; top:50%; transform:translateY(-50%); color:var(--text-3); pointer-events:none; }
.search-inp {
  width:100%; padding:.4375rem .75rem .4375rem 2rem;
  font-size:.8125rem; border:1px solid var(--border-2);
  border-radius:var(--radius-md); background:var(--surface-2);
  color:var(--text); font-family:inherit;
  transition:border-color var(--transition), box-shadow var(--transition);
}
.search-inp:focus { outline:none; border-color:var(--primary); box-shadow:0 0 0 3px rgba(29,78,216,.1); background:var(--surface); }
.search-inp::placeholder { color:var(--text-3); }
.tbl-count { font-size:.8rem; color:var(--text-3); white-space:nowrap; }

/* table */
.row-no    { font-size:.8rem; color:var(--text-3); }
.row-name  { font-weight:600; font-size:.9rem; }
.row-sub   { font-size:.875rem; color:var(--text-2); }
.row-total { font-weight:600; font-size:.9rem; }

.chip {
  display:inline-block; padding:.175rem .55rem;
  border-radius:var(--radius-sm);
  background:var(--surface-2); border:1px solid var(--border);
  font-size:.775rem; font-weight:500; color:var(--text-2);
}

.tbl-btn {
  padding:.25rem .625rem; font-size:.78rem; font-weight:500;
  border-radius:var(--radius-sm); border:1px solid var(--border-2);
  background:var(--surface); color:var(--text-2);
  font-family:inherit; transition:background var(--transition);
}
.tbl-btn:hover { background:var(--surface-2); color:var(--text); }
.tbl-btn-danger { border-color:var(--danger-border); color:var(--danger); background:var(--danger-light); }
.tbl-btn-danger:hover { background:#fee2e2; }

/* empty / spinner */
.empty { display:flex; flex-direction:column; align-items:center; gap:.5rem; padding:2.5rem 1rem; color:var(--text-3); font-size:.875rem; }
.spinner { width:24px; height:24px; border:2px solid var(--border); border-top-color:var(--primary); border-radius:50%; animation:spin .7s linear infinite; }
@keyframes spin { to { transform:rotate(360deg); } }

/* modal */
.overlay {
  position:fixed; inset:0;
  background:rgba(15,23,42,.35);
  backdrop-filter:blur(3px);
  display:flex; align-items:center; justify-content:center;
  z-index:200; padding:1rem;
}
.modal {
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius-xl);
  box-shadow:var(--shadow-lg);
  width:100%; max-width:520px; max-height:88vh;
  display:flex; flex-direction:column;
  overflow:hidden;
}
.modal-head {
  display:flex; justify-content:space-between; align-items:flex-start;
  padding:1rem 1.25rem;
  border-bottom:1px solid var(--border);
  background:var(--surface-2);
  flex-shrink:0;
}
.modal-title { font-size:.9rem; font-weight:700; color:var(--text); margin:0 0 .15rem; }
.modal-sub   { font-size:.78rem; color:var(--text-2); margin:0; }
.modal-body  { padding:1.25rem; overflow-y:auto; flex:1; }
.modal-foot  { padding:.875rem 1.25rem; border-top:1px solid var(--border); display:flex; justify-content:flex-end; flex-shrink:0; }

/* detail content */
.detail-meta {
  display:flex; gap:2rem;
  padding:.75rem 1rem;
  background:var(--surface-2);
  border:1px solid var(--border);
  border-radius:var(--radius-md);
  margin-bottom:1rem;
}
.meta-item { display:flex; flex-direction:column; gap:.125rem; }
.meta-key  { font-size:.7rem; font-weight:600; text-transform:uppercase; letter-spacing:.06em; color:var(--text-3); }
.meta-val  { font-size:.875rem; font-weight:600; color:var(--text); }

.detail-tbl { border:1px solid var(--border); border-radius:var(--radius-md); overflow:hidden; }
.detail-tbl table { margin:0; }

.detail-total {
  display:flex; justify-content:space-between; align-items:center;
  margin-top:.875rem; padding:.75rem 1rem;
  background:var(--surface-2);
  border:1px solid var(--border);
  border-radius:var(--radius-md);
}
.detail-total span:first-child { font-size:.8125rem; font-weight:600; color:var(--text-2); }
.detail-total-val { font-size:1rem; font-weight:700; color:var(--text); }

/* transitions */
.drop-enter-active, .drop-leave-active { transition:all .2s ease; }
.drop-enter-from, .drop-leave-to { opacity:0; transform:translateY(-8px); }

.modal-fade-enter-active, .modal-fade-leave-active { transition:opacity .2s ease; }
.modal-fade-enter-from, .modal-fade-leave-to { opacity:0; }
.modal-fade-enter-from .modal, .modal-fade-leave-to .modal { transform:scale(.97) translateY(6px); transition:transform .2s ease; }
</style>
