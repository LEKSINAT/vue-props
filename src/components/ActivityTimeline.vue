<script setup>
import ActivityItem from './ActivityItem.vue'

defineProps({
  activities: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section class="panel">
    <div class="section-heading">
      <p class="eyebrow">Recent</p>
      <h2>Activities</h2>
    </div>

    <div class="timeline">
      <ActivityItem
        v-for="activity in activities"
        :key="`${activity.activityName}-${activity.date}`"
        :activity-name="activity.activityName"
        :date="activity.date"
        :type="activity.type"
      />
    </div>
  </section>
</template>
