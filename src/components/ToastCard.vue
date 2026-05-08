<template>
  <Transition name="toast">
    <div class="toast-card" v-if="show">
      <div class="toast-content">
        <span class="toast-icon">⚠️</span>
        <p>{{ message }}</p>
      </div>
    </div>
  </Transition>
</template>

<script setup lang="js">
defineProps({
  show: Boolean,
  message: { type: String, default: '请输入搜索内容后再试' }
});
</script>

<style scoped>
.toast-card {
  position: fixed;
  top: 40%;
  left: 50%;
  transform: translateX(-50%);
  z-index: 10000;
  
  /* image_0.png 卡通风格 */
  background: #E0DCD5; 
  border: 4px solid #1A1A1A;
  box-shadow: 0 8px 0 rgba(0, 0, 0, 0.2); 
  padding: 16px 32px;
  border-radius: 16px;
  min-width: 300px;
}

.toast-content {
  display: flex;
  align-items: center;
  gap: 12px;
  color: #1A1A1A;
  font-family: 'Quicksand', sans-serif;
  font-weight: 700;
}

.toast-icon {
  font-size: 1.2rem;
}

/* 动画：滑入并迅速滑出 */
.toast-enter-active {
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.toast-leave-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 1, 1);
}

.toast-enter-from {
  opacity: 0;
  transform: translate(-50%, 20px); /* 从下方滑入 */
}

.toast-leave-to {
  opacity: 0;
  transform: translate(-50%, -40px); /* 向上迅速消失 */
}
</style>
