<script setup>
const typeIconMap = {
  submit: '🟢',
  quiz: '🟡',
  unlock: '🔵',
}

const props = defineProps({
  activityName: {
    type: String,
    required: true,
  },
  date: {
    type: String,
    required: true,
  },
  type: {
    type: String,
    required: true,
    validator: (value) => ['submit', 'quiz', 'unlock'].includes(value),
  },
})
</script>

<template>
  <article class="activity-item">
    <span aria-hidden="true">{{ typeIconMap[props.type] }}</span>
    <div>
      <h3>{{ activityName }}</h3>
      <p>{{ date }}</p>
    </div>
  </article>
</template>
