<template>
  <div class="login-page">
    <div class="background">
      <div class="glow"></div>
    </div>
    <div class="bubbles">
      <div class="bubble" v-for="n in 15" :key="n"></div>
    </div>
    <div class="content">
      <div class="center-content">
        <h1>术后风险预测系统</h1>
        <p>- 为病人保驾护航 -</p>
        <button class="magic-button" @click="showLogin = true">
          <span>进入系统</span>
        </button>
      </div>
    </div>

    <!-- 登录弹窗部分（新增） -->
    <div v-if="showLogin" class="login-overlay" @click.self="showLogin = false">
      <div class="login-dialog">
        <h2>用户登录</h2>
        <input v-model="username" type="text" placeholder="请输入用户名" />
        <input v-model="password" type="password" placeholder="请输入密码" />
        <div class="btn-group">
          <button @click="handleLogin">登录</button>
          <button class="cancel" @click="showLogin = false">取消</button>
        </div>
        <p v-if="error" class="error">{{ error }}</p>
        <p class="register-text">
          <a href="#" @click.prevent="goToRegister">还没有账号？注册</a>
        </p>
      </div>
    </div>
  </div>
</template>




<script setup lang="ts">
import { useRouter } from 'vue-router';
import { ref } from 'vue';

const router = useRouter();

const showLogin = ref(false);
const username = ref('');
const password = ref('');
const error = ref('');

const handleLogin = () => {
  // 模拟登录校验，可替换为真实接口请求
  if (username.value === 'admin' && password.value === '123456') {
    showLogin.value = false;
    error.value = '';
    router.push('/main');
  } else {
    error.value = '用户名或密码错误';
  }
};

const goToMainPage = () => {
  router.push('/main');
};

const goToRegister = () => {
  // 这里可以跳转到注册页面，或者显示注册提示
  console.log('跳转到注册页面');
  // 例如: router.push('/register');
};
</script>

<style scoped>

.login-page {
  position: relative;
  height: 100vh;
  overflow: hidden;
  background: url('@/assets/images/backGround.jpg') no-repeat center center;
  background-size: cover; /* 这将确保图片覆盖整个区域且不变形 */
}

.background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  background: rgba(10, 25, 47, 0.4); /* 添加半透明遮罩，使背景不那么刺眼 */
}

.glow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: radial-gradient(
    ellipse at center,
    rgba(29, 78, 216, 0.15) 0%,
    transparent 70%
  );
  filter: blur(60px);
  opacity: 0.8;
  animation: pulse 10s ease-in-out infinite alternate;
}

@keyframes pulse {
  0%, 100% {
    opacity: 0.5;
  }
  50% {
    opacity: 1;
  }
}

.content {
  position: relative;
  display: flex;
  height: 100%;
  z-index: 1;
  justify-content: center; /* 水平居中 */
  align-items: flex-start; /* 将内容对齐到顶部 */
  padding-top: 10%; /* 进一步减少顶部内边距 */
}

.center-content {
  text-align: center;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start; /* 将内容对齐到顶部 */
}

h1 {
  font-size: 3.5em;
  margin-bottom: 5px;
  letter-spacing: 2px;
  text-shadow: 0 0 10px rgba(65, 184, 255, 0.6); /* 调整阴影强度 */
  margin-left: 0;
  margin-right: 0;
  font-weight: bold;
  font-family: 'Microsoft YaHei', sans-serif; /* 添加字体 */
}

/* 简化动画效果 */
@keyframes glow {
  from {
    text-shadow: 0 0 8px rgba(65, 184, 255, 0.4);
  }
  to {
    text-shadow: 0 0 12px rgba(65, 184, 255, 0.6);
  }
}

p {
  font-size: 1.4em;
  text-align: center;
  color: rgba(255, 255, 255, 0.8);
  text-shadow: 0 0 8px rgba(65, 184, 255, 0.4); /* 调整阴影与h1保持一致 */
  margin: 0;
  font-family: 'Microsoft YaHei', sans-serif; /* 添加字体 */
}

.magic-button {
  margin-top: 10px; /* 进一步减少顶部边距 */
  padding: 15px 30px;
  font-size: 1.2em;
  color: #fff;
  background: linear-gradient(90deg, #00d2ff, #3a7bd5, #00d2ff);
  background-size: 200% 100%;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: 0 0 10px rgba(0, 210, 255, 0.2);
}

.magic-button::before {
  content: '';
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  background: linear-gradient(45deg, #00d2ff, #3a7bd5, #2ecc71, #00d2ff);
  background-size: 400% 400%;
  z-index: -1;
  animation: glowing 3s ease-in-out infinite;
  border-radius: 25px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.magic-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 20px rgba(0, 210, 255, 0.5);
}

.magic-button:hover::before {
  opacity: 1;
}

.magic-button:hover {
  background-position: 100% 0;
}

.magic-button:active {
  transform: translateY(1px);
}

@keyframes glowing {
  0% {
    background-position: 0 0;
  }
  50% {
    background-position: 400% 0;
  }
  100% {
    background-position: 0 0;
  }
}

.bubbles {
  position: absolute;
  width: 100%;
  height: 100%;
  z-index: 0;
  overflow: hidden;
  top: 0;
  left: 0;
}

.bubble {
  position: absolute;
  bottom: -100px;
  width: 40px;
  height: 40px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  opacity: 0.5;
  animation: rise 10s infinite ease-in;
}

.bubble:nth-child(1) {
  width: 40px;
  height: 40px;
  left: 10%;
  animation-duration: 8s;
}

.bubble:nth-child(2) {
  width: 20px;
  height: 20px;
  left: 20%;
  animation-duration: 5s;
  animation-delay: 1s;
}

.bubble:nth-child(3) {
  width: 50px;
  height: 50px;
  left: 35%;
  animation-duration: 7s;
  animation-delay: 2s;
}

.bubble:nth-child(4) {
  width: 30px;
  height: 30px;
  left: 50%;
  animation-duration: 11s;
  animation-delay: 0s;
}

.bubble:nth-child(5) {
  width: 45px;
  height: 45px;
  left: 65%;
  animation-duration: 6s;
  animation-delay: 1s;
}

.bubble:nth-child(6) {
  width: 25px;
  height: 25px;
  left: 75%;
  animation-duration: 8s;
  animation-delay: 3s;
}

.bubble:nth-child(7) {
  width: 35px;
  height: 35px;
  left: 85%;
  animation-duration: 12s;
  animation-delay: 2s;
}

.bubble:nth-child(8) {
  width: 28px;
  height: 28px;
  left: 30%;
  animation-duration: 6s;
  animation-delay: 4s;
}

.bubble:nth-child(9) {
  width: 42px;
  height: 42px;
  left: 55%;
  animation-duration: 9s;
  animation-delay: 3s;
}

.bubble:nth-child(10) {
  width: 38px;
  height: 38px;
  left: 40%;
  animation-duration: 7s;
  animation-delay: 5s;
}

.bubble:nth-child(11) {
  width: 32px;
  height: 32px;
  left: 70%;
  animation-duration: 10s;
  animation-delay: 4s;
}

.bubble:nth-child(12) {
  width: 46px;
  height: 46px;
  left: 15%;
  animation-duration: 8s;
  animation-delay: 2s;
}

.bubble:nth-child(13) {
  width: 24px;
  height: 24px;
  left: 60%;
  animation-duration: 11s;
  animation-delay: 1s;
}

.bubble:nth-child(14) {
  width: 36px;
  height: 36px;
  left: 25%;
  animation-duration: 9s;
  animation-delay: 3s;
}

.bubble:nth-child(15) {
  width: 44px;
  height: 44px;
  left: 80%;
  animation-duration: 7s;
  animation-delay: 5s;
}

@keyframes rise {
  0% {
    bottom: -100px;
    transform: translateX(0);
  }
  50% {
    transform: translate(100px, -500px);
  }
  100% {
    bottom: 1080px;
    transform: translateX(-200px);
  }
}
/* 保留原样式，下面是新增的弹窗样式 */

/* ✅ 登录弹窗遮罩层 */
.login-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999; /* 确保浮在所有内容之上 */
  animation: fadeIn 0.3s ease;
}

/* ✅ 登录对话框 */
.login-dialog {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(0, 210, 255, 0.4);
  border-radius: 15px;
  box-shadow: 0 0 20px rgba(0, 210, 255, 0.4);
  padding: 30px 40px;
  width: 320px;
  color: #fff;
  text-align: center;
  animation: scaleIn 0.3s ease;
}

.login-dialog h2 {
  margin-bottom: 15px;
  font-weight: bold;
  font-size: 1.5em;
  text-shadow: 0 0 8px rgba(65, 184, 255, 0.6);
}

/* ✅ 输入框 */
.login-dialog input {
  display: block;
  width: 100%;
  margin: 10px 0;
  padding: 10px 14px;
  border: none;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.15);
  color: white;
  outline: none;
  font-size: 1em;
}
.login-dialog input::placeholder {
  color: rgba(255, 255, 255, 0.7);
}

/* ✅ 按钮组 */
.btn-group {
  display: flex;
  justify-content: space-between;
  margin-top: 15px;
}
.btn-group button {
  flex: 1;
  margin: 0 5px;
  padding: 10px 0;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  color: #fff;
  font-size: 1em;
  transition: 0.3s;
}
.btn-group button:first-child {
  background: linear-gradient(90deg, #00d2ff, #3a7bd5);
}
.btn-group button:first-child:hover {
  box-shadow: 0 0 10px rgba(0, 210, 255, 0.6);
}
.btn-group button.cancel {
  background: rgba(255, 255, 255, 0.2);
}
.btn-group button.cancel:hover {
  background: rgba(255, 255, 255, 0.35);
}

/* ✅ 错误提示 */
.error {
  margin-top: 10px;
  color: #ff6b6b;
  font-size: 0.9em;
}

/* ✅ 注册文本 */
.register-text {
  margin-top: 10px;
  font-size: 0.8em;
  color: rgba(255, 255, 255, 0.7);
}

/* ✅ 动画效果 */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
@keyframes scaleIn {
  from { transform: scale(0.9); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}
</style>
