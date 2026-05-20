<template>
  <footer class="footer">
    <div class="container footer-inner">
      <div class="footer-brand">
        <span class="brand-icon">🎯</span>
        <span class="brand-name">位智培训</span>
      </div>
      <p class="footer-copy">© {{ year }} 位智培训工具. 保留所有权利.</p>
      <div class="footer-links">
        <a href="#products">产品</a>
        <a href="#features">优势</a>
        <a href="#contact">联系我们</a>
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  background: var(--navy-dark);
  border-top: 1px solid rgba(255,255,255,0.08);
  padding: 32px 0;
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}

.footer-brand {
  display: flex;
  align-items: center;
  gap: 8px;
}

.brand-icon { font-size: 18px; }

.brand-name {
  font-size: 16px;
  font-weight: 700;
  color: var(--white);
}

.footer-copy {
  font-size: 13px;
  color: rgba(255,255,255,0.35);
}

.footer-links {
  display: flex;
  gap: 24px;
}

.footer-links a {
  font-size: 13px;
  color: rgba(255,255,255,0.5);
  transition: color 0.2s;
}

.footer-links a:hover { color: var(--white); }
</style>
