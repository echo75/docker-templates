<template>
  <div class="home">
    <h1>Welcome to Vue.js + Laravel</h1>
    <p>Your frontend is running with Vue 3 and Vite.</p>
    
    <div class="api-section">
      <h2>API Test</h2>
      <button @click="fetchApi">Check API Status</button>
      <p v-if="apiMessage" class="response">{{ apiMessage }}</p>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'Home',
  data() {
    return {
      apiMessage: ''
    }
  },
  methods: {
    async fetchApi() {
      try {
        const response = await axios.get('http://localhost:8080/api')
        this.apiMessage = `✓ API Response: ${response.data.message}`
      } catch (error) {
        this.apiMessage = `✗ API Error: ${error.message}`
      }
    }
  }
}
</script>

<style scoped>
.home {
  text-align: center;
}

h1 {
  font-size: 2.5rem;
  margin: 1rem 0;
  color: #42b983;
}

p {
  font-size: 1.1rem;
  margin: 1rem 0;
  color: #666;
}

.api-section {
  margin-top: 2rem;
  padding: 2rem;
  background: #f5f5f5;
  border-radius: 8px;
}

button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

button:hover {
  background-color: #369970;
}

.response {
  margin-top: 1rem;
  padding: 1rem;
  background: white;
  border-left: 4px solid #42b983;
  text-align: left;
}
</style>
