<script setup>
import { ref, onMounted, computed } from 'vue'
import AdminLayout from '../components/AdminLayout.vue'
import api from '../utils/api.js'

const pelanggans = ref([])
const loading = ref(true)
const searchQuery = ref('')

const showForm = ref(false)
const isEdit = ref(false)
const saving = ref(false)
const form = ref({ id_pelanggan: null, nama_pelanggan: '', alamat: '' })

const filteredPelanggans = computed(() => {
  if (!searchQuery.value) return pelanggans.value
  const q = searchQuery.value.toLowerCase()
  return pelanggans.value.filter(p =>
    p.nama_pelanggan.toLowerCase().includes(q) ||
    p.alamat.toLowerCase().includes(q)
  )
})

const fetchPelanggan = async () => {
  loading.value = true
  try {
    const response = await api.get('/pelanggan')
    pelanggans.value = response.data.data
  } catch (error) {
    console.error('Gagal mengambil data pelanggan', error)
  } finally {
    loading.value = false
  }
}

onMounted(() => fetchPelanggan())

const openAddForm = () => {
  isEdit.value = false
  form.value = { id_pelanggan: null, nama_pelanggan: '', alamat: '' }
  showForm.value = true
}

const openEditForm = (pelanggan) => {
  isEdit.value = true
  form.value = { ...pelanggan }
  showForm.value = true
}

const cancelForm = () => {
  showForm.value = false
}

const savePelanggan = async () => {
  saving.value = true
  try {
    if (isEdit.value) {
      await api.put(`/pelanggan/${form.value.id_pelanggan}`, form.value)
    } else {
      await api.post('/pelanggan', form.value)
    }
    showForm.value = false
    fetchPelanggan()
  } catch (error) {
    alert('Gagal menyimpan: ' + (error.response?.data?.message || error.message))
  } finally {
    saving.value = false
  }
}

const hapusPelanggan = async (id) => {
  if (confirm('Yakin ingin menghapus pelanggan ini?')) {
    try {
      await api.delete(`/pelanggan/${id}`)
      fetchPelanggan()
    } catch (error) {
      alert(error.response?.data?.message || 'Gagal menghapus pelanggan')
    }
  }
}

const getInitial = (name) => name ? name.charAt(0).toUpperCase() : '?'
</script>

<template>
  <AdminLayout>
    <div class="fade-in">

      <!-- Page Header -->
      <div class="page-header">
        <div>
          <h2 class="page-title">Pelanggan</h2>
          <p class="page-subtitle">Kelola data pelanggan toko</p>
        </div>
        <button v-if="!showForm" @click="openAddForm" class="btn btn-primary">
          <span>+</span> Tambah Pelanggan
        </button>
      </div>

      <!-- Form Card -->
      <transition name="slide-down">
        <div v-if="showForm" class="form-card">
          <div class="form-card-header">
            <div class="form-card-icon">{{ isEdit ? '✏️' : '👤' }}</div>
            <div>
              <h3 class="form-card-title">{{ isEdit ? 'Edit Pelanggan' : 'Tambah Pelanggan Baru' }}</h3>
              <p class="form-card-sub">Isi data pelanggan dengan benar</p>
            </div>
          </div>

          <form @submit.prevent="savePelanggan" class="form-body">
            <div class="grid grid-cols-2">
              <div class="form-group">
                <label class="form-label">Nama Pelanggan <span class="required">*</span></label>
                <input
                  type="text"
                  v-model="form.nama_pelanggan"
                  class="form-control"
                  placeholder="Contoh: Budi Santoso"
                  required
                  autofocus
                >
              </div>
              <div class="form-group">
                <label class="form-label">Alamat <span class="required">*</span></label>
                <input
                  type="text"
                  v-model="form.alamat"
                  class="form-control"
                  placeholder="Contoh: Jl. Merdeka No. 12, Jakarta"
                  required
                >
              </div>
            </div>

            <div class="form-actions">
              <button type="button" @click="cancelForm" class="btn btn-secondary">Batal</button>
              <button type="submit" class="btn btn-primary" :disabled="saving">
                <span v-if="saving">Menyimpan...</span>
                <span v-else>{{ isEdit ? 'Simpan Perubahan' : 'Tambah Pelanggan' }}</span>
              </button>
            </div>
          </form>
        </div>
      </transition>

      <!-- Table Card -->
      <div class="table-card">
        <!-- Toolbar -->
        <div class="table-toolbar">
          <div class="search-box">
            <span class="search-icon">🔍</span>
            <input
              v-model="searchQuery"
              type="text"
              placeholder="Cari nama atau alamat..."
              class="search-input"
            >
          </div>
          <div class="table-meta text-muted">
            {{ filteredPelanggans.length }} pelanggan
          </div>
        </div>

        <!-- Loading -->
        <div v-if="loading" class="empty-state">
          <div class="spinner"></div>
          <p class="text-muted">Memuat data...</p>
        </div>

        <!-- Table -->
        <div v-else class="table-responsive">
          <table>
            <thead>
              <tr>
                <th style="width: 60px;">#</th>
                <th>Pelanggan</th>
                <th>Alamat</th>
                <th style="text-align: right; width: 180px;">Aksi</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="p in filteredPelanggans" :key="p.id_pelanggan">
                <td class="text-muted" style="font-size: 0.85rem;">{{ p.id_pelanggan }}</td>
                <td>
                  <div class="d-flex align-center gap-2">
                    <div class="avatar">{{ getInitial(p.nama_pelanggan) }}</div>
                    <strong>{{ p.nama_pelanggan }}</strong>
                  </div>
                </td>
                <td class="text-muted">{{ p.alamat }}</td>
                <td style="text-align: right;">
                  <div class="d-flex gap-2" style="justify-content: flex-end;">
                    <button @click="openEditForm(p)" class="action-btn edit-btn">Edit</button>
                    <button @click="hapusPelanggan(p.id_pelanggan)" class="action-btn delete-btn">Hapus</button>
                  </div>
                </td>
              </tr>
              <tr v-if="filteredPelanggans.length === 0">
                <td colspan="4">
                  <div class="empty-state">
                    <span style="font-size: 2.5rem;">👤</span>
                    <p class="text-muted">{{ searchQuery ? 'Tidak ada hasil pencarian.' : 'Belum ada data pelanggan.' }}</p>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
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
.page-subtitle {
  font-size: 0.875rem;
  color: var(--text-muted);
  margin: 0;
}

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
.form-card-title {
  font-size: 1rem;
  font-weight: 600;
  margin: 0 0 0.1rem;
}
.form-card-sub { font-size: 0.8rem; color: var(--text-muted); margin: 0; }
.form-body { padding: 1.5rem; }
.form-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
  margin-top: 1.25rem;
  padding-top: 1.25rem;
  border-top: 1px solid var(--border-color);
}

.required { color: #ef4444; margin-left: 2px; }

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
.search-box {
  position: relative;
  flex: 1;
  max-width: 320px;
}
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
  transition: var(--transition);
  font-family: inherit;
}
.search-input:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.15);
  background: var(--bg-surface);
}
.table-meta { font-size: 0.825rem; white-space: nowrap; }

/* Avatar */
.avatar {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  color: white;
  font-size: 0.875rem;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

/* Action Buttons */
.action-btn {
  padding: 0.3rem 0.85rem;
  font-size: 0.8rem;
  font-weight: 500;
  border-radius: 6px;
  border: 1px solid transparent;
  cursor: pointer;
  transition: var(--transition);
  font-family: inherit;
}
.edit-btn {
  background: rgba(99, 102, 241, 0.08);
  color: var(--primary-color);
  border-color: rgba(99, 102, 241, 0.2);
}
.edit-btn:hover { background: rgba(99, 102, 241, 0.18); }
.delete-btn {
  background: rgba(239, 68, 68, 0.08);
  color: #ef4444;
  border-color: rgba(239, 68, 68, 0.2);
}
.delete-btn:hover { background: rgba(239, 68, 68, 0.18); }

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
  width: 32px;
  height: 32px;
  border: 3px solid var(--border-color);
  border-top-color: var(--primary-color);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

/* Slide transition */
.slide-down-enter-active, .slide-down-leave-active {
  transition: all 0.3s ease;
}
.slide-down-enter-from, .slide-down-leave-to {
  opacity: 0;
  transform: translateY(-12px);
}
</style>
