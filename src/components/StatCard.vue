<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  value: {
    type: [String, Number],
    required: true,
  },
  icon: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <article class="stat-card">
    <span class="stat-icon" aria-hidden="true">{{ icon }}</span>
    <div>
      <h3>{{ title }}</h3>
      <p>{{ value }}</p>
    </div>
  </article>
</template>
