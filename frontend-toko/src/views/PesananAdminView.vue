<script setup>
import { ref, onMounted, computed } from 'vue'
import AdminLayout from '../components/AdminLayout.vue'
import api from '../utils/api.js'

const pesanans  = ref([])
const pelanggans = ref([])
const produks   = ref([])
const loading   = ref(true)
const saving    = ref(false)
const searchQuery = ref('')

const showForm   = ref(false)
const isEdit     = ref(false)
const showDetail = ref(false)
const detailPesanan = ref(null)
const loadingDetail = ref(false)

const form = ref({
  id_pesanan: null,
  id_pelanggan: '',
  tanggal: '',
  items: [{ id_produk: '', jumlah: 1 }],
})

// ——— Computed ———

const filteredPesanans = computed(() => {
  if (!searchQuery.value) return pesanans.value
  const q = searchQuery.value.toLowerCase()
  return pesanans.value.filter(p =>
    p.pelanggan?.nama_pelanggan?.toLowerCase().includes(q) ||
    String(p.id_pesanan).includes(q)
  )
})

// ——— Helpers ———

const todayDate = () => new Date().toISOString().split('T')[0]

const formatDate = (d) => {
  if (!d) return '-'
  return new Date(d).toLocaleDateString('id-ID', { day: '2-digit', month: 'short', year: 'numeric' })
}

const formatRupiah = (n) => 'Rp ' + Number(n || 0).toLocaleString('id-ID')

const totalPesanan = (produkList) => {
  if (!produkList?.length) return 0
  return produkList.reduce((sum, p) => sum + p.harga_barang * p.pivot.jumlah, 0)
}

const subtotalItem = (item) => {
  const prod = produks.value.find(p => p.id === Number(item.id_produk))
  return prod ? prod.harga_barang * item.jumlah : 0
}

const formTotal = computed(() =>
  form.value.items.reduce((sum, item) => sum + subtotalItem(item), 0)
)

// ——— Fetch ———

const fetchPesanan = async () => {
  loading.value = true
  try {
    const res = await api.get('/pesanan')
    pesanans.value = res.data.data
  } catch (e) { console.error(e) }
  finally { loading.value = false }
}

const fetchPelanggan = async () => {
  try {
    const res = await api.get('/pelanggan')
    pelanggans.value = res.data.data
  } catch (e) { console.error(e) }
}

const fetchProduk = async () => {
  try {
    const res = await api.get('/produk')
    produks.value = res.data.data
  } catch (e) { console.error(e) }
}

onMounted(() => {
  fetchPesanan()
  fetchPelanggan()
  fetchProduk()
})

// ——— Form Items ———

const addItem = () => form.value.items.push({ id_produk: '', jumlah: 1 })

const removeItem = (i) => {
  if (form.value.items.length > 1) form.value.items.splice(i, 1)
}

// ——— CRUD ———

const openAddForm = () => {
  isEdit.value = false
  form.value = {
    id_pesanan: null,
    id_pelanggan: pelanggans.value[0]?.id_pelanggan || '',
    tanggal: todayDate(),
    items: [{ id_produk: produks.value[0]?.id || '', jumlah: 1 }],
  }
  showForm.value = true
}

const openEditForm = (pesanan) => {
  isEdit.value = true
  form.value = {
    id_pesanan: pesanan.id_pesanan,
    id_pelanggan: pesanan.id_pelanggan,
    tanggal: pesanan.tanggal,
    items: pesanan.produk.map(p => ({ id_produk: p.id, jumlah: p.pivot.jumlah })),
  }
  showForm.value = true
}

const openDetail = async (pesanan) => {
  loadingDetail.value = true
  showDetail.value = true
  detailPesanan.value = null
  try {
    const res = await api.get(`/pesanan/${pesanan.id_pesanan}`)
    detailPesanan.value = res.data.data
  } catch { alert('Gagal memuat detail pesanan') }
  finally { loadingDetail.value = false }
}

const savePesanan = async () => {
  if (form.value.items.some(i => !i.id_produk || i.jumlah < 1)) {
    alert('Lengkapi semua item produk dan jumlahnya.')
    return
  }
  saving.value = true
  try {
    const payload = {
      id_pelanggan: form.value.id_pelanggan,
      tanggal: form.value.tanggal,
      items: form.value.items,
    }
    if (isEdit.value) {
      await api.put(`/pesanan/${form.value.id_pesanan}`, payload)
    } else {
      await api.post('/pesanan', payload)
    }
    showForm.value = false
    fetchPesanan()
  } catch (e) {
    alert('Gagal menyimpan: ' + (e.response?.data?.message || e.message))
  } finally {
    saving.value = false
  }
}

const hapusPesanan = async (id) => {
  if (confirm('Yakin ingin menghapus pesanan ini?')) {
    try {
      await api.delete(`/pesanan/${id}`)
      fetchPesanan()
    } catch (e) {
      alert(e.response?.data?.message || 'Gagal menghapus pesanan')
    }
  }
}

const produkNama = (id) => produks.value.find(p => p.id === Number(id))?.nama_barang || '-'
</script>

<template>
  <AdminLayout>
    <div class="fade-in">

      <!-- Page Header -->
      <div class="page-header">
        <div>
          <h2 class="page-title">Pesanan</h2>
          <p class="page-subtitle">Kelola semua transaksi pesanan</p>
        </div>
        <button v-if="!showForm" @click="openAddForm" class="btn btn-primary">
          <span>+</span> Tambah Pesanan
        </button>
      </div>

      <!-- ——— Form Card ——— -->
      <transition name="slide-down">
        <div v-if="showForm" class="form-card">
          <div class="form-card-header">
            <div class="form-card-icon">{{ isEdit ? '✏️' : '🛒' }}</div>
            <div>
              <h3 class="form-card-title">{{ isEdit ? 'Edit Pesanan' : 'Buat Pesanan Baru' }}</h3>
              <p class="form-card-sub">Pilih pelanggan, tanggal, dan tambahkan produk</p>
            </div>
          </div>

          <form @submit.prevent="savePesanan" class="form-body">
            <!-- Row 1: pelanggan + tanggal -->
            <div class="grid grid-cols-2">
              <div class="form-group">
                <label class="form-label">Pelanggan <span class="required">*</span></label>
                <select v-model="form.id_pelanggan" class="form-control" required>
                  <option value="" disabled>-- Pilih Pelanggan --</option>
                  <option v-for="p in pelanggans" :key="p.id_pelanggan" :value="p.id_pelanggan">
                    {{ p.nama_pelanggan }}
                  </option>
                </select>
              </div>
              <div class="form-group">
                <label class="form-label">Tanggal <span class="required">*</span></label>
                <input type="date" v-model="form.tanggal" class="form-control" required>
              </div>
            </div>

            <!-- Items -->
            <div class="items-section">
              <div class="items-header">
                <span class="items-title">Item Produk</span>
                <button type="button" @click="addItem" class="add-item-btn">+ Tambah Baris</button>
              </div>

              <div class="items-list">
                <div
                  v-for="(item, index) in form.items"
                  :key="index"
                  class="item-row"
                >
                  <div class="item-number">{{ index + 1 }}</div>

                  <div class="form-group" style="flex: 1; margin: 0;">
                    <select v-model="item.id_produk" class="form-control" required>
                      <option value="" disabled>-- Pilih Produk --</option>
                      <option v-for="prod in produks" :key="prod.id" :value="prod.id">
                        {{ prod.nama_barang }}
                      </option>
                    </select>
                  </div>

                  <div style="display: flex; flex-direction: column; gap: 0.2rem;">
                    <span style="font-size: 0.75rem; color: var(--text-muted);">Jumlah</span>
                    <input
                      type="number"
                      v-model.number="item.jumlah"
                      class="form-control"
                      min="1"
                      required
                      style="width: 88px;"
                    >
                  </div>

                  <div class="item-subtotal">
                    <span style="font-size: 0.75rem; color: var(--text-muted);">Subtotal</span>
                    <span style="font-size: 0.875rem; font-weight: 600; color: var(--primary-color);">
                      {{ formatRupiah(subtotalItem(item)) }}
                    </span>
                  </div>

                  <button
                    type="button"
                    @click="removeItem(index)"
                    class="remove-btn"
                    :disabled="form.items.length === 1"
                    title="Hapus baris"
                  >✕</button>
                </div>
              </div>

              <!-- Total Preview -->
              <div class="total-preview">
                <span class="text-muted">Total Pesanan</span>
                <span class="total-amount">{{ formatRupiah(formTotal) }}</span>
              </div>
            </div>

            <div class="form-actions">
              <button type="button" @click="showForm = false" class="btn btn-secondary">Batal</button>
              <button type="submit" class="btn btn-primary" :disabled="saving">
                <span v-if="saving">Menyimpan...</span>
                <span v-else>{{ isEdit ? 'Simpan Perubahan' : 'Buat Pesanan' }}</span>
              </button>
            </div>
          </form>
        </div>
      </transition>

      <!-- ——— Table Card ——— -->
      <div class="table-card">
        <div class="table-toolbar">
          <div class="search-box">
            <span class="search-icon">🔍</span>
            <input
              v-model="searchQuery"
              type="text"
              placeholder="Cari nama pelanggan..."
              class="search-input"
            >
          </div>
          <div class="table-meta text-muted">{{ filteredPesanans.length }} pesanan</div>
        </div>

        <div v-if="loading" class="empty-state">
          <div class="spinner"></div>
          <p class="text-muted">Memuat data...</p>
        </div>

        <div v-else class="table-responsive">
          <table>
            <thead>
              <tr>
                <th style="width: 60px;">#</th>
                <th>Pelanggan</th>
                <th>Tanggal</th>
                <th>Item</th>
                <th>Total</th>
                <th style="text-align: right; width: 230px;">Aksi</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="pesanan in filteredPesanans" :key="pesanan.id_pesanan">
                <td class="text-muted" style="font-size: 0.85rem;">{{ pesanan.id_pesanan }}</td>
                <td>
                  <div class="d-flex align-center gap-2">
                    <div class="avatar-order">🛒</div>
                    <div>
                      <strong>{{ pesanan.pelanggan?.nama_pelanggan || '-' }}</strong>
                    </div>
                  </div>
                </td>
                <td>
                  <span class="date-badge">{{ formatDate(pesanan.tanggal) }}</span>
                </td>
                <td>
                  <span class="count-badge">{{ pesanan.produk?.length || 0 }} produk</span>
                </td>
                <td>
                  <strong style="color: var(--primary-color);">
                    {{ formatRupiah(totalPesanan(pesanan.produk)) }}
                  </strong>
                </td>
                <td style="text-align: right;">
                  <div class="d-flex gap-2" style="justify-content: flex-end;">
                    <button @click="openDetail(pesanan)" class="action-btn detail-btn">Detail</button>
                    <button @click="openEditForm(pesanan)" class="action-btn edit-btn">Edit</button>
                    <button @click="hapusPesanan(pesanan.id_pesanan)" class="action-btn delete-btn">Hapus</button>
                  </div>
                </td>
              </tr>
              <tr v-if="filteredPesanans.length === 0">
                <td colspan="6">
                  <div class="empty-state">
                    <span style="font-size: 2.5rem;">🛒</span>
                    <p class="text-muted">{{ searchQuery ? 'Tidak ada hasil pencarian.' : 'Belum ada data pesanan.' }}</p>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- ——— Modal Detail ——— -->
    <transition name="modal-fade">
      <div v-if="showDetail" class="modal-overlay" @click.self="showDetail = false">
        <div class="modal-box">
          <!-- Modal Header -->
          <div class="modal-header">
            <div>
              <h3 class="modal-title">Detail Pesanan</h3>
              <p v-if="detailPesanan" class="modal-sub">#{{ detailPesanan.id_pesanan }} · {{ formatDate(detailPesanan.tanggal) }}</p>
            </div>
            <button @click="showDetail = false" class="modal-close">✕</button>
          </div>

          <!-- Modal Body -->
          <div class="modal-body">
            <!-- Loading -->
            <div v-if="loadingDetail" class="empty-state">
              <div class="spinner"></div>
              <p class="text-muted">Memuat detail...</p>
            </div>

            <template v-else-if="detailPesanan">
              <!-- Info Pelanggan -->
              <div class="detail-info">
                <div class="detail-info-item">
                  <span class="detail-label">Pelanggan</span>
                  <span class="detail-value">{{ detailPesanan.pelanggan?.nama_pelanggan }}</span>
                </div>
                <div class="detail-info-item">
                  <span class="detail-label">Tanggal</span>
                  <span class="detail-value">{{ formatDate(detailPesanan.tanggal) }}</span>
                </div>
              </div>

              <!-- Tabel Produk -->
              <div class="detail-table-wrap">
                <table>
                  <thead>
                    <tr>
                      <th>Produk</th>
                      <th style="text-align: center; width: 80px;">Qty</th>
                      <th style="text-align: right;">Harga</th>
                      <th style="text-align: right;">Subtotal</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="p in detailPesanan.produk" :key="p.id">
                      <td><strong>{{ p.nama_barang }}</strong></td>
                      <td style="text-align: center;">
                        <span class="qty-chip">× {{ p.pivot.jumlah }}</span>
                      </td>
                      <td style="text-align: right; color: var(--text-muted); font-size: 0.875rem;">
                        {{ formatRupiah(p.harga_barang) }}
                      </td>
                      <td style="text-align: right; font-weight: 600;">
                        {{ formatRupiah(p.harga_barang * p.pivot.jumlah) }}
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>

              <!-- Total Row -->
              <div class="modal-total">
                <span>Total Pembayaran</span>
                <span class="modal-total-amount">{{ formatRupiah(totalPesanan(detailPesanan.produk)) }}</span>
              </div>
            </template>
          </div>

          <div class="modal-footer">
            <button @click="showDetail = false" class="btn btn-secondary">Tutup</button>
          </div>
        </div>
      </div>
    </transition>
  </AdminLayout>
</template>

<style scoped>
/* ——— Page Header ——— */
.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.75rem;
}
.page-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 0.2rem;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.page-subtitle { font-size: 0.875rem; color: var(--text-muted); margin: 0; }

/* ——— Form Card ——— */
.form-card {
  background: var(--bg-surface);
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow-md);
  margin-bottom: 1.5rem;
  overflow: hidden;
}
.form-card-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.25rem 1.5rem;
  background: linear-gradient(135deg, rgba(99,102,241,0.06), rgba(236,72,153,0.04));
  border-bottom: 1px solid var(--border-color);
}
.form-card-icon { font-size: 1.5rem; }
.form-card-title { font-size: 1rem; font-weight: 600; margin: 0 0 0.1rem; }
.form-card-sub { font-size: 0.8rem; color: var(--text-muted); margin: 0; }
.form-body { padding: 1.5rem; }
.required { color: #ef4444; margin-left: 2px; }

/* Items Section */
.items-section {
  margin-top: 0.5rem;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  overflow: hidden;
}
.items-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 1rem;
  background: var(--bg-light);
  border-bottom: 1px solid var(--border-color);
}
.items-title { font-size: 0.875rem; font-weight: 600; color: var(--text-dark); }
.add-item-btn {
  font-size: 0.8rem;
  padding: 0.3rem 0.75rem;
  border-radius: 6px;
  background: rgba(99,102,241,0.1);
  color: var(--primary-color);
  border: 1px solid rgba(99,102,241,0.2);
  cursor: pointer;
  font-family: inherit;
  font-weight: 500;
  transition: var(--transition);
}
.add-item-btn:hover { background: rgba(99,102,241,0.18); }

.items-list { padding: 0.75rem; display: flex; flex-direction: column; gap: 0.5rem; }
.item-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem;
  background: var(--bg-light);
  border-radius: 8px;
  border: 1px solid var(--border-color);
}
.item-number {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: rgba(99,102,241,0.12);
  color: var(--primary-color);
  font-size: 0.75rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.item-subtotal {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  min-width: 110px;
  text-align: right;
}
.remove-btn {
  width: 28px;
  height: 28px;
  border-radius: 6px;
  background: rgba(239,68,68,0.08);
  color: #ef4444;
  border: 1px solid rgba(239,68,68,0.2);
  cursor: pointer;
  font-size: 0.75rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: var(--transition);
  flex-shrink: 0;
}
.remove-btn:hover:not(:disabled) { background: rgba(239,68,68,0.18); }
.remove-btn:disabled { opacity: 0.35; cursor: not-allowed; }

.total-preview {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.875rem 1rem;
  background: linear-gradient(135deg, rgba(99,102,241,0.06), rgba(236,72,153,0.04));
  border-top: 1px solid var(--border-color);
}
.total-preview .text-muted { font-size: 0.875rem; font-weight: 500; }
.total-amount { font-size: 1.1rem; font-weight: 700; color: var(--primary-color); }

.form-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
  margin-top: 1.25rem;
  padding-top: 1.25rem;
  border-top: 1px solid var(--border-color);
}

/* ——— Table Card ——— */
.table-card {
  background: var(--bg-surface);
  border-radius: var(--radius-lg);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow-md);
  overflow: hidden;
}
.table-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid var(--border-color);
  gap: 1rem;
}
.search-box { position: relative; flex: 1; max-width: 320px; }
.search-icon {
  position: absolute;
  left: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  font-size: 0.9rem;
  pointer-events: none;
}
.search-input {
  width: 100%;
  padding: 0.5rem 0.75rem 0.5rem 2.25rem;
  font-size: 0.875rem;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  background: var(--bg-light);
  color: var(--text-dark);
  font-family: inherit;
  transition: var(--transition);
}
.search-input:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(99,102,241,0.15);
  background: var(--bg-surface);
}
.table-meta { font-size: 0.825rem; white-space: nowrap; }

/* Badges */
.avatar-order {
  width: 34px; height: 34px;
  border-radius: 8px;
  background: rgba(245,158,11,0.1);
  display: flex; align-items: center; justify-content: center;
  font-size: 1rem;
  flex-shrink: 0;
}
.date-badge {
  font-size: 0.825rem;
  color: var(--text-muted);
  font-weight: 500;
}
.count-badge {
  display: inline-block;
  padding: 0.2rem 0.65rem;
  border-radius: 999px;
  background: rgba(99,102,241,0.1);
  color: var(--primary-color);
  font-size: 0.775rem;
  font-weight: 600;
}

/* Action Buttons */
.action-btn {
  padding: 0.3rem 0.75rem;
  font-size: 0.8rem;
  font-weight: 500;
  border-radius: 6px;
  border: 1px solid transparent;
  cursor: pointer;
  transition: var(--transition);
  font-family: inherit;
}
.detail-btn {
  background: rgba(16,185,129,0.08);
  color: #10b981;
  border-color: rgba(16,185,129,0.2);
}
.detail-btn:hover { background: rgba(16,185,129,0.18); }
.edit-btn {
  background: rgba(99,102,241,0.08);
  color: var(--primary-color);
  border-color: rgba(99,102,241,0.2);
}
.edit-btn:hover { background: rgba(99,102,241,0.18); }
.delete-btn {
  background: rgba(239,68,68,0.08);
  color: #ef4444;
  border-color: rgba(239,68,68,0.2);
}
.delete-btn:hover { background: rgba(239,68,68,0.18); }

/* Empty State */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 3rem 1rem;
}
.empty-state p { margin: 0; font-size: 0.9rem; }

/* Spinner */
.spinner {
  width: 32px; height: 32px;
  border: 3px solid var(--border-color);
  border-top-color: var(--primary-color);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

/* ——— Modal ——— */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.4);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 200;
  padding: 1rem;
}
.modal-box {
  background: var(--bg-surface);
  border-radius: var(--radius-lg);
  box-shadow: 0 25px 50px -12px rgba(0,0,0,0.25);
  width: 100%;
  max-width: 560px;
  max-height: 85vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid var(--border-color);
}
.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid var(--border-color);
  background: linear-gradient(135deg, rgba(99,102,241,0.05), rgba(236,72,153,0.03));
  flex-shrink: 0;
}
.modal-title { font-size: 1.05rem; font-weight: 700; margin: 0 0 0.2rem; }
.modal-sub { font-size: 0.8rem; color: var(--text-muted); margin: 0; }
.modal-close {
  width: 30px; height: 30px;
  border-radius: 6px;
  background: var(--bg-light);
  border: 1px solid var(--border-color);
  cursor: pointer;
  font-size: 0.8rem;
  display: flex; align-items: center; justify-content: center;
  transition: var(--transition);
  color: var(--text-muted);
  flex-shrink: 0;
}
.modal-close:hover { background: rgba(239,68,68,0.1); color: #ef4444; border-color: rgba(239,68,68,0.3); }
.modal-body { padding: 1.5rem; overflow-y: auto; flex: 1; }
.modal-footer {
  padding: 1rem 1.5rem;
  border-top: 1px solid var(--border-color);
  display: flex;
  justify-content: flex-end;
  flex-shrink: 0;
}

/* Detail Info */
.detail-info {
  display: flex;
  gap: 1.5rem;
  padding: 0.875rem 1rem;
  background: var(--bg-light);
  border-radius: var(--radius-md);
  margin-bottom: 1.25rem;
}
.detail-info-item { display: flex; flex-direction: column; gap: 0.15rem; }
.detail-label { font-size: 0.75rem; color: var(--text-muted); font-weight: 500; text-transform: uppercase; letter-spacing: 0.05em; }
.detail-value { font-size: 0.9rem; font-weight: 600; }

.detail-table-wrap { border-radius: var(--radius-md); overflow: hidden; border: 1px solid var(--border-color); }
.detail-table-wrap table { margin: 0; }

.qty-chip {
  display: inline-block;
  padding: 0.15rem 0.5rem;
  background: rgba(99,102,241,0.1);
  color: var(--primary-color);
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 600;
}

.modal-total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
  padding: 0.875rem 1rem;
  background: linear-gradient(135deg, rgba(99,102,241,0.08), rgba(236,72,153,0.05));
  border-radius: var(--radius-md);
  border: 1px solid rgba(99,102,241,0.15);
}
.modal-total span:first-child { font-size: 0.875rem; font-weight: 600; color: var(--text-muted); }
.modal-total-amount { font-size: 1.2rem; font-weight: 800; color: var(--primary-color); }

/* Transitions */
.slide-down-enter-active, .slide-down-leave-active { transition: all 0.3s ease; }
.slide-down-enter-from, .slide-down-leave-to { opacity: 0; transform: translateY(-12px); }

.modal-fade-enter-active, .modal-fade-leave-active { transition: all 0.25s ease; }
.modal-fade-enter-from, .modal-fade-leave-to { opacity: 0; }
.modal-fade-enter-from .modal-box, .modal-fade-leave-to .modal-box { transform: scale(0.96) translateY(8px); }
</style>
