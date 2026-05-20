<template>
  <section id="products" class="products-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">产品列表</p>
        <h2 class="section-title">专业工具，开箱即用</h2>
        <p class="section-sub">每款工具都经过培训机构实际场景验证，快速上手，立竿见影</p>
      </div>
      <div class="products-grid">
        <div
          v-for="product in products"
          :key="product.id"
          class="product-card"
        >
          <div class="card-icon">{{ product.icon }}</div>
          <div class="card-badge" v-if="product.badge">{{ product.badge }}</div>
          <h3 class="card-name">{{ product.name }}</h3>
          <p class="card-desc">{{ product.desc }}</p>
          <div class="card-footer">
            <div class="card-price">
              <span class="price-label">起售价</span>
              <span class="price-value">¥{{ product.price }}</span>
            </div>
            <a href="#contact" class="card-btn">了解详情</a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// TODO: 替换为真实 API 接口
// 接口示例：GET /api/products
// 返回格式：{ code: 0, data: [ { id, name, desc, price, icon, badge } ] }
const products = ref([
  {
    id: 1,
    icon: '📊',
    name: '学员数据管理系统',
    desc: '一站式管理学员档案、报名记录、出勤数据，支持多维度查询与导出报表。',
    price: '2,980',
    badge: '热销'
  },
  {
    id: 2,
    icon: '📅',
    name: '排课智能助手',
    desc: '根据教师、教室、学员可用时间自动生成最优课表，冲突检测一键解决。',
    price: '1,980',
    badge: null
  },
  {
    id: 3,
    icon: '💬',
    name: '招生跟进 CRM',
    desc: '线索分配、跟进记录、转化漏斗全程可视，让招生顾问效率翻倍。',
    price: '3,480',
    badge: '新品'
  },
  {
    id: 4,
    icon: '📝',
    name: '在线考试平台',
    desc: '题库管理、在线组卷、自动阅卷、成绩分析，支持 PC 与移动端作答。',
    price: '4,980',
    badge: null
  },
  {
    id: 5,
    icon: '📢',
    name: '家校沟通工具',
    desc: '课程通知、作业提醒、成绩反馈一键群发，家长满意度显著提升。',
    price: '1,480',
    badge: null
  },
  {
    id: 6,
    icon: '📈',
    name: '经营数据看板',
    desc: '收入、学员、课时多维数据实时可视，帮助管理者快速做出经营决策。',
    price: '2,480',
    badge: null
  }
])

onMounted(async () => {
  // TODO: 取消注释以替换为真实 API
  // try {
  //   const res = await fetch('/api/products')
  //   const json = await res.json()
  //   if (json.code === 0) products.value = json.data
  // } catch (e) {
  //   console.error('加载产品失败', e)
  // }
})
</script>

<style scoped>
.products-section {
  padding: 96px 0;
  background: var(--gray-50);
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-label {
  color: var(--accent);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 12px;
}

.section-title {
  font-size: clamp(28px, 4vw, 40px);
  font-weight: 800;
  color: var(--navy-dark);
  letter-spacing: -0.02em;
  margin-bottom: 14px;
}

.section-sub {
  font-size: 16px;
  color: var(--gray-500);
  max-width: 480px;
  margin: 0 auto;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.product-card {
  background: var(--white);
  border-radius: 14px;
  padding: 32px 28px;
  box-shadow: var(--shadow);
  position: relative;
  transition: box-shadow 0.25s, transform 0.25s;
  display: flex;
  flex-direction: column;
}

.product-card:hover {
  box-shadow: var(--shadow-hover);
  transform: translateY(-4px);
}

.card-icon {
  font-size: 36px;
  margin-bottom: 16px;
}

.card-badge {
  position: absolute;
  top: 20px;
  right: 20px;
  background: var(--accent);
  color: var(--white);
  font-size: 11px;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 100px;
}

.card-name {
  font-size: 17px;
  font-weight: 700;
  color: var(--navy-dark);
  margin-bottom: 10px;
  line-height: 1.4;
}

.card-desc {
  font-size: 14px;
  color: var(--gray-500);
  line-height: 1.65;
  flex: 1;
  margin-bottom: 24px;
}

.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 20px;
  border-top: 1px solid var(--gray-100);
}

.card-price {
  display: flex;
  flex-direction: column;
}

.price-label {
  font-size: 11px;
  color: var(--gray-500);
}

.price-value {
  font-size: 18px;
  font-weight: 700;
  color: var(--navy);
}

.card-btn {
  background: var(--navy);
  color: var(--white);
  font-size: 13px;
  font-weight: 600;
  padding: 8px 18px;
  border-radius: 6px;
  transition: background 0.2s;
  white-space: nowrap;
}

.card-btn:hover { background: var(--accent); }

@media (max-width: 900px) {
  .products-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 560px) {
  .products-grid { grid-template-columns: 1fr; }
}
</style>
