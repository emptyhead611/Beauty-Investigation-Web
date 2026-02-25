<template>
  <div class="user-manager" :class="{ 'show-right': hasSubmitted }">
    <!-- 左侧表单区域，通过padding-right留出右侧空间 -->
    <div class="left-section">
      <div class="form-wrapper">
        <Questionare @submitted="handleSubmit" />
      </div>
    </div>

    <!-- 右侧面板（滑入） -->
    <transition name="slide">
      <div v-if="hasSubmitted" class="right-section">
        <div class="right-content">
          <BeautyChart :data="users" />
          <UserTable :users="users" />
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Questionare from './Questionare.vue'
import UserTable from './UserTable.vue'
import BeautyChart from './BeautyChart.vue'

const hasSubmitted = ref(false)
const users = ref([])

const fetchUsers = async () => {
  try {
    const response = await fetch('http://localhost:5000/api/users')
    if (response.ok) {
      users.value = await response.json()
    } else {
      console.error('获取用户列表失败')
    }
  } catch (error) {
    console.error('获取用户列表出错', error)
  }
}

const handleSubmit = () => {
  hasSubmitted.value = true
  fetchUsers()
}

onMounted(() => {
  fetchUsers()
})
</script>

<style lang="less" scoped>
.user-manager {
  position: relative;
  width: 100%;
  min-height: 600px;
  background: transparent;
  transition: padding-right 0.6s cubic-bezier(0.25, 0.1, 0.25, 1);

  .left-section {
    width: 100%;
    padding-right: 0;
    transition: padding-right 0.6s cubic-bezier(0.25, 0.1, 0.25, 1);

    .form-wrapper {
      max-width: 480px;
      margin: 0 auto;
      background: #ffffff;
      border-radius: 24px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.02), 0 8px 24px rgba(0, 0, 0, 0.03);
      padding: 40px 32px;
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.2);
    }
  }

  // 提交后左侧增加右内边距，为右侧面板腾出空间
  &.show-right .left-section {
    padding-right: 440px; // 略大于右侧宽度，留出间隙
  }

  .right-section {
    position: absolute;
    top: 0;
    right: 0;
    width: 420px;
    height: 100%;
    pointer-events: auto;
    z-index: 10;

    .right-content {
      background: #ffffff;
      border-radius: 24px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.04), 0 8px 24px rgba(0, 0, 0, 0.05);
      padding: 32px 24px;
      height: 100%;
      overflow-y: auto;
      border: 1px solid rgba(255, 255, 255, 0.3);
      backdrop-filter: blur(10px);
      display: flex;
      flex-direction: column;
      gap: 32px;
    }
  }
}

// 滑入动画
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.6s cubic-bezier(0.25, 0.1, 0.25, 1);
}
.slide-enter-from {
  transform: translateX(100%);
}
.slide-leave-to {
  transform: translateX(100%);
}
.slide-enter-to,
.slide-leave-from {
  transform: translateX(0);
}
</style>