<script setup>
defineProps({
  fullName: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <header class="app-header">
    <div class="brand">
      <span class="brand-mark">VL</span>
      <span>Vue Lab</span>
    </div>

    <h1>Vue.js Props Practice Lab Dashboard</h1>

    <div class="header-actions" aria-label="Header actions">
      <button class="icon-button" type="button" aria-label="Notifications">🔔</button>
      <span class="student-chip">{{ fullName }}</span>
    </div>
  </header>
</template>
