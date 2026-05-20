<template>
  <header class="nav" :class="{ scrolled: isScrolled }">
    <div class="container nav-inner">
      <div class="brand">
        <span class="brand-icon">🎯</span>
        <span class="brand-name">位智培训</span>
      </div>
      <nav class="links">
        <a href="#products">产品</a>
        <a href="#features">优势</a>
        <a href="#contact">联系我们</a>
      </nav>
      <a href="#contact" class="nav-cta">立即咨询</a>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
const isScrolled = ref(false)
function onScroll() { isScrolled.value = window.scrollY > 40 }
onMounted(() => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  transition: background 0.3s, box-shadow 0.3s;
  background: transparent;
}

.nav.scrolled {
  background: var(--navy-dark);
  box-shadow: 0 2px 20px rgba(0,0,0,0.25);
}

.nav-inner {
  display: flex;
  align-items: center;
  height: 68px;
  gap: 40px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-right: auto;
}

.brand-icon { font-size: 22px; }

.brand-name {
  font-size: 18px;
  font-weight: 700;
  color: var(--white);
  letter-spacing: 0.02em;
}

.links {
  display: flex;
  gap: 32px;
}

.links a {
  color: rgba(255,255,255,0.82);
  font-size: 15px;
  font-weight: 500;
  transition: color 0.2s;
}

.links a:hover { color: var(--white); }

.nav-cta {
  background: var(--accent);
  color: var(--white);
  padding: 9px 22px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  transition: background 0.2s;
  white-space: nowrap;
}

.nav-cta:hover { background: var(--accent-light); }

@media (max-width: 640px) {
  .links { display: none; }
}
</style>
