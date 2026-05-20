<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">联系我们</p>
        <h2 class="section-title">一对一咨询，找到适合你的方案</h2>
      </div>
      <div class="contact-inner">
        <!-- 微信二维码 -->
        <div class="wechat-panel">
          <div class="qr-wrap">
            <!-- TODO: 替换为真实微信二维码图片，接口：GET /api/config/wechat-qrcode -->
            <div class="qr-placeholder">
              <span class="qr-icon">📱</span>
              <p>微信二维码</p>
              <p class="qr-tip">扫码添加顾问微信</p>
            </div>
          </div>
          <div class="wechat-info">
            <h3>扫码咨询</h3>
            <p>添加专属顾问微信，获取产品演示与报价方案</p>
            <ul class="wechat-perks">
              <li>✅ 免费产品演示</li>
              <li>✅ 定制化方案报价</li>
              <li>✅ 7×12 小时响应</li>
            </ul>
          </div>
        </div>

        <div class="divider-vertical">
          <span>或</span>
        </div>

        <!-- 留资表单 -->
        <div class="form-panel">
          <div v-if="!submitted" class="form-wrap">
            <h3 class="form-title">留下联系方式</h3>
            <p class="form-sub">我们会在一个工作日内主动联系您</p>
            <el-form
              ref="formRef"
              :model="form"
              :rules="rules"
              label-position="top"
              @submit.prevent="submitForm"
            >
              <el-form-item label="姓名" prop="name">
                <el-input v-model="form.name" placeholder="请输入您的姓名" size="large" />
              </el-form-item>
              <el-form-item label="手机号" prop="phone">
                <el-input v-model="form.phone" placeholder="请输入手机号" size="large" />
              </el-form-item>
              <el-form-item label="需求描述" prop="message">
                <el-input
                  v-model="form.message"
                  type="textarea"
                  :rows="3"
                  placeholder="简单描述您的需求，例如：机构规模、希望解决的问题..."
                />
              </el-form-item>
              <el-button
                type="primary"
                size="large"
                class="submit-btn"
                :loading="submitting"
                @click="submitForm"
              >
                提交咨询
              </el-button>
            </el-form>
          </div>

          <div v-else class="success-state">
            <div class="success-icon">✅</div>
            <h3>提交成功！</h3>
            <p>我们会在一个工作日内联系您，请保持手机畅通。</p>
            <button class="reset-btn" @click="resetForm">再次提交</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { ElMessage } from 'element-plus'

const formRef = ref(null)
const submitted = ref(false)
const submitting = ref(false)

const form = reactive({ name: '', phone: '', message: '' })

const rules = {
  name: [{ required: true, message: '请填写姓名', trigger: 'blur' }],
  phone: [
    { required: true, message: '请填写手机号', trigger: 'blur' },
    { pattern: /^1[3-9]\d{9}$/, message: '请填写正确的手机号', trigger: 'blur' }
  ]
}

async function submitForm() {
  if (!formRef.value) return
  await formRef.value.validate(async (valid) => {
    if (!valid) return
    submitting.value = true
    try {
      // TODO: 替换为真实留资接口
      // 接口：POST /api/leads
      // 请求体：{ name, phone, message }
      // 返回：{ code: 0, msg: 'ok' }
      // const res = await fetch('/api/leads', {
      //   method: 'POST',
      //   headers: { 'Content-Type': 'application/json' },
      //   body: JSON.stringify(form)
      // })
      // const json = await res.json()
      // if (json.code !== 0) throw new Error(json.msg)

      await new Promise(r => setTimeout(r, 800)) // 模拟请求延迟
      submitted.value = true
    } catch (e) {
      ElMessage.error('提交失败，请稍后重试')
    } finally {
      submitting.value = false
    }
  })
}

function resetForm() {
  form.name = ''
  form.phone = ''
  form.message = ''
  submitted.value = false
  formRef.value?.resetFields()
}
</script>

<style scoped>
.contact-section {
  padding: 96px 0;
  background: var(--navy-dark);
}

.section-header {
  text-align: center;
  margin-bottom: 60px;
}

.section-label {
  color: var(--accent-light);
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin-bottom: 12px;
}

.section-title {
  font-size: clamp(24px, 3.5vw, 36px);
  font-weight: 800;
  color: var(--white);
  letter-spacing: -0.02em;
}

.contact-inner {
  display: flex;
  gap: 0;
  background: var(--white);
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 24px 80px rgba(0,0,0,0.3);
}

.wechat-panel {
  flex: 1;
  padding: 52px 48px;
  background: var(--gray-50);
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 28px;
}

.qr-wrap {
  width: 180px;
  height: 180px;
}

.qr-placeholder {
  width: 100%;
  height: 100%;
  background: var(--gray-100);
  border: 2px dashed var(--gray-300);
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: var(--gray-500);
  font-size: 13px;
}

.qr-icon { font-size: 32px; }
.qr-tip { font-size: 11px; color: var(--gray-300); }

.wechat-info h3 {
  font-size: 20px;
  font-weight: 700;
  color: var(--navy-dark);
  margin-bottom: 10px;
}

.wechat-info p {
  font-size: 14px;
  color: var(--gray-500);
  line-height: 1.6;
  margin-bottom: 20px;
}

.wechat-perks {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
  text-align: left;
}

.wechat-perks li {
  font-size: 14px;
  color: var(--gray-700);
}

.divider-vertical {
  width: 1px;
  background: var(--gray-100);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.divider-vertical span {
  position: absolute;
  background: var(--white);
  color: var(--gray-300);
  font-size: 13px;
  padding: 8px 4px;
}

.form-panel {
  flex: 1;
  padding: 52px 48px;
}

.form-title {
  font-size: 22px;
  font-weight: 700;
  color: var(--navy-dark);
  margin-bottom: 8px;
}

.form-sub {
  font-size: 14px;
  color: var(--gray-500);
  margin-bottom: 28px;
}

.submit-btn {
  width: 100%;
  background: var(--navy) !important;
  border-color: var(--navy) !important;
  font-size: 15px;
  font-weight: 600;
  margin-top: 8px;
  height: 48px;
}

.submit-btn:hover {
  background: var(--accent) !important;
  border-color: var(--accent) !important;
}

.success-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  min-height: 320px;
  text-align: center;
  gap: 16px;
}

.success-icon { font-size: 52px; }

.success-state h3 {
  font-size: 22px;
  font-weight: 700;
  color: var(--navy-dark);
}

.success-state p {
  font-size: 14px;
  color: var(--gray-500);
  line-height: 1.6;
}

.reset-btn {
  margin-top: 8px;
  background: none;
  border: 1px solid var(--gray-300);
  color: var(--gray-500);
  padding: 8px 20px;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
  transition: border-color 0.2s, color 0.2s;
}

.reset-btn:hover { border-color: var(--accent); color: var(--accent); }

@media (max-width: 840px) {
  .contact-inner { flex-direction: column; }
  .divider-vertical { width: 100%; height: 1px; flex-direction: row; }
  .divider-vertical span { padding: 4px 8px; }
  .wechat-panel, .form-panel { padding: 40px 28px; }
}
</style>
