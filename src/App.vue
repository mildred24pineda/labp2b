<script setup>
import { ref, onMounted, watch } from 'vue'
const nuevaTarea = ref('')
const tareas = ref([
 { id: 1, texto: 'Aprender Vue.js' },
 { id: 2, texto: 'Construir una app' },
 { id: 3, texto: 'Desplegar con Nginx' }
])

// Cargar tareas desde localStorage al montar
onMounted(() => {
 const guardadas = localStorage.getItem('tareas')
 if (guardadas) {
  try {
   tareas.value = JSON.parse(guardadas)
  } catch (e) {
   console.error('Error parsing tareas desde localStorage', e)
  }
 }
})

// Guardar tareas en localStorage cuando cambian
watch(tareas, (val) => {
 localStorage.setItem('tareas', JSON.stringify(val))
}, { deep: true })

function agregarTarea() {
 if (nuevaTarea.value.trim() === '') return
 tareas.value.push({ id: Date.now(), texto: nuevaTarea.value })
 nuevaTarea.value = ''
}

function eliminarTarea(id) {
 tareas.value = tareas.value.filter(t => t.id !== id)
}
</script>

<template>
 <div class="wrapper">
  <div class="app-box">
   <h1>Mi Lista de Tareas</h1>

   <div class="input-row">
    <input v-model="nuevaTarea" @keyup.enter="agregarTarea" placeholder="Añadir nueva tarea">
    <button class="add" @click="agregarTarea">Agregar</button>
   </div>

   <ul>
    <li v-for="tarea in tareas" :key="tarea.id">
     <span class="texto">{{ tarea.texto }}</span>
     <button class="delete" @click="eliminarTarea(tarea.id)">Eliminar</button>
    </li>
   </ul>
  </div>
 </div>
</template>

<style scoped>
/* Centrar la app en pantalla */
.wrapper {
 display: flex;
 align-items: center;
 justify-content: center;
 min-height: 100vh;
 padding: 16px;
 box-sizing: border-box;
}

/* Caja que encierra la app */
.app-box {
 width: 100%;
 max-width: 480px;
 background: #fff;
 border: 1px solid #e0e0e0;
 border-radius: 8px;
 padding: 20px;
 box-shadow: 0 6px 18px rgba(0,0,0,0.06);
}

h1 {
 margin: 0 0 12px;
 font-size: 1.4rem;
 text-align: center;
}

.input-row {
 display: flex;
 gap: 8px;
 margin-bottom: 12px;
}

input {
 flex: 1;
 padding: 8px 10px;
 border: 1px solid #ccc;
 border-radius: 4px;
}

button {
 padding: 8px 10px;
 border: none;
 border-radius: 4px;
 cursor: pointer;
}

button.add {
 background-color: #2b8aef;
 color: white;
}

ul {
 margin: 0;
 padding: 0;
}

li {
 list-style: none;
 padding: 8px 6px;
 display: flex;
 align-items: center;
 justify-content: space-between;
 border-bottom: 1px solid #f0f0f0;
}

li:last-child {
 border-bottom: none;
}

.texto {
 flex: 1;
 margin-right: 8px;
}

button.delete {
 background: #ff6b6b;
 color: white;
 padding: 6px 8px;
 font-size: 0.85rem;
}
</style>
