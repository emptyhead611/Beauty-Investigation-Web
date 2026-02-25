<template>
  <div id="app">
    <UserManager />
  </div>
</template>

<script setup>
import UserManager from './components/UserManager.vue'
</script>

<style lang="less">
/* 全局样式：字体、背景、盒模型 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #f5f7fa;
  color: #1d1d1f;
  line-height: 1.5;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

#app {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
}
</style>