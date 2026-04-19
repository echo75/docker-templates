<template>
  <div class="container">
    <h1>Vue.js Frontend</h1>
    <p>{{ message }}</p>
    <button @click="fetchBackend">Get Backend Status</button>
    <div v-if="status" class="status">
      <p>{{ status }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const message = ref('Connected to Express + MongoDB backend')
const status = ref('')

const fetchBackend = async () => {
  try {
    const response = await axios.get('http://localhost:4000/api/health')
    status.value = JSON.stringify(response.data, null, 2)
  } catch (error) {
    status.value = 'Error: ' + error.message
  }
}
</script>

<style scoped>
.container {
  padding: 40px;
  text-align: center;
  font-family: Arial, sans-serif;
}

button {
  padding: 10px 20px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #359268;
}

.status {
  margin-top: 20px;
  padding: 10px;
  background-color: #f0f0f0;
  border-radius: 4px;
  text-align: left;
  white-space: pre-wrap;
  font-family: monospace;
}
</style>
