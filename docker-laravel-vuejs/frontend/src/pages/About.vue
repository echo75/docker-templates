<template>
  <div class="about">
    <h1>About This App</h1>
    <p>This is a Vue.js + JavaScript frontend running with Vite.</p>
    <p>It connects to a Laravel API backend via Docker Compose.</p>
    
    <div class="info">
      <h2>Stack</h2>
      <ul>
        <li>Vue.js 3</li>
        <li>Vue Router</li>
        <li>Vite</li>
        <li>JavaScript (no TypeScript)</li>
        <li>Axios for API calls</li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'About'
}
</script>

<style scoped>
.about {
  max-width: 800px;
  margin: 0 auto;
}

h1 {
  font-size: 2rem;
  margin: 1rem 0;
  color: #42b983;
}

p {
  font-size: 1.1rem;
  margin: 1rem 0;
  line-height: 1.6;
}

.info {
  margin-top: 2rem;
  padding: 2rem;
  background: #f9f9f9;
  border-radius: 8px;
}

h2 {
  margin-bottom: 1rem;
}

ul {
  list-style-position: inside;
  line-height: 2;
}

li {
  font-size: 1rem;
}
</style>
