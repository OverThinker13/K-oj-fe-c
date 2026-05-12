<template>
  <div class="login-page">
    <!-- 背景光效 -->
    <div class="bg-blobs">
      <div class="blob-green" />
      <div class="blob-emerald" />
    </div>

    <div class="login-card">
      <!-- Logo 部分 -->
      <div class="logo-section">
        <div class="logo-box">
          <Leaf class="text-white" :size="32" />
        </div>
        <h1>Leave Code</h1>
        <div class="underline" />
      </div>

      <!-- 表单部分 -->
      <div class="form-section">
        <!-- 手机号输入 -->
        <div class="input-container group">
          <div class="soil-line" />
          <div class="elements-layer">
            <NaturalElement 
              v-for="(_, i) in 14" 
              :key="i"
              :active="mobileForm.phone.length > (i * 11 / 14)"
              :index="i"
              :total="14"
              :type="getElementType(i)"
            />
          </div>
          <div class="input-row">
            <Smartphone class="input-icon" :size="18" />
            <input 
              v-model="mobileForm.phone" 
              type="tel" 
              maxlength="11" 
              placeholder="请输入手机号" 
              @input="handlePhoneInput"
            />
          </div>
        </div>

        <!-- 验证码输入 -->
        <div class="input-container group">
          <div class="soil-line" />
          <div class="elements-layer">
            <Slime :is-visible="slimeVisible" />
          </div>
          <div class="input-row">
            <ShieldCheck class="input-icon" :size="18" />
            <input 
              v-model="mobileForm.code" 
              type="text" 
              maxlength="4" 
              placeholder="请输入验证码" 
              @input="handleCodeInput"
            />
            <button 
              class="code-btn"
              :disabled="isGetCodeDisabled" 
              @click="getCode"
            >
              {{ txt }}
            </button>
          </div>
        </div>

        <button 
          class="submit-btn" 
          :disabled="!canLogin" 
          @click="loginFun"
        >
          登录 / 注册
        </button>
      </div>

      <div class="footer">
        <p class="terms-text">
          注册或点击登录代表您同意
          <a href="#" class="terms-link">服务条款</a>
          和
          <a href="#" class="privacy-link">隐私协议</a>
        </p>
        <p class="author">Designed by 过度思考者</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onUnmounted } from 'vue';
import { Smartphone, ShieldCheck, Leaf } from 'lucide-vue-next';
import { sendCodeService, codeLoginService } from '@/apis/user';
import { setToken } from '@/utils/cookie';
import { useRouter } from 'vue-router';

// 组件引用
import NaturalElement from '@/components/NaturalElement.vue';
import Slime from '@/components/Slime.vue';

const router = useRouter();
const mobileForm = reactive({ phone: '', code: '' });
const txt = ref('获取验证码');
const countdownSeconds = ref(0);
const slimeVisible = ref(false);
let timer = null;

// --- 原有业务逻辑保持一致 ---

async function getCode() {
  await sendCodeService(mobileForm);
  countdownSeconds.value = 59;
  txt.value = '59s';
  let num = 59;
  timer = setInterval(() => {
    num--;
    countdownSeconds.value = num;
    if (num < 1) {
      txt.value = '重新获取验证码';
      clearInterval(timer);
    } else {
      txt.value = num + 's';
    }
  }, 1000);
  slimeVisible.value = true;
}

async function loginFun() {
  const loginRef = await codeLoginService(mobileForm);
  setToken(loginRef);
  router.push('/c-oj/home');
}

// --- 辅助逻辑 ---

const getElementType = (i) => {
  const r = i % 5;
  if (r === 0) return 'flower';
  if (r === 1) return 'mushroom';
  if (r === 2) return 'vine';
  return 'grass';
};

const handlePhoneInput = (e) => {
  mobileForm.phone = e.target.value.replace(/\D/g, '');
};

const handleCodeInput = (e) => {
  mobileForm.code = e.target.value.replace(/\D/g, '');
};

const isGetCodeDisabled = computed(() => countdownSeconds.value > 0 || mobileForm.phone.length < 11);
const canLogin = computed(() => mobileForm.phone.length === 11 && mobileForm.code.length === 4);

onUnmounted(() => {
  if (timer) clearInterval(timer);
});
</script>

<style scoped>
/* 核心布局使用 Tailwind 思想，但为了防止配置缺失，这里补齐关键 CSS */
.login-page {
  min-height: 100vh; width: 100%; background: #f8faf7;
  display: flex; align-items: center; justify-content: center;
  padding: 1.5rem; position: relative; overflow: hidden;
}

.bg-blobs { position: fixed; inset: 0; z-index: -1; pointer-events: none; }
.blob-green { position: absolute; top: -10%; right: -10%; width: 500px; height: 500px; background: rgba(187, 247, 208, 0.3); border-radius: 50%; filter: blur(100px); }
.blob-emerald { position: absolute; bottom: -10%; left: -10%; width: 500px; height: 500px; background: rgba(209, 250, 229, 0.4); border-radius: 50%; filter: blur(120px); }

.login-card {
  width: 100%; max-width: 480px; background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(12px); border-radius: 32px;
  box-shadow: 0 25px 60px -15px rgba(20, 50, 20, 0.08);
  border: 1px solid rgba(236, 253, 245, 0.6);
}

.logo-section { padding-top: 3.5rem; padding-bottom: 2.5rem; display: flex; flex-direction: column; align-items: center; }
.logo-box {
  width: 72px; height: 72px; background: linear-gradient(to bottom right, #22c55e, #047857);
  border-radius: 1.25rem; display: flex; align-items: center; justify-content: center;
  box-shadow: 0 12px 20px -4px rgba(187, 247, 208, 0.5); transition: transform 0.5s;
}
.logo-box:hover { transform: rotate(3deg); }
h1 {
  margin-top: 1.75rem; 
  font-size: 2.5rem; 
  font-weight: 400; 
  letter-spacing: 0.1em; 
  color: transparent;
  background: linear-gradient(135deg, #059669 0%, #22c55e 30%, #10b981 60%, #047857 100%);
  background-clip: text;
  -webkit-background-clip: text;
  font-family: 'Dancing Script', 'Pacifico', 'Great Vibes', 'Brush Script MT', cursive, serif;
  text-shadow: 
    2px 2px 0 rgba(34, 197, 94, 0.25),
    4px 4px 0 rgba(5, 150, 105, 0.15);
}
.underline { width: 56px; height: 3px; background: linear-gradient(to right, #4ade80, #10b981); border-radius: 9999px; margin-top: 0.375rem; opacity: 0.5; }

.form-section { padding: 0 3rem 3.5rem; display: flex; flex-direction: column; gap: 2.75rem; }
.input-container { position: relative; }
.soil-line { position: absolute; top: -1px; left: 24px; right: 24px; height: 3px; background: linear-gradient(to bottom, rgba(6, 78, 59, 0.12), transparent); filter: blur(1px); border-radius: 50%; z-index: 55; }
.elements-layer { position: absolute; top: 0; left: 28px; right: 28px; height: 0; pointer-events: none; }

.input-row {
  display: flex; align-items: center; background: rgba(236, 253, 245, 0.25);
  border-radius: 1.25rem; border: 1px solid transparent; transition: all 0.4s;
  height: 56px;
}
.input-container:focus-within .input-row { border-color: #a7f3d0; background: #fff; box-shadow: 0 4px 12px rgba(34, 197, 94, 0.08); }
.input-icon { margin-left: 1.5rem; color: rgba(21, 128, 61, 0.25); flex-shrink: 0; }
.input-container:focus-within .input-icon { color: #22c55e; }
input { flex: 1; padding: 1rem 1.25rem; outline: none; background: transparent; font-size: 1rem; font-weight: 600; color: #064e3b; min-width: 0; border: none; box-shadow: none; }

.code-btn {
  margin-right: 0.625rem; padding: 0.625rem 1.5rem; border-radius: 1rem; font-weight: 600; font-size: 0.875rem;
  background: linear-gradient(135deg, #059669, #047857); color: #fff; box-shadow: 0 6px 12px -2px rgba(187, 247, 208, 0.6);
  transition: all 0.25s; border: none; cursor: pointer;
  flex-shrink: 0;
}
.code-btn:disabled { background: #f3f4f6; color: #9ca3af; box-shadow: none; cursor: not-allowed; }
.code-btn:active:not(:disabled) { transform: scale(0.97); }
.code-btn:not(:disabled):hover { transform: translateY(-1px); box-shadow: 0 8px 16px -2px rgba(187, 247, 208, 0.7); }

.submit-btn {
  width: 100%; padding: 1.25rem; border-radius: 1.25rem; font-weight: 700; font-size: 1rem; color: #fff;
  transition: all 0.3s; box-shadow: 0 12px 20px -4px rgba(187, 247, 208, 0.5);
  border: none; cursor: pointer;
}
.submit-btn:enabled { background: linear-gradient(135deg, #16a34a, #059669); }
.submit-btn:disabled { background: #e5e7eb; color: #9ca3af; box-shadow: none; cursor: not-allowed; }
.submit-btn:active:enabled { transform: scale(0.98); }
.submit-btn:enabled:hover { transform: translateY(-2px); box-shadow: 0 16px 24px -4px rgba(187, 247, 208, 0.6); }

.footer { padding-bottom: 3rem; text-align: center; }
.footer p { font-size: 12px; font-weight: 400; color: rgba(6, 78, 59, 0.4); line-height: 1.6; }
.footer .terms-text { font-size: 11px; }
.footer .terms-link { color: #059669; text-decoration: none; font-weight: 500; transition: color 0.2s; }
.footer .terms-link:hover { color: #047857; text-decoration: underline; }
.footer .privacy-link { color: #059669; text-decoration: none; font-weight: 500; transition: color 0.2s; }
.footer .privacy-link:hover { color: #047857; text-decoration: underline; }
</style>