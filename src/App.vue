<script setup>
import { ref } from 'vue'
import Header from './components/Header.vue'
import CourseInfo from './components/CourseInfo.vue'
import StatsSection from './components/StatsSection.vue'
import StudentProfile from './components/StudentProfile.vue'
import AssignmentList from './components/AssignmentList.vue'
import ActivityTimeline from './components/ActivityTimeline.vue'
import Footer from './components/Footer.vue'

const student = ref({
  avatar: 'https://placehold.co/150',
  fullName: 'Alex Morgan',
  email: 'alex.m@edu.com',
  batch: '2026-A',
  track: 'Frontend Development',
})

const course = ref({
  courseName: 'Frontend Frameworks (Vue 3)',
  instructor: 'Prof. Evans',
  progress: 60,
})

const stats = ref([
  {
    title: 'Lessons Completed',
    value: '12 / 20',
    icon: '📘',
  },
  {
    title: 'Exercises Done',
    value: '8 / 10',
    icon: '📝',
  },
  {
    title: 'Current Score',
    value: '92%',
    icon: '🎯',
  },
  {
    title: 'Attendance Rate',
    value: '95%',
    icon: '📅',
  },
])

const assignments = ref([
  {
    title: 'Composition API Quiz',
    dueDate: 'June 10',
    status: 'completed',
  },
  {
    title: 'Props Lab Exercise',
    dueDate: 'June 15',
    status: 'pending',
  },
])

const activities = ref([
  {
    activityName: 'Submitted Exercise',
    date: '2 mins ago',
    type: 'submit',
  },
  {
    activityName: 'Quiz Completed',
    date: '1 hour ago',
    type: 'quiz',
  },
  {
    activityName: 'Unlocked Props Module',
    date: 'Yesterday',
    type: 'unlock',
  },
])
</script>

<template>
  <div class="dashboard-shell">
    <Header :full-name="student.fullName" />

    <main class="dashboard">
      <CourseInfo
        :course-name="course.courseName"
        :instructor="course.instructor"
        :progress="course.progress"
      />

      <StatsSection :stats="stats" />

      <section class="work-grid" aria-label="Student dashboard details">
        <StudentProfile
          :avatar="student.avatar"
          :full-name="student.fullName"
          :email="student.email"
          :batch="student.batch"
          :track="student.track"
        />

        <AssignmentList :assignments="assignments" />

        <ActivityTimeline :activities="activities" />
      </section>
    </main>

    <Footer />
  </div>
</template>
