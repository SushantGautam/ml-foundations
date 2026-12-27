<script setup>
defineProps({ n: { type: Number, required: true } })
const steps = ['Represent', 'Uncertainty', 'Learn', 'Generalise', 'Go nonlinear']
</script>

<template>
  <nav class="steps" aria-label="Lecture progress">
    <span v-for="(s, i) in steps" :key="s" :class="{ on: i + 1 === n, done: i + 1 < n }">{{ i + 1 }} · {{ s }}</span>
  </nav>
</template>

<style scoped>
.steps { display:flex; gap:6px; font-size:11px; font-weight:600; letter-spacing:.04em; text-transform:uppercase; }
span { flex:1; border-top:3px solid #dbe3ef; padding-top:4px; color:#94a3b8; }
.done { border-color:#93c5fd; }
.on { border-color:#2563eb; color:#2563eb; }
</style>
