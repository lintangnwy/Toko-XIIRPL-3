<script setup>
import { ref, onMounted, computed } from 'vue'
import AdminLayout from '../components/AdminLayout.vue'
import api from '../utils/api.js'

const pelanggans  = ref([])
const loading     = ref(true)
const saving      = ref(false)
const search      = ref('')
const showForm    = ref(false)
const isEdit      = ref(false)
const form        = ref({ id_pelanggan: null, nama_pelanggan: '', alamat: '' })

const filtered = computed(() => {
  const q = search.value.trim().toLowerCase()
  return q
    ? pelanggans.value.filter(p =>
        p.nama_pelanggan.toLowerCase().includes(q) ||
        p.alamat.toLowerCase().includes(q)
      )
    : pelanggans.value
})

async function load() {
  loading.value = true
  try { pelanggans.value = (await api.get('/pelanggan')).data.data }
  catch (e) { console.error(e) }
  finally { loading.value = false }
}

onMounted(load)

function openAdd() {
  isEdit.value = false
  form.value = { id_pelanggan: null, nama_pelanggan: '', alamat: '' }
  showForm.value = true
}

function openEdit(p) {
  isEdit.value = true
  form.value = { ...p }
  showForm.value = true
}

async function save() {
  saving.value = true
  try {
    if (isEdit.value) await api.put(`/pelanggan/${form.value.id_pelanggan}`, form.value)
    else              await api.post('/pelanggan', form.value)
    showForm.value = false
    load()
  } catch (e) {
    alert(e.response?.data?.message || 'Gagal menyimpan')
  } finally {
    saving.value = false
  }
}

async function remove(id) {
  if (!confirm('Hapus pelanggan ini?')) return
  try { await api.delete(`/pelanggan/${id}`); load() }
  catch (e) { alert(e.response?.data?.message || 'Gagal menghapus') }
}

const initials = (n) => n?.charAt(0).toUpperCase() ?? '?'
</script>

<template>
  <AdminLayout>
    <div class="fade-in">

      <!-- Header -->
      <div class="page-head">
        <div>
          <h2 class="page-title">Pelanggan</h2>
          <p class="page-desc">{{ pelanggans.length }} pelanggan terdaftar</p>
        </div>
        <button v-if="!showForm" @click="openAdd" class="btn btn-primary">
          Tambah Pelanggan
        </button>
      </div>

      <!-- Form -->
      <transition name="drop">
        <div v-if="showForm" class="card form-card">
          <div class="card-head">
            <span class="card-label">{{ isEdit ? 'Edit Pelanggan' : 'Pelanggan Baru' }}</span>
            <button class="icon-btn" @click="showForm = false" title="Tutup">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
            </button>
          </div>
          <form @submit.prevent="save" class="card-body">
            <div class="grid grid-cols-2">
              <div class="form-group">
                <label class="form-label">Nama Pelanggan</label>
                <input v-model="form.nama_pelanggan" class="form-control" placeholder="Nama lengkap" required autofocus>
              </div>
              <div class="form-group">
                <label class="form-label">Alamat</label>
                <input v-model="form.alamat" class="form-control" placeholder="Alamat lengkap" required>
              </div>
            </div>
            <div class="form-foot">
              <button type="button" @click="showForm = false" class="btn btn-secondary">Batal</button>
              <button type="submit" class="btn btn-primary" :disabled="saving">
                {{ saving ? 'Menyimpan...' : (isEdit ? 'Simpan' : 'Tambah') }}
              </button>
            </div>
          </form>
        </div>
      </transition>

      <!-- Table card -->
      <div class="card">
        <div class="card-toolbar">
          <div class="search-wrap">
            <svg class="search-ic" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input v-model="search" class="search-inp" placeholder="Cari nama atau alamat…">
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
                <th>Nama</th>
                <th>Alamat</th>
                <th style="width:140px; text-align:right">Aksi</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(p, i) in filtered" :key="p.id_pelanggan">
                <td class="row-no">{{ i + 1 }}</td>
                <td>
                  <div class="d-flex align-center gap-3">
                    <div class="avatar">{{ initials(p.nama_pelanggan) }}</div>
                    <span class="row-name">{{ p.nama_pelanggan }}</span>
                  </div>
                </td>
                <td class="row-sub">{{ p.alamat }}</td>
                <td>
                  <div class="d-flex gap-2" style="justify-content:flex-end">
                    <button @click="openEdit(p)" class="tbl-btn">Edit</button>
                    <button @click="remove(p.id_pelanggan)" class="tbl-btn tbl-btn-danger">Hapus</button>
                  </div>
                </td>
              </tr>
              <tr v-if="!filtered.length">
                <td colspan="4">
                  <div class="empty">
                    <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" style="color:var(--text-3)"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/></svg>
                    <span>{{ search ? 'Tidak ditemukan.' : 'Belum ada pelanggan.' }}</span>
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
/* page */
.page-head { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:1.5rem; }
.page-title { font-size:1.25rem; font-weight:700; color:var(--text); margin:0 0 .15rem; }
.page-desc  { font-size:.8125rem; color:var(--text-2); margin:0; }

/* card */
.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-xs);
  overflow: hidden;
  margin-bottom: 1.25rem;
}
.form-card { margin-bottom: 1.25rem; }
.card-head {
  display: flex; align-items: center; justify-content: space-between;
  padding: .875rem 1.25rem;
  border-bottom: 1px solid var(--border);
  background: var(--surface-2);
}
.card-label { font-size:.875rem; font-weight:600; color:var(--text); }
.card-body  { padding: 1.25rem; }

.icon-btn {
  width:28px; height:28px; border-radius:var(--radius-md);
  display:flex; align-items:center; justify-content:center;
  background:transparent; border:1px solid var(--border);
  color:var(--text-2); transition:background var(--transition);
}
.icon-btn:hover { background:var(--surface-2); }

.form-foot {
  display:flex; gap:.5rem; justify-content:flex-end;
  padding-top:1rem; margin-top:.25rem;
  border-top:1px solid var(--border);
}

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

/* table rows */
.row-no   { font-size:.8rem; color:var(--text-3); }
.row-name { font-weight:600; font-size:.9rem; }
.row-sub  { font-size:.875rem; color:var(--text-2); }

/* avatar */
.avatar {
  width:30px; height:30px; border-radius:var(--radius-md);
  background:var(--primary-light); color:var(--primary);
  font-size:.75rem; font-weight:700;
  display:flex; align-items:center; justify-content:center;
  flex-shrink:0;
}

/* table buttons */
.tbl-btn {
  padding:.25rem .625rem; font-size:.78rem; font-weight:500;
  border-radius:var(--radius-sm); border:1px solid var(--border-2);
  background:var(--surface); color:var(--text-2);
  transition:background var(--transition), border-color var(--transition);
  font-family:inherit;
}
.tbl-btn:hover { background:var(--surface-2); border-color:var(--border-2); color:var(--text); }
.tbl-btn-danger { border-color:var(--danger-border); color:var(--danger); background:var(--danger-light); }
.tbl-btn-danger:hover { background:#fee2e2; }

/* empty + spinner */
.empty { display:flex; flex-direction:column; align-items:center; gap:.5rem; padding:2.5rem 1rem; color:var(--text-3); font-size:.875rem; }
.spinner { width:24px; height:24px; border:2px solid var(--border); border-top-color:var(--primary); border-radius:50%; animation:spin .7s linear infinite; }
@keyframes spin { to { transform:rotate(360deg); } }

/* transition */
.drop-enter-active, .drop-leave-active { transition: all .22s ease; }
.drop-enter-from, .drop-leave-to { opacity:0; transform:translateY(-8px); }
</style>
