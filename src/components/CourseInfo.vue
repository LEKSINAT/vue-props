<script setup>
defineProps({
  courseName: {
    type: String,
    required: true,
  },
  instructor: {
    type: String,
    required: true,
  },
  progress: {
    type: Number,
    required: true,
  },
})
</script>

<template>
  <section class="course-card" aria-label="Course information">
    <div>
      <p class="eyebrow">Course</p>
      <h2>{{ courseName }}</h2>
    </div>

    <div class="course-meta">
      <span>Instructor: {{ instructor }}</span>
      <span class="separator" aria-hidden="true">|</span>
      <span>Progress: {{ progress }}%</span>
    </div>

    <div class="progress-track" aria-label="Course progress">
      <span class="progress-fill" :style="{ width: `${progress}%` }"></span>
    </div>
  </section>
</template>
