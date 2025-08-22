<template>
  <div class="alumnos-container">
    <h1>Ejercicio 2</h1>

    <input
      type="text"v-model="nuevoAlumno" placeholder="Nombre del alumno"/>
    <button @click="agregarAlumno">Agregar</button>

    <h2>Lista de Alumnos</h2>
    <ul>
      <li v-for="(alumno) in alumnos">
        {{ alumno }}
      </li>
    </ul>
  </div>
</template>


<script setup>
import { ref } from 'vue';

const nuevoAlumno = ref('');
const alumnos = ref([]);

const agregarAlumno = () => {
  alumnos.value.length < 5 && alumnos.value.push(nuevoAlumno.value);
  nuevoAlumno.value = '';
};
</script>