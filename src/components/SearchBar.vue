<!-- src/components/SearchBar.vue -->
<template>
  <div class="search-box">
    <input 
      v-model="searchQuery" 
      type="text" 
      placeholder="探索星辰大海..." 
      @keyup.enter="callCppBackend" 
    />
    <button @click="callCppBackend" class="search-btn">
      <span class="icon">🔍</span>
    </button>
  </div>
</template>
<script setup lang="js">
import { ref, defineEmits } from 'vue';
const emit = defineEmits(['update-results', 'search-start', 'empty-query']); // 新增 empty-query 事件
const searchQuery = ref('');
const callCppBackend = async () => {
  if (!searchQuery.value.trim()) {
    // 如果为空，发射空查询事件
    emit('empty-query');
    return;
  }
  // 1. 发射“开始搜索”信号，让父组件显示加载动画
  emit('search-start');
  try {
    const url = `http://127.0.0.1:8081/search?word=${encodeURIComponent(searchQuery.value)}`;
    const response = await fetch(url);
    const data = await response.json();
    
    // 2. 发射结果信号（父组件收到结果后会自动关闭加载）
    emit('update-results', data); 
    
  } catch (err) {
    console.error("RPC 调用失败:", err);
    emit('update-results', []); // 失败也传个空数组，触发关闭加载
  }
};
</script>

<style scoped>
.search-box {
  display: flex;
  background: rgba(0, 0, 0, 0.2); /* 插画风格的暗色槽位 */
  border: 4px solid #1A1A1A; /* 核心粗描边 */
  border-radius: 20px;
  padding: 8px 12px;
  box-shadow: inset 0 4px 0 rgba(0, 0, 0, 0.2); /* 内部深度感 */
  transition: all 0.3s ease;
  align-items: center;
}

.search-box:focus-within {
  background: rgba(0, 0, 0, 0.3);
  border-color: #1A1A1A;
}

input {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  padding: 12px 15px;
  font-size: 1.1rem;
  color: #FFFFFF;
  width: 100%;
  font-family: 'Quicksand', sans-serif;
  font-weight: 500;
}

input::placeholder {
  color: rgba(255, 255, 255, 0.4);
}

.search-btn {
  background: #9C8CF0; /* image_0.png 标志性的柔和紫色 */
  border: 4px solid #1A1A1A;
  border-radius: 14px;
  width: 56px;
  height: 56px;
  cursor: pointer;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: all 0.1s ease;
  /* 3D 卡通块阴影 */
  box-shadow: 0 6px 0 #1A1A1A; 
  position: relative;
  top: -3px;
}

.search-btn:hover {
  background: #B4A9F5; /* 稍微提亮 */
  transform: translateY(-1px);
  box-shadow: 0 7px 0 #1A1A1A;
}

.search-btn:active {
  transform: translateY(4px); /* 物理按压效果 */
  box-shadow: 0 2px 0 #1A1A1A;
}

.icon {
  font-size: 1.5rem;
  filter: drop-shadow(1px 1px 0 rgba(0,0,0,0.1));
}
</style>
