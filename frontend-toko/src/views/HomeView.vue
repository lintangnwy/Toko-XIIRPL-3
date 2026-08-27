<script setup>
import { ref, onMounted, nextTick } from 'vue'
import { RouterLink } from 'vue-router'
import PublicLayout from '../components/PublicLayout.vue'
import api from '../utils/api'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

const produks    = ref([])
const loading    = ref(true)

// template refs for GSAP
const heroRef    = ref(null)
const cardsRef   = ref(null)

onMounted(async () => {
  // --- Hero entrance ---
  if (heroRef.value) {
    const kids = heroRef.value.children
    gsap.from(kids, {
      y: 24,
      opacity: 0,
      duration: 0.6,
      ease: 'power3.out',
      stagger: 0.1,
    })
  }

  // --- Fetch data ---
  try {
    const res = await api.get('/public/produk')
    produks.value = (res.data.data.data || []).slice(0, 4)
  } catch (e) {
    console.error(e)
  } finally {
    loading.value = false
  }

  // --- Cards entrance after render ---
  await nextTick()
  if (cardsRef.value) {
    gsap.from(cardsRef.value.children, {
      scrollTrigger: { trigger: cardsRef.value, start: 'top 88%' },
      y: 20,
      opacity: 0,
      duration: 0.45,
      ease: 'power2.out',
      stagger: 0.08,
    })
  }
})
</script>

<template>
  <PublicLayout>

    <!-- Hero -->
    <section class="hero">
      <div class="hero-inner" ref="heroRef">
        <span class="hero-eyebrow">Toko Sederhana — XII RPL 3</span>
        <h1 class="hero-heading">
          Produk berkualitas,<br>harga terjangkau
        </h1>
        <p class="hero-sub">
          Temukan berbagai produk pilihan untuk kebutuhan sehari-hari. Belanja mudah dan cepat.
        </p>
        <div class="hero-actions">
          <RouterLink to="/produk" class="btn-cta">
            Lihat Katalog
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
          </RouterLink>
        </div>
      </div>
    </section>

    <!-- Products -->
    <section class="section">
      <div class="section-inner">
        <div class="section-head">
          <div>
            <h2 class="section-title">Produk Terbaru</h2>
            <p class="section-sub">Pilihan produk yang baru ditambahkan</p>
          </div>
          <RouterLink to="/produk" class="see-all">
            Lihat semua
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
          </RouterLink>
        </div>

        <!-- Skeleton -->
        <div v-if="loading" class="cards-grid">
          <div class="skel" v-for="n in 4" :key="n"></div>
        </div>

        <!-- Cards -->
        <div v-else class="cards-grid" ref="cardsRef">
          <RouterLink
            v-for="p in produks"
            :key="p.id"
            :to="`/detail-produk/${p.id}`"
            class="prod-card"
          >
            <div class="prod-img">
              <svg width="36" height="36" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" style="color:var(--text-3)"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
            </div>
            <div class="prod-body">
              <p class="prod-cat">{{ p.kategori?.nama_kategori || 'Produk' }}</p>
              <h3 class="prod-name">{{ p.nama_barang }}</h3>
              <p class="prod-price">Rp&nbsp;{{ p.harga_barang.toLocaleString('id-ID') }}</p>
            </div>
          </RouterLink>
        </div>
      </div>
    </section>

  </PublicLayout>
</template>

<style scoped>
/* Hero */
.hero {
  border-bottom: 1px solid var(--border);
  background: var(--surface);
  padding: 5rem 1.5rem 4.5rem;
}
.hero-inner {
  max-width: 640px;
  margin: 0 auto;
  text-align: center;
}
.hero-eyebrow {
  display: inline-block;
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--primary);
  background: var(--primary-light);
  border: 1px solid var(--primary-border);
  border-radius: 999px;
  padding: 0.25rem 0.875rem;
  margin-bottom: 1.5rem;
}
.hero-heading {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: -0.02em;
  color: var(--text);
  margin-bottom: 1rem;
}
.hero-sub {
  font-size: 1.0625rem;
  color: var(--text-2);
  line-height: 1.65;
  max-width: 460px;
  margin: 0 auto 2rem;
}
.hero-actions { display: flex; justify-content: center; }
.btn-cta {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.625rem 1.25rem;
  background: var(--primary);
  color: #fff;
  border-radius: var(--radius-md);
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none;
  transition: background var(--transition), transform var(--transition);
  border: 1px solid var(--primary);
}
.btn-cta:hover { background: var(--primary-hover); transform: translateY(-1px); }

/* Section */
.section { padding: 4rem 1.5rem; background: var(--bg); }
.section-inner { max-width: 1100px; margin: 0 auto; }
.section-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
  gap: 0.75rem;
}
.section-title { font-size: 1.125rem; font-weight: 700; color: var(--text); margin: 0 0 .15rem; }
.section-sub   { font-size: .8rem; color: var(--text-2); margin: 0; }
.see-all {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--primary);
  text-decoration: none;
}
.see-all:hover { text-decoration: underline; }

/* Cards grid */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}

/* Product card */
.prod-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  text-decoration: none;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}
.prod-card:hover { box-shadow: var(--shadow-md); transform: translateY(-2px); }
.prod-img {
  height: 150px;
  background: var(--surface-2);
  border-bottom: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: center;
}
.prod-body { padding: 1rem; }
.prod-cat   { font-size: 0.7rem; font-weight: 600; text-transform: uppercase; letter-spacing: .05em; color: var(--text-3); margin: 0 0 .35rem; }
.prod-name  { font-size: .9rem; font-weight: 600; color: var(--text); margin: 0 0 .5rem; line-height: 1.35; }
.prod-price { font-size: .95rem; font-weight: 700; color: var(--primary); margin: 0; }

/* Skeleton */
.skel {
  height: 220px;
  background: var(--surface-2);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  animation: pulse 1.4s ease-in-out infinite;
}
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.45} }

/* Responsive */
@media (max-width: 900px) { .cards-grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 480px) {
  .cards-grid { grid-template-columns: 1fr; }
  .hero { padding: 3rem 1.25rem 2.5rem; }
}
</style>
