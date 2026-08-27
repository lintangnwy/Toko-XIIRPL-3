<script setup>
import { RouterLink, useRouter, useRoute } from 'vue-router'
import { ref, onMounted, onUnmounted } from 'vue'

const router     = useRouter()
const route      = useRoute()
const isLoggedIn = ref(false)
const menuOpen   = ref(false)
const scrolled   = ref(false)

onMounted(() => {
  isLoggedIn.value = !!localStorage.getItem('token')

  const onScroll = () => { scrolled.value = window.scrollY > 20 }
  window.addEventListener('scroll', onScroll, { passive: true })
  onUnmounted(() => window.removeEventListener('scroll', onScroll))
})

const logout = () => {
  localStorage.removeItem('token')
  isLoggedIn.value = false
  menuOpen.value = false
  router.push('/login')
}

const toggleMenu = () => { menuOpen.value = !menuOpen.value }
</script>

<template>
  <div class="site">
    <!-- Navbar -->
    <header class="navbar" :class="{ scrolled }">
      <div class="nav-inner">
        <!-- Brand -->
        <RouterLink to="/" class="brand" @click="menuOpen = false">
          <div class="brand-icon">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
          </div>
          <span class="brand-name">Toko Sederhana</span>
        </RouterLink>

        <!-- Desktop nav -->
        <nav class="nav-links">
          <RouterLink to="/" class="nav-link" :class="{ active: route.path === '/' }">Beranda</RouterLink>
          <RouterLink to="/produk" class="nav-link" :class="{ active: route.path.startsWith('/produk') || route.path.startsWith('/detail') }">Produk</RouterLink>
        </nav>

        <!-- Desktop actions -->
        <div class="nav-actions">
          <template v-if="!isLoggedIn">
            <RouterLink to="/login" class="btn-nav-primary">Login Admin</RouterLink>
          </template>
          <template v-else>
            <RouterLink to="/admin" class="btn-nav-ghost">Dashboard</RouterLink>
            <button @click="logout" class="btn-nav-danger">Logout</button>
          </template>
        </div>

        <!-- Hamburger -->
        <button class="hamburger" @click="toggleMenu" :class="{ open: menuOpen }" aria-label="Menu">
          <span></span><span></span><span></span>
        </button>
      </div>

      <!-- Mobile menu -->
      <transition name="mobile-nav">
        <div v-if="menuOpen" class="mobile-menu">
          <RouterLink to="/" class="mob-link" @click="menuOpen = false">Beranda</RouterLink>
          <RouterLink to="/produk" class="mob-link" @click="menuOpen = false">Produk</RouterLink>
          <div class="mob-sep"></div>
          <template v-if="!isLoggedIn">
            <RouterLink to="/login" class="mob-link mob-primary" @click="menuOpen = false">Login Admin</RouterLink>
          </template>
          <template v-else>
            <RouterLink to="/admin" class="mob-link" @click="menuOpen = false">Dashboard</RouterLink>
            <button @click="logout" class="mob-link mob-danger">Logout</button>
          </template>
        </div>
      </transition>
    </header>

    <!-- Page content -->
    <main class="page-main">
      <slot />
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-inner">
        <div class="footer-brand">
          <div class="brand-icon small">
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
          </div>
          <span class="footer-name">Toko Sederhana</span>
        </div>
        <p class="footer-copy">&copy; 2026 Toko Sederhana &mdash; Kelas XII RPL 3</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* ── Site wrapper ── */
.site {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: var(--bg);
}

/* ── Navbar ── */
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(248, 250, 252, 0.92);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  border-bottom: 1px solid transparent;
  transition: border-color 0.2s ease, background 0.2s ease;
  animation: navIn 0.4s ease forwards;
}
@keyframes navIn {
  from { transform: translateY(-8px); opacity: 0; }
  to   { transform: translateY(0);    opacity: 1; }
}
.navbar.scrolled {
  border-bottom-color: var(--border);
  background: rgba(255, 255, 255, 0.97);
}

.nav-inner {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 1.5rem;
  height: 56px;
  display: flex;
  align-items: center;
  gap: 2rem;
}

/* brand */
.brand {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  text-decoration: none;
  flex-shrink: 0;
}
.brand-icon {
  width: 30px;
  height: 30px;
  background: var(--primary);
  border-radius: 7px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
}
.brand-icon.small { width: 24px; height: 24px; border-radius: 5px; }
.brand-name {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text);
  letter-spacing: -0.01em;
}

/* desktop nav links */
.nav-links {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  flex: 1;
}
.nav-link {
  padding: 0.375rem 0.75rem;
  border-radius: var(--radius-md);
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-2);
  transition: background var(--transition), color var(--transition);
  text-decoration: none;
}
.nav-link:hover { background: var(--surface-2); color: var(--text); }
.nav-link.active { color: var(--primary); background: var(--primary-light); }

/* desktop actions */
.nav-actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-shrink: 0;
}

.btn-nav-primary {
  padding: 0.375rem 0.875rem;
  background: var(--primary);
  color: #fff;
  border-radius: var(--radius-md);
  font-size: 0.8125rem;
  font-weight: 500;
  text-decoration: none;
  transition: background var(--transition);
  border: 1px solid var(--primary);
}
.btn-nav-primary:hover { background: var(--primary-hover); }

.btn-nav-ghost {
  padding: 0.375rem 0.875rem;
  background: transparent;
  color: var(--text-2);
  border: 1px solid var(--border-2);
  border-radius: var(--radius-md);
  font-size: 0.8125rem;
  font-weight: 500;
  text-decoration: none;
  transition: background var(--transition);
}
.btn-nav-ghost:hover { background: var(--surface-2); color: var(--text); }

.btn-nav-danger {
  padding: 0.375rem 0.875rem;
  background: transparent;
  color: var(--danger);
  border: 1px solid var(--danger-border);
  border-radius: var(--radius-md);
  font-size: 0.8125rem;
  font-weight: 500;
  cursor: pointer;
  font-family: inherit;
  transition: background var(--transition);
}
.btn-nav-danger:hover { background: var(--danger-light); }

/* hamburger */
.hamburger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 4px;
  width: 32px;
  height: 32px;
  background: transparent;
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 0;
  cursor: pointer;
  align-items: center;
  margin-left: auto;
}
.hamburger span {
  display: block;
  width: 14px;
  height: 1.5px;
  background: var(--text-2);
  border-radius: 2px;
  transition: all 0.2s ease;
  transform-origin: center;
}
.hamburger.open span:nth-child(1) { transform: translateY(5.5px) rotate(45deg); }
.hamburger.open span:nth-child(2) { opacity: 0; transform: scaleX(0); }
.hamburger.open span:nth-child(3) { transform: translateY(-5.5px) rotate(-45deg); }

/* mobile menu */
.mobile-menu {
  border-top: 1px solid var(--border);
  background: var(--surface);
  padding: 0.5rem 1rem 1rem;
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.mob-link {
  display: block;
  padding: 0.625rem 0.75rem;
  border-radius: var(--radius-md);
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-2);
  text-decoration: none;
  border: none;
  background: transparent;
  cursor: pointer;
  font-family: inherit;
  text-align: left;
  width: 100%;
  transition: background var(--transition), color var(--transition);
}
.mob-link:hover { background: var(--surface-2); color: var(--text); }
.mob-primary { color: var(--primary); background: var(--primary-light); }
.mob-danger  { color: var(--danger); }
.mob-danger:hover { background: var(--danger-light); }
.mob-sep { height: 1px; background: var(--border); margin: 0.375rem 0; }

.mobile-nav-enter-active, .mobile-nav-leave-active { transition: all 0.2s ease; }
.mobile-nav-enter-from, .mobile-nav-leave-to { opacity: 0; transform: translateY(-6px); }

/* ── Main ── */
.page-main {
  flex: 1;
}

/* ── Footer ── */
.footer {
  border-top: 1px solid var(--border);
  background: var(--surface);
  padding: 1.5rem;
}
.footer-inner {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 0.75rem;
}
.footer-brand {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.footer-name { font-size: 0.8125rem; font-weight: 600; color: var(--text); }
.footer-copy { font-size: 0.78rem; color: var(--text-3); margin: 0; }

/* ── Responsive ── */
@media (max-width: 640px) {
  .nav-links, .nav-actions { display: none; }
  .hamburger { display: flex; }
  .footer-inner { justify-content: center; text-align: center; }
}
</style>
