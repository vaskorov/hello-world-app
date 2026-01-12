<template>
  <div id="app">
    <header>
      <h1>Hello World Application</h1>
    </header>
    <main>
      <div class="container">
        <button @click="fetchMessage" class="btn">Get Message from Backend</button>
        <div v-if="message" class="message">
          <p>{{ message }}</p>
        </div>
        <div v-if="error" class="error">
          <p>{{ error }}</p>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      message: '',
      error: ''
    }
  },
  methods: {
    async fetchMessage() {
      this.error = ''
      this.message = ''
      try {
        const response = await fetch('http://localhost:8080/api/hello')
        if (!response.ok) {
          throw new Error('Failed to fetch message')
        }
        const data = await response.json()
        this.message = data.message
      } catch (err) {
        this.error = 'Error: Make sure the Spring Boot backend is running on port 8080'
        console.error(err)
      }
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

header {
  background: rgba(255, 255, 255, 0.1);
  padding: 2rem;
  text-align: center;
  backdrop-filter: blur(10px);
}

header h1 {
  color: white;
  font-size: 2.5rem;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

main {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.container {
  background: white;
  padding: 3rem;
  border-radius: 15px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  text-align: center;
  min-width: 400px;
}

.btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  padding: 1rem 2rem;
  font-size: 1.1rem;
  border-radius: 8px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  font-weight: bold;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

.btn:active {
  transform: translateY(0);
}

.message {
  margin-top: 2rem;
  padding: 1.5rem;
  background: #d4edda;
  border: 2px solid #28a745;
  border-radius: 8px;
  color: #155724;
}

.message p {
  font-size: 1.3rem;
  font-weight: bold;
}

.error {
  margin-top: 2rem;
  padding: 1.5rem;
  background: #f8d7da;
  border: 2px solid #dc3545;
  border-radius: 8px;
  color: #721c24;
}

.error p {
  font-size: 1rem;
}
</style>
