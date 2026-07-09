<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-weather-key-123' // build variant 3
const html = ref('<b>Weather</b>')
const tags = ref('')
</script>

<template>
  <main>
    <h1>Weather</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="tags" placeholder="tags" />
  </main>
</template>
