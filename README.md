# Vue.js - Primeros Pasos 🚀

Un proyecto básico de Vue.js 3 configurado con Vite para aprender los fundamentos del framework progresivo de JavaScript.

## 📋 Descripción

Este proyecto es una aplicación web desarrollada con **Vue.js 3** y **Vite** que demuestra las características principales del framework, incluyendo reactividad de datos, componentes, directivas y comunicación entre componentes.

## ✨ Características

### 🛠️ Tecnologías Utilizadas
- **Vue.js 3.5.28** - Framework progresivo de JavaScript
- **Vite 4.5.14** - Build tool moderno y rápido 
- **@vitejs/plugin-vue 4.6.2** - Plugin oficial de Vue para Vite
- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos y responsive
- **JavaScript ES6+** - Sintaxis moderna

### 🎯 Funcionalidades Principales

#### 1. **Reactividad de Datos**
- Variables reactivas que se actualizan automáticamente en la interfaz
- Binding bidireccional de datos
- Actualización de estado en tiempo real

#### 2. **Componentes Interactivos**
- **Contador dinámico**: Botones para incrementar y decrementar valores
- **Cambio de mensajes**: Interacción con eventos de click
- **Componentes reutilizables**: Arquitectura modular

#### 3. **Single File Components (SFC)**
- Estructura organizada con `<template>`, `<script>` y `<style>`
- Estilos scoped para evitar conflictos CSS
- Separación clara de responsabilidades

#### 4. **Sistema de Componentes**
- Comunicación parent-child mediante props
- Componente `HelloVue` como ejemplo de reutilización
- Importación y registro de componentes

#### 5. **Directivas Vue**
- `v-for`: Renderizado de listas dinámicas
- `@click`: Manejo de eventos
- `:key`: Identificación única de elementos
- `:title`: Binding de atributos

## 📁 Estructura del Proyecto

```
CursoFrontEnd/
├── public/                    # Archivos estáticos públicos
├── src/                       # Código fuente de la aplicación
│   ├── components/            # Componentes Vue reutilizables
│   │   └── HelloVue.vue      # Componente de ejemplo con características
│   ├── assets/               # Recursos multimedia y estilos
│   ├── App.vue              # Componente principal de la aplicación
│   └── main.js              # Punto de entrada de la aplicación
├── index.html               # Template HTML base
├── package.json             # Dependencias y scripts del proyecto
├── vite.config.js          # Configuración de Vite
└── README.md               # Documentación del proyecto
```

## 🚀 Instalación y Configuración

### Prerrequisitos
- **Node.js** v18.19.1 o superior
- **npm** 9.2.0 o superior

### Instalación
1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/EduardoJavier45/Vue-PrimerosPasos.git
   cd Vue-PrimerosPasos
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Ejecutar el servidor de desarrollo:**
   ```bash
   npm run dev
   ```

4. **Abrir en el navegador:**
   - Acceder a `http://localhost:3000`
   - La aplicación se recarga automáticamente al hacer cambios

## 🎮 Scripts Disponibles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Inicia el servidor de desarrollo con hot-reload |
| `npm run build` | Construye la aplicación para producción |
| `npm run preview` | Previsualiza el build de producción localmente |

## 🧩 Componentes del Proyecto

### 1. **App.vue** - Componente Principal
- **Estado**: Manejo de `message` y `counter`
- **Métodos**: `changeMessage()`, `increment()`, `decrement()`
- **Características**:
  - Header con gradiente CSS
  - Sección de contador interactivo
  - Integración de componente hijo
  - Estilos modernos y responsive

### 2. **HelloVue.vue** - Componente de Demostración
- **Props**: Recibe `title` del componente padre
- **Data**: Lista de características de Vue.js
- **Características**:
  - Renderizado de lista con `v-for`
  - Documentación interactiva de características
  - Estilos scoped y design atractivo

## 📚 Conceptos de Vue.js Demostrados

### 🔄 **Reactividad**
```javascript
data() {
  return {
    counter: 0,
    message: 'Texto inicial'
  }
}
```

### 🎨 **Template Syntax**
```vue
<template>
  <h1>{{ message }}</h1>
  <button @click="increment">+</button>
</template>
```

### 🔗 **Component Communication**
```vue
<!-- Padre -->
<HelloVue :title="'Mi Título'" />

<!-- Hijo -->
props: {
  title: String
}
```

### 🎯 **Event Handling**
```javascript
methods: {
  increment() {
    this.counter++
  }
}
```

## 🎨 Características de UI/UX

### **Diseño Visual**
- **Gradientes modernos**: Header con colores Vue oficiales
- **Tarjetas interactivas**: Componentes con sombras y border-radius
- **Botones estilizados**: Estados hover y diferentes variantes
- **Tipografía limpia**: Fuente Avenir para una apariencia profesional

### **Responsive Design**
- Layout adaptativo para diferentes tamaños de pantalla
- Contenedor centrado con max-width
- Espaciado consistente y proporcional

### **Interactividad**
- **Feedback visual**: Cambios de color en hover
- **Transiciones suaves**: Efectos CSS para mejor UX
- **Estados reactivos**: Actualizaciones inmediatas en la interfaz

## 🔧 Configuración Técnica

### **Vite Configuration**
```javascript
export default defineConfig({
  plugins: [vue()],
  server: {
    port: 3000,
    open: true
  }
})
```

### **Dependencias Principales**
- **Vue 3**: Framework principal con Composition API
- **Vite**: Build tool con hot module replacement
- **Plugin Vue**: Soporte completo para SFC

## 📖 Casos de Uso

Este proyecto es ideal para:

1. **🎓 Aprender Vue.js**: Conceptos fundamentales y sintaxis básica
2. **🏗️ Prototipado rápido**: Base sólida para proyectos más complejos
3. **📚 Referencia educativa**: Ejemplos prácticos de implementación
4. **🧪 Experimentación**: Entorno controlado para probar características
5. **👥 Workshops y tutoriales**: Material didáctico estructurado

## 🤝 Contribución

Si deseas contribuir al proyecto:

1. Fork el repositorio
2. Crea una branch para tu feature: `git checkout -b feature/nueva-caracteristica`
3. Commit tus cambios: `git commit -m 'Agregar nueva característica'`
4. Push a la branch: `git push origin feature/nueva-caracteristica`
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia ISC. Ver el archivo `package.json` para más detalles.

## 👨‍💻 Autor

**Eduardo Javier**
- GitHub: [@EduardoJavier45](https://github.com/EduardoJavier45)
- Proyecto: [Vue-PrimerosPasos](https://github.com/EduardoJavier45/Vue-PrimerosPasos)

## 📚 Recursos Adicionales

### Documentación Oficial
- [Vue.js 3 Docs](https://vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [Vue SFC Playground](https://play.vuejs.org/)

### Próximos Pasos Sugeridos
1. **Vue Router**: Navegación entre páginas
2. **Pinia**: Gestión de estado global
3. **API Integration**: Consumo de servicios web
4. **Testing**: Vue Test Utils y Vitest
5. **TypeScript**: Tipado estático para mayor robustez

---

⭐ **¡Dale una estrella al proyecto si te fue útil!** ⭐