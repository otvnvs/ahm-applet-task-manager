<template>
<div class="app-container">
  <header class="view-header">
    <button class="back-btn" @click="goHome">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="15 18 9 12 15 6"></polyline></svg>
    </button>
    <h1 class="view-title">Task Manager</h1>
  </header>

  <main class="content-body">
    <div class="proc-card">
      <div class="proc-header">
        <span class="proc-title">Active Runtimes</span>
        <span class="proc-badge">Live</span>
      </div>
      
      <div class="proc-list">
        <div class="proc-item">
          <div class="proc-meta">
            <span class="name">Application Shell</span>
            <span class="pid">PID: 1024</span>
          </div>
          <span class="status status-running">Active</span>
        </div>
        
        <div class="proc-item">
          <div class="proc-meta">
            <span class="name">Dynamic Router Instance</span>
            <span class="pid">PID: 2048</span>
          </div>
          <span class="status status-running">Active</span>
        </div>
      </div>
    </div>
  </main>
</div>
</template>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const goHome = () => {
  router.push('/home')
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  background-color: #0a0a0c;
  font-family: -apple-system, BlinkMacSystemFont, sans-serif;
  color: #f3f4f6;
}
.view-header {
  display: flex;
  align-items: center;
  padding: 40px 24px 16px 24px;
  border-bottom: 1px solid #16161a;
}
.back-btn {
  background: none;
  border: none;
  color: #8e8e93;
  cursor: pointer;
  padding: 0;
  margin-right: 16px;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
}
.back-btn svg {
  width: 20px;
  height: 20px;
}
.view-title {
  margin: 0;
  font-size: 20px;
  font-weight: 500;
}
.content-body {
  padding: 24px;
}
.proc-card {
  background-color: #16161a;
  border: 1px solid #242429;
  border-radius: 16px;
  padding: 20px;
}
.proc-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.proc-title {
  font-size: 14px;
  font-weight: 500;
  color: #ffffff;
}
.proc-badge {
  font-size: 11px;
  background-color: rgba(48, 209, 88, 0.15);
  color: #30d158;
  padding: 4px 8px;
  border-radius: 8px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
.proc-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.proc-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 14px;
  border-bottom: 1px solid #242429;
}
.proc-item:last-child {
  padding-bottom: 0;
  border-bottom: none;
}
.proc-meta {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.name {
  font-size: 14px;
  color: #f3f4f6;
}
.pid {
  font-size: 11px;
  color: #8e8e93;
}
.status {
  font-size: 12px;
}
.status-running {
  color: #30d158;
}
</style>

