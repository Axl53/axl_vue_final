<template>
  <footer class="bg-dark text-white text-center py-3">
    <div>{{ text }} — <small>Made for gamers</small></div>
  </footer>
</template>

<script setup>
import { defineProps } from 'vue'
const { text } = defineProps({ text: { type: String, default: '' } })
</script>
