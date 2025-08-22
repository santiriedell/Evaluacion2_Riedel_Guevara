<template>
    <h2>Ejercicio 1</h2>
    <ul>
      <li v-for="(num) in numeros" >
        {{ num }}
      </li>
    </ul>
</template>

<script setup>
const numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
</script>



