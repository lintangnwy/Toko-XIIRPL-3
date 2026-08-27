<script setup>
import { ref, onMounted, watch, nextTick } from 'vue'
import { RouterLink } from 'vue-router'
import PublicLayout from '../components/PublicLayout.vue'
import api from '../utils/api'
import { gsap } from 'gsap'

const produks  = ref([])
const loading  = ref(true)
const search   = ref('')
const gridRef  = ref(null)
let   debounce = null

async function fetchProduk() {
  loading.value = true
  try {
    const url = search.value.trim()
      ? `/public/search?keyword=${encodeURIComponent(search.value.trim())}`
      : `/public/produk`
    const res = await api.get(url)
    produks.value = res.data.data.data || []
  } catch (e) {
    console.error(e)
    produks.value = []
  } finally {
    loading.value = false
    // Animate cards after DOM update
    await nextTick()
    if (gridRef.value && gridRef.value.children.length) {
      gsap.from(gridRef.value.children, {
        y: 16,
        opacity: 0,
        duration: 0.35,
        ease: 'power2.out',
        stagger: 0.05,
        clearProps: 'all',   // <-- penting: bersihkan inline style setelah animasi
      })
    }
  }
}

watch(search, () => {
  clearTimeout(debounce)
  debounce = setTimeout(fetchProduk, 350)
})

onMounted(fetchProduk)
</script>

<template>
  <PublicLayout>
    <div class="page-wrap">

      <!-- Header bar -->
      <div class="page-header">
        <div class="page-header-inner">
          <div>
            <h1 class="page-title">Katalog Produk</h1>
            <p class="page-sub">{{ loading ? 'Memuat…' : `${produks.length} produk tersedia` }}</p>
          </div>
          <div class="search-box">
            <svg class="search-ic" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
            <input v-model="search" class="search-inp" type="text" placeholder="Cari produk…">
            <button v-if="search" @click="search = ''" class="search-clear">
              <svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
            </button>
          </div>
        </div>
      </div>

      <!-- Content -->
      <div class="content-area">

        <!-- Skeleton -->
        <div v-if="loading" class="grid">
          <div class="skel" v-for="n in 8" :key="n"></div>
        </div>

        <!-- Empty -->
        <div v-else-if="!produks.length" class="empty-state">
          <svg width="36" height="36" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" style="color:var(--text-3)"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
          <p>{{ search ? `Tidak ada hasil untuk "${search}"` : 'Belum ada produk.' }}</p>
          <button v-if="search" @click="search = ''" class="btn-reset">Hapus pencarian</button>
        </div>

        <!-- Grid -->
        <div v-else class="grid" ref="gridRef">
          <RouterLink
            v-for="p in produks"
            :key="p.id"
            :to="`/detail-produk/${p.id}`"
            class="prod-card"
          >
            <div class="prod-img">
              <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" style="color:var(--text-3)"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
            </div>
            <div class="prod-body">
              <p class="prod-cat">{{ p.kategori?.nama_kategori || 'Umum' }}</p>
              <h3 class="prod-name">{{ p.nama_barang }}</h3>
              <div class="prod-footer">
                <span class="prod-price">Rp&nbsp;{{ p.harga_barang.toLocaleString('id-ID') }}</span>
                <span class="prod-stock" :class="{ out: p.stok === 0 }">
                  {{ p.stok === 0 ? 'Habis' : `${p.stok}` }}
                </span>
              </div>
            </div>
          </RouterLink>
        </div>

      </div>
    </div>
  </PublicLayout>
</template>

<style scoped>
.page-wrap { min-height: 60vh; background: var(--bg); }

/* Header */
.page-header { background: var(--surface); border-bottom: 1px solid var(--border); padding: 1.25rem 1.5rem; }
.page-header-inner {
  max-width: 1100px; margin: 0 auto;
  display: flex; align-items: center; justify-content: space-between; gap: 1rem; flex-wrap: wrap;
}
.page-title { font-size: 1.125rem; font-weight: 700; color: var(--text); margin: 0 0 .1rem; }
.page-sub   { font-size: .8rem; color: var(--text-2); margin: 0; }

/* Search */
.search-box { position: relative; }
.search-ic  { position: absolute; left: .625rem; top: 50%; transform: translateY(-50%); color: var(--text-3); pointer-events: none; }
.search-inp {
  padding: .4375rem 2rem .4375rem 2rem; width: 220px;
  font-size: .8125rem; border: 1px solid var(--border-2); border-radius: var(--radius-md);
  background: var(--surface-2); color: var(--text); font-family: inherit;
  transition: border-color var(--transition), box-shadow var(--transition);
}
.search-inp:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 3px rgba(29,78,216,.1); background: var(--surface); }
.search-inp::placeholder { color: var(--text-3); }
.search-clear {
  position: absolute; right: .5rem; top: 50%; transform: translateY(-50%);
  width: 16px; height: 16px; border-radius: 50%; border: none;
  background: var(--border-2); color: var(--text-2); cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: background var(--transition);
}
.search-clear:hover { background: var(--text-3); color: #fff; }

/* Content */
.content-area { max-width: 1100px; margin: 0 auto; padding: 2rem 1.5rem; }

/* Grid */
.grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1rem; }

/* Card */
.prod-card {
  background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg);
  overflow: hidden; text-decoration: none; display: flex; flex-direction: column;
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}
.prod-card:hover { box-shadow: var(--shadow-md); transform: translateY(-2px); }
.prod-img {
  height: 150px; background: var(--surface-2); border-bottom: 1px solid var(--border);
  display: flex; align-items: center; justify-content: center;
}
.prod-body  { padding: 1rem; display: flex; flex-direction: column; flex: 1; }
.prod-cat   { font-size: .7rem; font-weight: 600; text-transform: uppercase; letter-spacing: .05em; color: var(--text-3); margin: 0 0 .35rem; }
.prod-name  { font-size: .9rem; font-weight: 600; color: var(--text); margin: 0 0 .75rem; line-height: 1.35; flex: 1; }
.prod-footer{ display: flex; justify-content: space-between; align-items: center; }
.prod-price { font-size: .9rem; font-weight: 700; color: var(--primary); }
.prod-stock {
  font-size: .7rem; font-weight: 500; padding: .1rem .5rem; border-radius: 999px;
  color: var(--success); background: var(--success-light); border: 1px solid var(--success-border);
}
.prod-stock.out { color: var(--danger); background: var(--danger-light); border-color: var(--danger-border); }

/* Skeleton */
.skel {
  height: 220px; background: var(--surface-2); border: 1px solid var(--border);
  border-radius: var(--radius-lg); animation: pulse 1.4s ease-in-out infinite;
}
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.45} }

/* Empty */
.empty-state {
  display: flex; flex-direction: column; align-items: center; gap: .75rem;
  padding: 5rem 1rem; color: var(--text-3); font-size: .875rem; text-align: center;
}
.btn-reset {
  padding: .375rem .875rem; font-size: .8125rem; font-weight: 500;
  border-radius: var(--radius-md); border: 1px solid var(--border-2);
  background: var(--surface); color: var(--text-2); cursor: pointer; font-family: inherit;
}
.btn-reset:hover { background: var(--surface-2); }

/* Responsive */
@media (max-width: 900px) { .grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 480px) { .grid { grid-template-columns: repeat(2, 1fr); gap: .75rem; } }
@media (max-width: 360px) { .grid { grid-template-columns: 1fr; } }
</style>
