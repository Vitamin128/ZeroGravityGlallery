<template>
  <div class="app-container">
    <vue-particles id="tsparticles" :options="particlesOptions" />
    
    <ToastCard :show="showToast" />
    <div class="search-wrapper">
      <h1 class="title">Zero Gravity Search</h1>
      <SearchBar 
        @search-start="handleStart" 
        @update-results="handleResults" 
        @empty-query="triggerToast" 
      />
    </div>
    
    <!-- 加载中：显示旋转动画 -->
    <LoadingOverlay :active="isLoading" />

    <!-- 加载完成且有结果：显示卡片 -->
    <div class="cards-wrapper" v-if="!isLoading && searchResults.length > 0">
      <ResultCards :results="searchResults" />
    </div>
  </div>
</template>
<script setup lang="js">
import { ref } from 'vue';
import ToastCard from './components/ToastCard.vue';
import SearchBar from './components/SearchBar.vue';
import ResultCards from './components/ResultCards.vue';
// 引入自定义加载组件
import LoadingOverlay from './components/LoadingOverlay.vue';

const showToast = ref(false);
const triggerToast = () => {
  if (showToast.value) return; // 防止重复触发
  showToast.value = true;
  
  // 1.8秒后自动关闭
  setTimeout(() => {
    showToast.value = false;
  }, 1800);
};


const searchResults = ref([]);
const isLoading = ref(false); // 【调试用】临时改为 true，确认组件是否正常渲染

const handleStart = () => {
  isLoading.value = true;    // 开启加载
  searchResults.value = [];  // 搜索新内容前清空旧结果，确保卡片隐藏
};

const handleResults = (data) => {
  searchResults.value = data; // 存入结果
  // 为了让用户看清加载动画（防止后端返回太快），可以加个小延迟
  setTimeout(() => {
    isLoading.value = false;  // 关闭加载
  }, 500);
};


// 粒子背景的高级配置
const particlesOptions = {
  background: { color: { value: "transparent" } },
  fpsLimit: 120,
  particles: {
    number: { value: 40, density: { enable: true, area: 800 } },
    color: { value: ["#9C8CF0", "#FFFFFF"] }, // 梦幻紫与纯白
    shape: { type: "circle" },
    opacity: {
      value: { min: 0.1, max: 0.4 }, // 半透明质感
    },
    size: {
      value: { min: 4, max: 12 }, // 大小不一的泡泡
    },
    move: {
      enable: true,
      speed: 1,
      direction: "top", // 向上漂浮
      random: true,
      straight: false,
      outModes: { default: "out" },
    }
  },
  interactivity: {
    events: {
      onHover: { enable: true, mode: "repulse" }, // 躲避鼠标
    },
    modes: {
      repulse: { distance: 100, duration: 0.4 }
    }
  },
  detectRetina: true
};
</script>
<!-- 全局样式：背景放在 body 上，不能用 scoped（否则会影响 fixed 定位） -->
<style>
/* 引入 Minecraft 英文艺术字 */
@import url('https://fonts.cdnfonts.com/css/minecraft-3');
/* 引入 像素中文字体 */
@import url('https://fonts.googleapis.com/css2?family=DotGothic16&display=swap');
body {
  margin: 0;
  min-height: 100vh;
  /* image_0.png 风格：深蓝灰色背景 */
  background: #2D323E; 
  /* 全局现代圆润字体：Quicksand */
  font-family: 'Quicksand', sans-serif;
  color: #1A1A1A; /* 默认文字颜色 */
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

/* 引入现代字体 */
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&display=swap');

/* 全局卡通描边规范 */
.cartoon-outline {
  border: 3px solid #1A1A1A; /* 核心粗描边 */
  box-shadow: inset 0 2px 0 rgba(255, 255, 255, 0.4); /* 内部高光线 */
}
/* CozyUI+ 风格的呼吸动效 */
@keyframes breathing-border {
  0% { border-color: rgba(255, 255, 255, 0.2); }
  50% { border-color: rgba(255, 255, 255, 0.5); }
  100% { border-color: rgba(255, 255, 255, 0.2); }
}
</style>

<style scoped>
/* app-container 不再设置 background/overflow，避免创建堆叠上下文限制 fixed 定位 */
.app-container {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
}
/* 粒子背景：改用 fixed，随视口而非容器定位 */
#tsparticles {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
}
/* 确保内容在粒子层之上 */
.search-wrapper, .cards-wrapper {
  position: relative;
  z-index: 1;
}
.search-wrapper {
  text-align: center;
  width: 35%;
  padding: 20px;
  margin-top: 50px;
  margin-bottom: 30px;
}
.cards-wrapper {
  width: 35%;
  padding: 20px;
}
.title {
  /* 现代圆润标题 */
  font-family: 'Quicksand', sans-serif;
  font-size: 3.5rem;
  font-weight: 700;
  margin-bottom: 2.5rem;
  color: #FFFFFF;
  letter-spacing: -1px;
  /* 卡通式文字轮廓 */
  -webkit-text-stroke: 1px #1A1A1A;
  filter: drop-shadow(4px 4px 0px #1A1A1A);
}
</style>