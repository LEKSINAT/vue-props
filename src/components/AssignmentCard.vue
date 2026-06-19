<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  dueDate: {
    type: String,
    required: true,
  },
  status: {
    type: String,
    required: true,
    validator: (value) => ['pending', 'completed'].includes(value),
  },
})
</script>

<template>
  <article class="assignment-card" :class="status">
    <span class="assignment-icon" aria-hidden="true">
      {{ status === 'completed' ? '✔' : '⏳' }}
    </span>

    <div>
      <h3>{{ title }}</h3>
      <p v-if="status === 'pending'">Due {{ dueDate }}</p>
      <p v-else>Completed</p>
    </div>

    <strong>{{ status }}</strong>
  </article>
</template>
