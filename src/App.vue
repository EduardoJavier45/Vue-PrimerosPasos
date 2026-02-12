<template>
  <div id="app">
    <header>
      <h1>¡Bienvenido a Vue.js!</h1>
    </header>
    
    <main>
      <div class="container">
        <p>{{ message }}</p>
        <button @click="changeMessage" class="btn">Cambiar Mensaje</button>
        
        <div class="counter-section">
          <h2>Contador: {{ counter }}</h2>
          <button @click="increment" class="btn btn-primary">+</button>
          <button @click="decrement" class="btn btn-secondary">-</button>
        </div>
        
        <!-- Componente de ejemplo -->
        <HelloVue :title="'Componente Vue Ejemplo'" />
      </div>
    </main>
  </div>
</template>

<script>
import HelloVue from './components/HelloVue.vue'

export default {
  name: 'App',
  components: {
    HelloVue
  },
  data() {
    return {
      message: 'Tu aplicación Vue.js está funcionando correctamente!',
      counter: 0
    }
  },
  methods: {
    changeMessage() {
      this.message = '¡Mensaje cambiado! Vue.js está funcionando perfectamente.'
    },
    increment() {
      this.counter++
    },
    decrement() {
      this.counter--
    }
  }
}
</script>

<style scoped>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin: 0;
  padding: 0;
}

header {
  background: linear-gradient(135deg, #42b883, #35495e);
  color: white;
  padding: 2rem 0;
}

h1 {
  margin: 0;
  font-size: 2.5rem;
  font-weight: 300;
}

.container {
  max-width: 800px;
  margin: 2rem auto;
  padding: 2rem;
}

.counter-section {
  margin-top: 2rem;
  padding: 1.5rem;
  border: 2px solid #42b883;
  border-radius: 10px;
  background-color: #f8f9fa;
}

.btn {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 10px 20px;
  margin: 0.5rem;
  border-radius: 5px;
  cursor: pointer;
  font-size: 1rem;
  transition: background-color 0.3s;
}

.btn:hover {
  background-color: #369970;
}

.btn-primary {
  background-color: #007bff;
}

.btn-primary:hover {
  background-color: #0056b3;
}

.btn-secondary {
  background-color: #6c757d;
}

.btn-secondary:hover {
  background-color: #545b62;
}

p {
  font-size: 1.2rem;
  line-height: 1.6;
  margin-bottom: 1rem;
}
</style>