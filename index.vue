<template>
<div class="app-container">
  <header class="view-header">
    <button class="back-btn" @click="goHome">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="15 18 9 12 15 6"></polyline></svg>
    </button>
    <h1 class="view-title">Task Manager</h1>
  </header>

  <main class="content-body">
    <div class="state-card">
      <h3>Global State Controller</h3>
      <div class="input-group">
        <label>Mutate User Name Profile:</label>
        <input v-model="localName" type="text" placeholder="Type new name..." @input="updateGlobalName" />
      </div>
    </div>

    <div class="state-card">
      <h3>Active State Variables</h3>
      <p>Current Shared Identity: <strong>{{ globalState.state.user.name }}</strong></p>
    </div>
  </main>
</div>
</template>

<script setup>
import { ref, inject } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()

// FIXED: Inject the unified application state instance from the parent tree provider context
const globalState = inject('globalState')
const localName = ref(globalState.state.user.name)

const updateGlobalName = () => {
  globalState.actions.setUserName(localName.value)
}

const goHome = () => {
  router.push('/home')
}
</script>

<style scoped>
/* Leave your existing styles exactly the same */
.app-container { min-height: 100vh; background-color: #0a0a0c; color: #f3f4f6; }
.view-header { display: flex; align-items: center; padding: 40px 24px 16px 24px; border-bottom: 1px solid #16161a; }
.back-btn { background: none; border: none; color: #8e8e93; width: 24px; height: 24px; margin-right: 16px; }
.view-title { margin: 0; font-size: 20px; font-weight: 500; }
.content-body { padding: 24px; display: flex; flex-direction: column; gap: 16px; }
.state-card { background-color: #16161a; border: 1px solid #242429; border-radius: 16px; padding: 20px; }
.state-card h3 { margin: 0 0 14px 0; font-size: 14px; color: #8e8e93; text-transform: uppercase; }
input { width: 100%; background-color: #0a0a0c; border: 1px solid #242429; border-radius: 10px; padding: 12px; color: #ffffff; box-sizing: border-box; }
</style>

