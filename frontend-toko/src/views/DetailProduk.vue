<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, RouterLink } from 'vue-router'
import PublicLayout from '../components/PublicLayout.vue'
import api from '../utils/api'
import { gsap } from 'gsap'

const route   = useRoute()
const produk  = ref(null)
const loading = ref(true)
const error   = ref('')

onMounted(async () => {
  try {
    const res = await api.get(`/public/produk/${route.params.id}`)
    produk.value = res.data.data
  } catch (e) {
    error.value = e.response?.status === 404
      ? 'Produk tidak ditemukan.'
      : 'Gagal memuat produk.'
  } finally {
    loading.value = false
    if (produk.value) {
      gsap.from('.detail-img',  { x: -24, opacity: 0, duration: 0.55, ease: 'power2.out' })
      gsap.from('.detail-info', { x:  24, opacity: 0, duration: 0.55, ease: 'power2.out', delay: 0.08 })
    }
  }
})

const rupiah = (n) => 'Rp\u00a0' + Number(n).toLocaleString('id-ID')
</script>

<template>
  <PublicLayout>
    <div class="page-wrap">

      <!-- Back link -->
      <div class="back-bar">
        <div class="back-inner">
          <RouterLink to="/produk" class="back-link">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></svg>
            Kembali ke Katalog
          </RouterLink>
        </div>
      </div>

      <!-- Loading -->
      <div v-if="loading" class="center-state">
        <div class="spinner"></div>
        <span>Memuat produk…</span>
      </div>

      <!-- Error -->
      <div v-else-if="error" class="center-state">
        <svg width="36" height="36" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" style="color:var(--danger)"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
        <p>{{ error }}</p>
        <RouterLink to="/produk" class="btn-back-link">Kembali ke katalog</RouterLink>
      </div>

      <!-- Content -->
      <div v-else-if="produk" class="detail-layout">
        <!-- Image panel -->
        <div class="detail-img">
          <svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" stroke-linecap="round" style="color:var(--text-3)"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
        </div>

        <!-- Info panel -->
        <div class="detail-info">
          <div class="info-tags">
            <span class="tag-cat">{{ produk.kategori?.nama_kategori || 'Produk' }}</span>
            <span class="tag-stock" :class="{ out: produk.stok === 0 }">
              {{ produk.stok === 0 ? 'Stok habis' : `Stok tersedia: ${produk.stok}` }}
            </span>
          </div>

          <h1 class="info-title">{{ produk.nama_barang }}</h1>
          <p class="info-price">{{ rupiah(produk.harga_barang) }}</p>

          <div class="info-sep"></div>

          <div class="info-desc-block">
            <h3 class="desc-label">Deskripsi</h3>
            <p class="desc-text">{{ produk.deskripsi || 'Tidak ada deskripsi untuk produk ini.' }}</p>
          </div>

          <button
            class="btn-buy"
            :class="{ disabled: produk.stok === 0 }"
            :disabled="produk.stok === 0"
          >
            {{ produk.stok === 0 ? 'Stok Habis' : 'Tambah ke Keranjang' }}
          </button>
        </div>
      </div>

    </div>
  </PublicLayout>
</template>

<style scoped>
.page-wrap { min-height: 60vh; }

/* Back bar */
.back-bar {
  border-bottom: 1px solid var(--border);
  background: var(--surface);
  padding: .75rem 1.5rem;
}
.back-inner { max-width: 1100px; margin: 0 auto; }
.back-link {
  display: inline-flex;
  align-items: center;
  gap: .375rem;
  font-size: .8125rem;
  font-weight: 500;
  color: var(--text-2);
  text-decoration: none;
  transition: color var(--transition);
}
.back-link:hover { color: var(--primary); }

/* States */
.center-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: .75rem;
  padding: 6rem 1.5rem;
  color: var(--text-3);
  font-size: .875rem;
  text-align: center;
}
.btn-back-link {
  padding: .375rem .875rem;
  font-size: .8125rem;
  font-weight: 500;
  border-radius: var(--radius-md);
  border: 1px solid var(--border-2);
  background: var(--surface);
  color: var(--text-2);
  cursor: pointer;
  text-decoration: none;
  transition: background var(--transition);
  display: inline-block;
}
.btn-back-link:hover { background: var(--surface-2); }

/* Detail layout */
.detail-layout {
  max-width: 1100px;
  margin: 0 auto;
  padding: 2.5rem 1.5rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: start;
}

/* Image panel */
.detail-img {
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: var(--radius-xl);
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Info panel */
.detail-info { display: flex; flex-direction: column; gap: 0; }

.info-tags {
  display: flex;
  gap: .5rem;
  flex-wrap: wrap;
  margin-bottom: 1rem;
}
.tag-cat {
  font-size: .72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: .06em;
  color: var(--primary);
  background: var(--primary-light);
  border: 1px solid var(--primary-border);
  padding: .2rem .625rem;
  border-radius: 999px;
}
.tag-stock {
  font-size: .72rem;
  font-weight: 500;
  color: var(--success);
  background: var(--success-light);
  border: 1px solid var(--success-border);
  padding: .2rem .625rem;
  border-radius: 999px;
}
.tag-stock.out {
  color: var(--danger);
  background: var(--danger-light);
  border-color: var(--danger-border);
}

.info-title {
  font-size: clamp(1.375rem, 3vw, 1.875rem);
  font-weight: 800;
  letter-spacing: -.02em;
  color: var(--text);
  line-height: 1.2;
  margin-bottom: .75rem;
}

.info-price {
  font-size: 1.625rem;
  font-weight: 800;
  color: var(--primary);
  margin-bottom: 1.5rem;
}

.info-sep {
  height: 1px;
  background: var(--border);
  margin-bottom: 1.5rem;
}

.info-desc-block { margin-bottom: 2rem; }
.desc-label { font-size: .8125rem; font-weight: 600; color: var(--text-2); margin-bottom: .5rem; text-transform: uppercase; letter-spacing: .05em; }
.desc-text  { font-size: .9375rem; color: var(--text-2); line-height: 1.65; white-space: pre-line; margin: 0; }

.btn-buy {
  width: 100%;
  padding: .75rem 1.5rem;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: var(--radius-md);
  font-size: .9375rem;
  font-weight: 600;
  cursor: pointer;
  font-family: inherit;
  transition: background var(--transition), transform var(--transition);
}
.btn-buy:hover:not(.disabled) { background: var(--primary-hover); transform: translateY(-1px); }
.btn-buy.disabled { opacity: .5; cursor: not-allowed; }

/* Spinner */
.spinner {
  width: 28px; height: 28px;
  border: 2.5px solid var(--border);
  border-top-color: var(--primary);
  border-radius: 50%;
  animation: spin .7s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

/* Responsive */
@media (max-width: 768px) {
  .detail-layout {
    grid-template-columns: 1fr;
    gap: 1.5rem;
    padding: 1.5rem 1.25rem;
  }
  .detail-img { aspect-ratio: 4/3; }
}
</style>
