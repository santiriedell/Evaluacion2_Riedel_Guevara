<template>
  <div>
    <h2>Ejercicio 3</h2>
    <table border="1px">
        <tr>
          <th>Ciudad</th>
          <th>Días</th>
          <th>Horario</th>
          <th>Temperatura</th>
        </tr>
        <tr v-for="(dato) in ciudades">
          <td>{{ dato.ciudad }}</td>
          <td>{{ dato.dia }}</td>
          <td>{{ dato.horario }}</td>
          <td>{{ dato.temperatura }}</td>
        </tr>
    </table>
  </div>
</template>

<script setup>
import { ref } from "vue"

const ciudades = ref([
  { ciudad: "San Francisco", dia: "13/6/2025", horario: "20:00 hs", temperatura: 10 },
  { ciudad: "Roma", dia: "17/6/2025", horario: "15:00 hs", temperatura: 25 },
  { ciudad: "Ushuaia", dia: "22/6/2025", horario: "4:00 hs", temperatura: -5 },
  { ciudad: "Brasil", dia: "28/6/2025", horario: "7:00 hs", temperatura: 15 },
  { ciudad: "México", dia: "2/7/2025", horario: "12:00 hs", temperatura: 28 },
  { ciudad: "Antártida", dia: "10/7/2025", horario: "20:00 hs", temperatura: -7 },
  { ciudad: "Mendoza", dia: "12/7/2025", horario: "23:00 hs", temperatura: -1 },
])
</script>
