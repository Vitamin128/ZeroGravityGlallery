<template>
  <div class="cards-container">
    <!-- 1. 只渲染当前页的数据 -->
    <div 
      class="card-entrance" 
      v-for="(item, index) in paginatedResults" 
      :key="index"
    >
      <div class="result-card">
        <div class="card-body">
          <h2 class="card-title">
  {{ item.title }}{{ item.type === 0 ? '.html' : (item.type === 1 ? '.pdf' : '') }}
</h2>
          <p class="card-content">{{ item.content }}</p>
        </div>
        <button class="download-btn" @click.stop="downloadItem(item)">
          <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 16L7 11H10V4H14V11H17L12 16ZM5 18H19V20H5V18Z" />
          </svg>
          <span>下载</span>
        </button>
      </div>
    </div>
    <!-- 2. 翻页器：只有总页数 > 1 时才显示 -->
    <div class="pagination-wrapper" v-if="totalPages > 1">
      <button 
        class="page-btn prev" 
        :disabled="currentPage === 1" 
        @click="changePage(currentPage - 1)"
      >上一页</button>
      <div class="page-numbers">
        <button 
          v-for="page in visiblePages" 
          :key="page"
          class="page-num"
          :class="{ active: currentPage === page, dot: page === '...' }"
          @click="page !== '...' && changePage(page)"
        >
          {{ page }}
        </button>
      </div>
      <button 
        class="page-btn next" 
        :disabled="currentPage === totalPages" 
        @click="changePage(currentPage + 1)"
      >下一页</button>
    </div>
  </div>
</template>
<script setup lang="js">
import { ref, computed, defineProps, watch } from 'vue';

const props = defineProps({
  results: { type: Array, default: () => [] }
});

const pageSize = 4;

const currentPage = ref(1);
// 当搜索结果改变时，自动重置回第一页


watch(() => props.results, () => {
  currentPage.value = 1;
});

const totalPages = computed(() => Math.ceil(props.results.length / pageSize));

// 当前页显示的数据
const paginatedResults = computed(() => {
  const start = (currentPage.value - 1) * pageSize;
  const end = start + pageSize;
  console.log(props.results.slice(start, end));
  return props.results.slice(start, end);
});

const changePage = (page) => {
  currentPage.value = page;
  // 翻页后平滑滚动到顶部（可选）
  window.scrollTo({ top: 0, behavior: 'smooth' });
};

// 仿 B 站的页码显示逻辑 [1, ..., 4, 5, 6, ..., 28]
const visiblePages = computed(() => {
  const total = totalPages.value;
  const current = currentPage.value;
  const pages = [];
  if (total <= 7) {
    for (let i = 1; i <= total; i++) pages.push(i);
  } else {
    pages.push(1);
    if (current > 4) pages.push('...');
    
    let start = Math.max(2, current - 2);
    let end = Math.min(total - 1, current + 2);
    
    if (current <= 4) end = 5;
    if (current > total - 4) start = total - 4;
    for (let i = start; i <= end; i++) pages.push(i);
    
    if (current < total - 3) pages.push('...');
    pages.push(total);
  }
  return pages;
});

const downloadItem = (item) => {
  // 1. 使用正确的字段名 doc_id
  const docId = item.doc_id; 
  
  if (!docId) {
    console.error('错误：当前卡片数据中没有 doc_id', item);
    return;
  }
  // 2. 拼接 URL。建议地址与你搜索接口的域名保持一致（比如都是 127.0.0.1）
  const downloadUrl = `http://127.0.0.1:8081/download?doc_id=${docId}`;
  console.log('正在请求下载:', downloadUrl);
  // 3. 触发下载
  const link = document.createElement('a');
  link.href = downloadUrl;
  
  // 这一步很重要：防止某些浏览器因跨域安全限制阻断跳转
  link.target = '_blank'; 
  
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
};
</script>

<style scoped>
/* P5 风格卡片核心逻辑 */

.card-entrance {
  animation: fadeInUp 0.6s ease-out both;
  width: 100%;
}
.cards-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 100%;
  /* max-width: 720px; */
  margin: 0 auto;
  /* padding: 0 20px; */
}

/* 卡片：玻璃拟态样式 */
.result-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  background: #E0DCD5; /* image_0.png 温暖米灰色面板 */
  border: 4px solid #1A1A1A; /* 核心粗描边 */
  border-radius: 16px;
  padding: 24px 28px;
  cursor: pointer;
  transition: all 0.2s ease;
  /* 3D 卡通投影 + 内部高光 */
  box-shadow: 0 8px 0 #1A1A1A, inset 0 2px 0 rgba(255, 255, 255, 0.4);
  color: #1A1A1A;
}

.card-body {
  flex: 9;
  text-align: left;
  min-width: 0;
}

.download-btn {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  padding: 12px 20px;
  background: #9C8CF0; /* 梦幻紫 */
  border: 3px solid #1A1A1A;
  border-radius: 12px;
  color: #1A1A1A;
  cursor: pointer;
  transition: all 0.1s ease;
  font-family: 'Quicksand', sans-serif;
  font-weight: 700;
  box-shadow: 0 4px 0 #1A1A1A;
  position: relative;
  top: -2px;
}

.download-btn:hover {
  background: #B4A9F5;
  transform: translateY(-1px);
  box-shadow: 0 5px 0 #1A1A1A;
}

.download-btn:active {
  transform: translateY(2px);
  box-shadow: 0 1px 0 #1A1A1A;
}

.result-card:hover {
  transform: translateY(-4px);
  background: #E8E4DF;
  box-shadow: 0 12px 0 #1A1A1A, inset 0 2px 0 rgba(255, 255, 255, 0.5);
}

.card-title {
  font-family: 'Quicksand', sans-serif;
  font-size: 1.4rem;
  font-weight: 700;
  margin: 0 0 8px 0;
  color: #1A1A1A;
  letter-spacing: -0.5px;
}

.card-content {
  font-family: 'Quicksand', sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #4A4A4A;
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  line-clamp: 2;
  overflow: hidden;
}

/* 卡片底部 */
.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 14px;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
}

.card-path {
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.3);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 70%;
  font-family: 'Courier New', monospace;
}

.card-weight {
  font-size: 0.75rem;
  font-weight: 600;
  color: rgba(79, 172, 254, 0.7);
  flex-shrink: 0;
}

/* 入场动画 */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
.pagination-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
  margin-top: 50px;
  padding: 20px 0;
}
.page-numbers {
  display: flex;
  gap: 8px;
}
/* 按钮通用基础样式：卡通 3D 风格 */
.page-btn, .page-num {
  background: #E0DCD5;
  border: 3px solid #1A1A1A;
  color: #1A1A1A;
  padding: 10px 15px;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.1s ease;
  font-family: 'Quicksand', sans-serif;
  font-weight: 700;
  box-shadow: 0 4px 0 #1A1A1A;
  position: relative;
  top: -2px;
}

.page-num {
  min-width: 40px;
}

/* 悬停效果 */
.page-btn:hover:not(:disabled), .page-num:hover:not(.dot) {
  background: #FFFFFF;
  transform: translateY(-1px);
  box-shadow: 0 5px 0 #1A1A1A;
}

/* 激活状态：梦幻紫 */
.page-num.active {
  background: #9C8CF0;
  color: #1A1A1A;
  box-shadow: 0 4px 0 #1A1A1A;
}

.page-num.active:hover {
  background: #B4A9F5;
  box-shadow: 0 5px 0 #1A1A1A;
}

/* 物理点击 */
.page-btn:active:not(:disabled), .page-num:active:not(.dot) {
  transform: translateY(2px);
  box-shadow: 0 1px 0 #1A1A1A;
}

/* 禁用状态 */
.page-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  box-shadow: 0 2px 0 #1A1A1A;
  top: 0;
}
/* 省略号样式 */
.page-num.dot {
  background: transparent;
  border: none;
  cursor: default;
}
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
</style>
