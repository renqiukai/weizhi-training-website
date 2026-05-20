<template>
  <section id="features" class="features-section">
    <div class="container">
      <div class="features-inner">
        <div class="features-left">
          <p class="section-label">为什么选择我们</p>
          <h2 class="features-title">专注培训行业<br>十年深耕</h2>
          <p class="features-desc">
            我们深刻理解培训机构的运营痛点，每一款工具都是从实际场景中提炼而来，而非凭空设计。
          </p>
          <a href="#contact" class="features-cta">与我们交流</a>
        </div>
        <div class="features-right">
          <div v-for="feat in features" :key="feat.title" class="feat-item">
            <div class="feat-icon">{{ feat.icon }}</div>
            <div>
              <h3 class="feat-title">{{ feat.title }}</h3>
              <p class="feat-desc">{{ feat.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const features = [
  {
    icon: '⚡',
    title: '快速部署，当天上线',
    desc: '标准化交付流程，平均配置时间不超过 2 小时，无需专业 IT 人员。'
  },
  {
    icon: '🔒',
    title: '数据安全，本地存储',
    desc: '支持私有化部署，学员数据完全在机构自己的服务器上，不经过第三方。'
  },
  {
    icon: '🔗',
    title: '与小程序无缝打通',
    desc: '配套微信小程序，学员端、管理端数据实时同步，移动办公随时随地。'
  },
  {
    icon: '🎓',
    title: '全程培训与支持',
    desc: '购买即享专属对接顾问，一对一上手培训，使用期间随时响应。'
  }
]
</script>

<style scoped>
.features-section {
  padding: 96px 0;
  background: var(--white);
}

.features-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.section-label {
  color: var(--accent);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 16px;
}

.features-title {
  font-size: clamp(28px, 3.5vw, 40px);
  font-weight: 800;
  color: var(--navy-dark);
  letter-spacing: -0.02em;
  line-height: 1.2;
  margin-bottom: 20px;
}

.features-desc {
  font-size: 16px;
  color: var(--gray-500);
  line-height: 1.75;
  margin-bottom: 36px;
}

.features-cta {
  display: inline-block;
  background: var(--navy);
  color: var(--white);
  padding: 13px 28px;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  transition: background 0.2s;
}

.features-cta:hover { background: var(--accent); }

.features-right {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.feat-item {
  display: flex;
  gap: 20px;
  align-items: flex-start;
}

.feat-icon {
  font-size: 28px;
  flex-shrink: 0;
  width: 52px;
  height: 52px;
  background: var(--gray-50);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.feat-title {
  font-size: 16px;
  font-weight: 700;
  color: var(--navy-dark);
  margin-bottom: 6px;
}

.feat-desc {
  font-size: 14px;
  color: var(--gray-500);
  line-height: 1.65;
}

@media (max-width: 840px) {
  .features-inner { grid-template-columns: 1fr; gap: 48px; }
}
</style>
