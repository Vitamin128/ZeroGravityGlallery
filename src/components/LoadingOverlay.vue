<template>
  <div class="loading-inline" v-if="active">
    <div class="spinner"></div>
    <!-- 动态显示 dots 变量 -->
    <p class="loading-text">搜索中{{ dots }}</p>
  </div>
</template>

<script setup lang="js">
import { ref, onMounted, onUnmounted, watch } from 'vue';

const props = defineProps({
  active: { type: Boolean, default: false }
});

const dots = ref('');
let timer = null;

// 开始动画的函数
const startAnimation = () => {
  if (timer) return;
  timer = setInterval(() => {
    if (dots.value.length >= 3) {
      dots.value = '';
    } else {
      dots.value += '.';
    }
  }, 500);
};

// 停止动画的函数
const stopAnimation = () => {
  if (timer) {
    clearInterval(timer);
    timer = null;
    dots.value = '';
  }
};

// 监听 active 属性，只有在加载时才跑定时器
watch(() => props.active, (newVal) => {
  if (newVal) {
    startAnimation();
  } else {
    stopAnimation();
  }
}, { immediate: true });

// 组件卸载时安全清除定时器
onUnmounted(() => {
  stopAnimation();
});
</script>

<style scoped>
/* 样式保持你之前的修改 */
.loading-inline {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 60px 0;
}

.spinner {
  width: 40px;
  height: 40px;
  background-color: #9C8CF0;
  border: 4px solid #1A1A1A;
  border-radius: 10px;
  animation: cartoonBounce 1s ease-in-out infinite;
  box-shadow: 0 6px 0 #1A1A1A;
}

.loading-text {
  margin-top: 30px;
  color: #FFFFFF;
  font-family: 'Quicksand', sans-serif;
  font-weight: 700;
  font-size: 1.2rem;
  text-align: center;
}

@keyframes cartoonBounce {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-20px) scale(1.1); }
}
</style>
