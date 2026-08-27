<script setup>
import AdminLayout from '../components/AdminLayout.vue'
import { ref, onMounted } from 'vue'
import api from '../utils/api.js'

const stats   = ref({ produk: 0, kategori: 0, pelanggan: 0, pesanan: 0 })
const loading = ref(true)

onMounted(async () => {
  try {
    const [rp, rk, rl, rs] = await Promise.all([
      api.get('/produk'),
      api.get('/kategori'),
      api.get('/pelanggan'),
      api.get('/pesanan'),
    ])
    stats.value = {
      produk:    rp.data.data?.length || 0,
      kategori:  rk.data.data?.length || 0,
      pelanggan: rl.data.data?.length || 0,
      pesanan:   rs.data.data?.length || 0,
    }
  } catch (e) {
    console.error(e)
  } finally {
    loading.value = false
  }
})

const cards = [
  { key: 'produk',    label: 'Produk',    to: '/admin/produk',    color: '#2563eb' },
  { key: 'kategori',  label: 'Kategori',  to: '/admin/kategori',  color: '#7c3aed' },
  { key: 'pelanggan', label: 'Pelanggan', to: '/admin/pelanggan', color: '#059669' },
  { key: 'pesanan',   label: 'Pesanan',   to: '/admin/pesanan',   color: '#d97706' },
]
</script>

<template>
  <AdminLayout>
    <div class="fade-in">

      <div class="page-head">
        <div>
          <h2 class="page-title">Dashboard</h2>
          <p class="page-desc">Ringkasan data toko</p>
        </div>
      </div>

      <div v-if="loading" class="empty">
        <div class="spinner"></div>
        <span>Memuat…</span>
      </div>

      <div v-else class="grid grid-cols-4">
        <RouterLink
          v-for="c in cards"
          :key="c.key"
          :to="c.to"
          class="stat-card"
        >
          <div class="stat-dot" :style="{ background: c.color + '1a', color: c.color }">
            <!-- produk -->
            <svg v-if="c.key==='produk'" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
            <!-- kategori -->
            <svg v-else-if="c.key==='kategori'" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"/></svg>
            <!-- pelanggan -->
            <svg v-else-if="c.key==='pelanggan'" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
            <!-- pesanan -->
            <svg v-else-if="c.key==='pesanan'" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><polyline points="9 11 12 14 22 4"/><path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"/></svg>
          </div>
          <div>
            <div class="stat-val">{{ stats[c.key] }}</div>
            <div class="stat-label">{{ c.label }}</div>
          </div>
        </RouterLink>
      </div>

      <div class="welcome-card">
        <p class="welcome-text">Selamat datang di panel admin. Pilih menu di sidebar untuk mengelola data toko.</p>
      </div>

    </div>
  </AdminLayout>
</template>

<style scoped>
.page-head  { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:1.5rem; }
.page-title { font-size:1.25rem; font-weight:700; color:var(--text); margin:0 0 .15rem; }
.page-desc  { font-size:.8125rem; color:var(--text-2); margin:0; }

.stat-card {
  display:flex; align-items:center; gap:1rem;
  padding:1.25rem;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-xs);
  text-decoration:none;
  transition:box-shadow var(--transition), transform var(--transition);
}
.stat-card:hover { box-shadow:var(--shadow-md); transform:translateY(-1px); }

.stat-dot {
  width:42px; height:42px; border-radius:var(--radius-md);
  display:flex; align-items:center; justify-content:center;
  flex-shrink:0;
}

.stat-val   { font-size:1.625rem; font-weight:700; line-height:1.1; color:var(--text); }
.stat-label { font-size:.78rem; font-weight:500; color:var(--text-2); margin-top:.125rem; }

.welcome-card {
  margin-top:1.25rem;
  padding:1.25rem;
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius-lg);
  box-shadow:var(--shadow-xs);
}
.welcome-text { font-size:.875rem; color:var(--text-2); margin:0; }

.empty { display:flex; flex-direction:column; align-items:center; gap:.5rem; padding:2.5rem 1rem; color:var(--text-3); font-size:.875rem; }
.spinner { width:24px; height:24px; border:2px solid var(--border); border-top-color:var(--primary); border-radius:50%; animation:spin .7s linear infinite; }
@keyframes spin { to { transform:rotate(360deg); } }
</style>
