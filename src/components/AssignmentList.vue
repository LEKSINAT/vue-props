<script setup>
import AssignmentCard from './AssignmentCard.vue'

defineProps({
  assignments: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section class="panel">
    <div class="section-heading">
      <p class="eyebrow">Upcoming</p>
      <h2>Assignments</h2>
    </div>

    <div class="stack">
      <AssignmentCard
        v-for="assignment in assignments"
        :key="assignment.title"
        :title="assignment.title"
        :due-date="assignment.dueDate"
        :status="assignment.status"
      />
    </div>
  </section>
</template>
