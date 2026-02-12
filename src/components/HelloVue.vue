<template>
  <div class="hello-component">
    <h2>{{ title }}</h2>
    <p>Este es un componente Vue de ejemplo.</p>
    <div class="features">
      <h3>Características de Vue.js:</h3>
      <ul>
        <li v-for="feature in features" :key="feature.id">
          <strong>{{ feature.name }}:</strong> {{ feature.description }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HelloVue',
  props: {
    title: {
      type: String,
      default: '¡Hola desde Vue.js!'
    }
  },
  data() {
    return {
      features: [
        {
          id: 1,
          name: 'Reactividad',
          description: 'Los datos se actualizan automáticamente en la interfaz'
        },
        {
          id: 2,
          name: 'Componentes',
          description: 'Código reutilizable y modular'
        },
        {
          id: 3,
          name: 'Directivas',
          description: 'v-for, v-if, v-model para manipular el DOM'
        },
        {
          id: 4,
          name: 'SFC',
          description: 'Single File Components con template, script y style'
        }
      ]
    }
  }
}
</script>

<style scoped>
.hello-component {
  background: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  margin: 1rem 0;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

h2 {
  color: #42b883;
  margin-bottom: 1rem;
}

.features {
  text-align: left;
  margin-top: 1rem;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  background: white;
  margin: 0.5rem 0;
  padding: 0.8rem;
  border-left: 4px solid #42b883;
  border-radius: 4px;
}

strong {
  color: #35495e;
}
</style>