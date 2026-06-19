<script setup>
defineProps({
  avatar: {
    type: String,
    required: true,
  },
  fullName: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
  },
  batch: {
    type: String,
    required: true,
  },
  track: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <aside class="panel profile-card">
    <img :src="avatar" :alt="`${fullName} avatar`" />
    <h2>{{ fullName }}</h2>
    <p>{{ email }}</p>

    <dl class="profile-details">
      <div>
        <dt>Batch</dt>
        <dd>{{ batch }}</dd>
      </div>
      <div>
        <dt>Track</dt>
        <dd>{{ track }}</dd>
      </div>
    </dl>
  </aside>
</template>
