<script setup>
import { ref, computed } from 'vue'

const phone = ref('')
const password = ref('')
const agreeTerms = ref(false)
const loginMode = ref('phone') // 'phone' | 'qrcode'
const showPassword = ref(false)
const isLoading = ref(false)

const passwordVisible = computed({
  get: () => showPassword.value,
  set: (val) => { showPassword.value = val }
})

const phoneValid = computed(() => {
  return /^1[3-9]\d{9}$/.test(phone.value)
})

const canLogin = computed(() => {
  return phone.value.length > 0 && password.value.length >= 6 && agreeTerms.value
})

function handleLogin() {
  if (!canLogin.value) return
  isLoading.value = true
  setTimeout(() => {
    isLoading.value = false
    alert('登录成功！')
  }, 1500)
}

function switchMode(mode) {
  loginMode.value = mode
}
</script>

<template>
  <div class="wechat-login-page">
    <!-- 背景装饰 -->
    <div class="bg-decoration">
      <div class="bg-circle bg-circle-1"></div>
      <div class="bg-circle bg-circle-2"></div>
      <div class="bg-circle bg-circle-3"></div>
    </div>

    <div class="login-container">
      <!-- 头部 Logo -->
      <div class="login-header">
        <div class="logo-wrapper">
          <svg class="wechat-logo" viewBox="0 0 1024 1024" xmlns="http://www.w3.org/2000/svg">
            <path d="M690.1 377.4c5.9 0 11.8 0.2 17.6 0.5-24.4-128.7-158.3-227.1-314.6-227.1C209 150.8 56.9 282.6 56.9 446.6c0 93.3 53.3 170.6 132.7 229.3l-33.2 99.4 115.6-57.8c41.2 8.2 74.2 16.5 115.6 16.5 5.6 0 11.1-0.2 16.6-0.5-3.5-16.7-5.5-34-5.5-51.7 0-168.5 144.8-305 291.4-305zM497 306.7c21.6 0 36 14.4 36 36s-14.4 36-36 36-43.2-14.4-43.2-36 21.6-36 43.2-36zM269 378.7c-21.6 0-43.2-14.4-43.2-36s14.4-36 43.2-36 36 14.4 36 36-14.4 36-36 36z" fill="white"/>
            <path d="M927.8 679.9c0-137.7-131.6-249.7-277.4-249.7-155.1 0-277.4 112-277.4 249.7S495.3 929.6 650.4 929.6c36 0 72-8.2 107.8-16.5l86.4 49.4-24.4-82.4c72-49.4 107.6-120.4 107.6-200.2zM585.2 651c-14.4 0-28.8-14.4-28.8-28.8s14.4-28.8 28.8-28.8 36 14.4 36 28.8-21.6 28.8-36 28.8zM737 651c-14.4 0-28.8-14.4-28.8-28.8s14.4-28.8 28.8-28.8 36 14.4 36 28.8-21.6 28.8-36 28.8z" fill="white"/>
          </svg>
        </div>
        <h1 class="app-title">微信</h1>
        <p class="app-subtitle">一个生活方式</p>
      </div>

      <!-- 登录模式切换 -->
      <div class="mode-switch">
        <button
          class="mode-btn"
          :class="{ active: loginMode === 'phone' }"
          @click="switchMode('phone')"
        >手机号登录</button>
        <button
          class="mode-btn"
          :class="{ active: loginMode === 'qrcode' }"
          @click="switchMode('qrcode')"
        >扫码登录</button>
        <div class="mode-indicator" :class="{ right: loginMode === 'qrcode' }"></div>
      </div>

      <!-- 手机号登录表单 -->
      <div v-if="loginMode === 'phone'" class="login-form">
        <div class="input-group">
          <div class="input-prefix">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
              <circle cx="12" cy="7" r="4"/>
            </svg>
          </div>
          <input
            v-model="phone"
            type="tel"
            maxlength="11"
            placeholder="请输入手机号xxxx"
            class="login-input"
          />
          <div v-if="phone && !phoneValid" class="input-error-icon">
            <svg viewBox="0 0 24 24" fill="none" stroke="#fa5151" stroke-width="2">
              <circle cx="12" cy="12" r="10"/>
              <line x1="15" y1="9" x2="9" y2="15"/>
              <line x1="9" y1="9" x2="15" y2="15"/>
            </svg>
          </div>
        </div>

        <div class="input-group">
          <div class="input-prefix">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
              <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
            </svg>
          </div>
          <input
            v-model="password"
            :type="showPassword ? 'text' : 'password'"
            placeholder="请输入密码"
            class="login-input"
          />
          <button class="toggle-pwd" @click="showPassword = !showPassword">
            <svg v-if="!showPassword" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/>
              <circle cx="12" cy="12" r="3"/>
            </svg>
            <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"/>
              <line x1="1" y1="1" x2="23" y2="23"/>
            </svg>
          </button>
        </div>

        <!-- 协议勾选 -->
        <div class="agreement">
          <label class="checkbox-wrapper">
            <input type="checkbox" v-model="agreeTerms" class="custom-checkbox" />
            <span class="checkmark"></span>
          </label>
          <span class="agreement-text">
            我已阅读并同意
            <a href="javascript:void(0)" class="link">《微信软件许可及服务协议》</a>
            和
            <a href="javascript:void(0)" class="link">《微信隐私保护指引》</a>
          </span>
        </div>

        <!-- 登录按钮 -->
        <button
          class="login-btn"
          :class="{ active: canLogin, loading: isLoading }"
          :disabled="!canLogin || isLoading"
          @click="handleLogin"
        >
          <span v-if="isLoading" class="loading-spinner"></span>
          <span v-else>登 录</span>
        </button>

        <!-- 底部链接 -->
        <div class="form-footer">
          <a href="javascript:void(0)" class="footer-link">手机号注册</a>
          <span class="divider">|</span>
          <a href="javascript:void(0)" class="footer-link">找回密码</a>
          <span class="divider">|</span>
          <a href="javascript:void(0)" class="footer-link">紧急冻结</a>
        </div>
      </div>

      <!-- 扫码登录 -->
      <div v-else class="qrcode-login">
        <div class="qrcode-box">
          <div class="qrcode-placeholder">
            <svg viewBox="0 0 24 24" fill="none" stroke="#07C160" stroke-width="1">
              <rect x="3" y="3" width="7" height="7"/>
              <rect x="14" y="3" width="7" height="7"/>
              <rect x="3" y="14" width="7" height="7"/>
              <rect x="14" y="14" width="3" height="3"/>
              <rect x="18" y="14" width="3" height="3"/>
              <rect x="14" y="18" width="3" height="3"/>
              <rect x="18" y="18" width="3" height="3"/>
            </svg>
          </div>
          <div class="qrcode-refresh">
            <svg viewBox="0 0 24 24" fill="none" stroke="#07C160" stroke-width="1.5" width="14" height="14">
              <polyline points="23 4 23 10 17 10"/>
              <path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/>
            </svg>
            点击刷新二维码
          </div>
        </div>
        <p class="qrcode-tip">请使用微信扫一扫登录</p>
        <p class="qrcode-sub-tip">扫码后请在手机上确认登录</p>
      </div>

      <!-- 底部其他登录方式 -->
      <div class="other-login">
        <div class="other-login-line">
          <span class="line"></span>
          <span class="text">其他登录方式</span>
          <span class="line"></span>
        </div>
        <div class="social-icons">
          <button class="social-btn" title="QQ登录">
            <svg viewBox="0 0 1024 1024" xmlns="http://www.w3.org/2000/svg">
              <path d="M514.6 153.6c-192 0-292.6 139.4-292.6 278.6 0 51.2 10.2 92.2 30.7 123l-30.7 92.2c-5.1 15.4 5.1 25.6 15.4 25.6h5.1l92.2-30.7c35.8 20.5 81.9 30.7 128 30.7 10.2 0 25.6 0 35.8-5.1-10.2-25.6-15.4-51.2-15.4-76.8 0-92.2 81.9-168.9 184.3-168.9 15.4 0 30.7 0 46.1 5.1C686 243.2 614.4 153.6 514.6 153.6z" fill="#12B7F5"/>
              <path d="M803.8 593.9c0-81.9-76.8-148.5-168.9-148.5s-168.9 66.6-168.9 148.5c0 30.7 10.2 56.3 25.6 81.9l-25.6 76.8c-5.1 10.2 5.1 20.5 15.4 20.5h5.1l76.8-25.6c25.6 10.2 51.2 20.5 76.8 20.5 92.2 0 163.7-66.6 163.7-174.1z" fill="#12B7F5"/>
            </svg>
          </button>
          <button class="social-btn" title="企业微信登录">
            <svg viewBox="0 0 1024 1024" xmlns="http://www.w3.org/2000/svg">
              <path d="M690.1 377.4c5.9 0 11.8 0.2 17.6 0.5-24.4-128.7-158.3-227.1-314.6-227.1C209 150.8 56.9 282.6 56.9 446.6c0 93.3 53.3 170.6 132.7 229.3l-33.2 99.4 115.6-57.8c41.2 8.2 74.2 16.5 115.6 16.5 5.6 0 11.1-0.2 16.6-0.5-3.5-16.7-5.5-34-5.5-51.7 0-168.5 144.8-305 291.4-305z" fill="#07C160"/>
              <path d="M927.8 679.9c0-137.7-131.6-249.7-277.4-249.7-155.1 0-277.4 112-277.4 249.7S495.3 929.6 650.4 929.6c36 0 72-8.2 107.8-16.5l86.4 49.4-24.4-82.4c72-49.4 107.6-120.4 107.6-200.2z" fill="#07C160"/>
            </svg>
          </button>
          <button class="social-btn" title="邮箱登录">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <rect x="2" y="4" width="20" height="16" rx="2"/>
              <path d="M22 4L12 13 2 4"/>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- 底部版权 -->
    <div class="login-footer">
      <p>Copyright © 2012-2026 Tencent. All Rights Reserved.</p>
    </div>
  </div>
</template>

<style scoped>
.wechat-login-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #ededed 0%, #f5f5f5 50%, #e8e8e8 100%);
  position: relative;
  overflow: hidden;
  padding: 20px;
}

/* 背景装饰 */
.bg-decoration {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.bg-circle {
  position: absolute;
  border-radius: 50%;
  opacity: 0.06;
  background: #07C160;
}

.bg-circle-1 {
  width: 400px;
  height: 400px;
  top: -100px;
  right: -80px;
}

.bg-circle-2 {
  width: 300px;
  height: 300px;
  bottom: -50px;
  left: -60px;
}

.bg-circle-3 {
  width: 200px;
  height: 200px;
  top: 50%;
  left: 10%;
}

/* 登录容器 */
.login-container {
  width: 100%;
  max-width: 400px;
  background: #ffffff;
  border-radius: 24px;
  padding: 48px 36px 36px;
  box-shadow: 0 8px 40px rgba(0, 0, 0, 0.08), 0 2px 8px rgba(0, 0, 0, 0.04);
  position: relative;
  z-index: 1;
}

/* 头部 */
.login-header {
  text-align: center;
  margin-bottom: 36px;
}

.logo-wrapper {
  width: 80px;
  height: 80px;
  margin: 0 auto 16px;
  background: linear-gradient(135deg, #07C160, #06AD56);
  border-radius: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 16px rgba(7, 193, 96, 0.3);
}

.wechat-logo {
  width: 48px;
  height: 48px;
}

.app-title {
  font-size: 26px;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0 0 4px;
  letter-spacing: 2px;
}

.app-subtitle {
  font-size: 14px;
  color: #999;
  margin: 0;
  letter-spacing: 1px;
}

/* 模式切换 */
.mode-switch {
  display: flex;
  position: relative;
  background: #f5f5f5;
  border-radius: 12px;
  padding: 4px;
  margin-bottom: 28px;
}

.mode-btn {
  flex: 1;
  padding: 10px 0;
  border: none;
  background: none;
  font-size: 14px;
  color: #999;
  cursor: pointer;
  position: relative;
  z-index: 1;
  transition: color 0.3s;
  font-weight: 500;
  border-radius: 10px;
}

.mode-btn.active {
  color: #1a1a1a;
}

.mode-indicator {
  position: absolute;
  top: 4px;
  left: 4px;
  width: calc(50% - 4px);
  height: calc(100% - 8px);
  background: #ffffff;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.mode-indicator.right {
  transform: translateX(100%);
}

/* 输入框 */
.login-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.input-group {
  display: flex;
  align-items: center;
  background: #f5f5f5;
  border-radius: 12px;
  padding: 0 16px;
  height: 50px;
  transition: all 0.3s;
  border: 2px solid transparent;
}

.input-group:focus-within {
  background: #fff;
  border-color: #07C160;
  box-shadow: 0 0 0 3px rgba(7, 193, 96, 0.1);
}

.input-prefix {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  margin-right: 12px;
  color: #bbb;
  display: flex;
  align-items: center;
  transition: color 0.3s;
}

.input-group:focus-within .input-prefix {
  color: #07C160;
}

.input-prefix svg {
  width: 20px;
  height: 20px;
}

.login-input {
  flex: 1;
  border: none;
  background: none;
  outline: none;
  font-size: 15px;
  color: #1a1a1a;
  height: 100%;
}

.login-input::placeholder {
  color: #bbb;
}

.input-error-icon {
  flex-shrink: 0;
  width: 18px;
  height: 18px;
  display: flex;
  align-items: center;
}

.input-error-icon svg {
  width: 18px;
  height: 18px;
}

.toggle-pwd {
  flex-shrink: 0;
  width: 24px;
  height: 24px;
  background: none;
  border: none;
  cursor: pointer;
  color: #bbb;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0;
  transition: color 0.3s;
}

.toggle-pwd:hover {
  color: #07C160;
}

.toggle-pwd svg {
  width: 20px;
  height: 20px;
}

/* 协议 */
.agreement {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin-top: 4px;
}

.checkbox-wrapper {
  position: relative;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
  margin-top: 1px;
  cursor: pointer;
}

.custom-checkbox {
  position: absolute;
  opacity: 0;
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkmark {
  position: absolute;
  top: 0;
  left: 0;
  width: 18px;
  height: 18px;
  border: 2px solid #ccc;
  border-radius: 4px;
  transition: all 0.2s;
}

.custom-checkbox:checked ~ .checkmark {
  background: #07C160;
  border-color: #07C160;
}

.custom-checkbox:checked ~ .checkmark::after {
  content: '';
  position: absolute;
  left: 5px;
  top: 2px;
  width: 5px;
  height: 9px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

.agreement-text {
  font-size: 12px;
  color: #999;
  line-height: 1.6;
}

.agreement-text .link {
  color: #07C160;
  text-decoration: none;
}

.agreement-text .link:hover {
  text-decoration: underline;
}

/* 登录按钮 */
.login-btn {
  width: 100%;
  height: 50px;
  border: none;
  border-radius: 12px;
  font-size: 17px;
  font-weight: 600;
  letter-spacing: 4px;
  cursor: pointer;
  transition: all 0.3s;
  background: #c8e6c9;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 8px;
}

.login-btn.active {
  background: linear-gradient(135deg, #07C160, #06AD56);
  box-shadow: 0 4px 16px rgba(7, 193, 96, 0.35);
}

.login-btn.active:hover {
  transform: translateY(-1px);
  box-shadow: 0 6px 20px rgba(7, 193, 96, 0.45);
}

.login-btn.active:active {
  transform: translateY(0);
}

.login-btn:disabled {
  cursor: not-allowed;
}

.loading-spinner {
  width: 22px;
  height: 22px;
  border: 3px solid rgba(255, 255, 255, 0.3);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* 底部链接 */
.form-footer {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 20px;
}

.footer-link {
  font-size: 13px;
  color: #576b95;
  text-decoration: none;
  transition: color 0.2s;
}

.footer-link:hover {
  color: #07C160;
}

.divider {
  color: #ddd;
  font-size: 12px;
}

/* 扫码登录 */
.qrcode-login {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px 0;
}

.qrcode-box {
  width: 200px;
  height: 200px;
  border: 2px solid #f0f0f0;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 12px;
  transition: border-color 0.3s;
}

.qrcode-box:hover {
  border-color: #07C160;
}

.qrcode-placeholder {
  width: 120px;
  height: 120px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.qrcode-placeholder svg {
  width: 100%;
  height: 100%;
}

.qrcode-refresh {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: #07C160;
  cursor: pointer;
}

.qrcode-tip {
  font-size: 16px;
  font-weight: 500;
  color: #1a1a1a;
  margin: 20px 0 6px;
}

.qrcode-sub-tip {
  font-size: 13px;
  color: #999;
  margin: 0;
}

/* 其他登录方式 */
.other-login {
  margin-top: 32px;
  padding-top: 24px;
  border-top: 1px solid #f0f0f0;
}

.other-login-line {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.other-login-line .line {
  flex: 1;
  height: 1px;
  background: #e8e8e8;
}

.other-login-line .text {
  font-size: 12px;
  color: #bbb;
  white-space: nowrap;
}

.social-icons {
  display: flex;
  justify-content: center;
  gap: 24px;
}

.social-btn {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  border: 1px solid #e8e8e8;
  background: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  padding: 0;
}

.social-btn:hover {
  border-color: #07C160;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

.social-btn svg {
  width: 26px;
  height: 26px;
}

.social-btn:nth-child(3) svg {
  width: 22px;
  height: 22px;
  color: #576b95;
}

/* 底部版权 */
.login-footer {
  position: relative;
  z-index: 1;
  margin-top: 32px;
  text-align: center;
}

.login-footer p {
  font-size: 12px;
  color: #bbb;
  margin: 0;
}

/* 移动端适配 */
@media (max-width: 480px) {
  .login-container {
    border-radius: 20px;
    padding: 36px 24px 28px;
  }

  .logo-wrapper {
    width: 64px;
    height: 64px;
    border-radius: 18px;
  }

  .wechat-logo {
    width: 38px;
    height: 38px;
  }

  .app-title {
    font-size: 22px;
  }

  .input-group {
    height: 46px;
  }

  .login-btn {
    height: 46px;
  }
}
</style>
