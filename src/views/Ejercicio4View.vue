<template>
  <div>
    <h2>Ejercicio 4</h2>
    
    <form>
      <input v-model="nuevaCiudad.ciudad" placeholder="Ciudad"/>
      <input v-model="nuevaCiudad.dia" placeholder="Día"/>
      <input v-model="nuevaCiudad.horario" placeholder="Horario"/>
      <input v-model.number="nuevaCiudad.temperatura" placeholder="Temp" />
      <button type="button" @click="agregarCiudad">Agregar</button>
    </form>

    <table border="1">
      <thead>
        <tr>
          <th>Ciudad</th>
          <th>Días</th>
          <th>Horario</th>
          <th>Temperatura</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(dato) in ciudades">
          <td>{{ dato.ciudad }}</td>
          <td>{{ dato.dia }}</td>
          <td>{{ dato.horario }}</td>
          <td>{{ dato.temperatura }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref } from "vue"

const ciudades = ref([
  { ciudad: "San Francisco", dia: "13/6/2025", horario: "20:00 hs", temperatura: 10},
  { ciudad: "Roma", dia: "17/6/2025", horario: "15:00 hs", temperatura: 25},
  { ciudad: "Ushuaia", dia: "22/6/2025", horario: "4:00 hs", temperatura: -5},
  { ciudad: "Brasil", dia: "28/6/2025", horario: "7:00 hs", temperatura: 15},
  { ciudad: "México", dia: "2/7/2025", horario: "12:00 hs", temperatura: 28},
  { ciudad: "Antártida", dia: "10/7/2025", horario: "20:00 hs", temperatura: -7},
  { ciudad: "Mendoza", dia: "12/7/2025", horario: "23:00 hs", temperatura: -1},
])

const nuevaCiudad = ref({ ciudad: "", dia: "", horario: "", temperatura: "" })

function agregarCiudad() {
  ciudades.value.push({ ...nuevaCiudad.value })
  nuevaCiudad.value = { ciudad: "", dia: "", horario: "", temperatura:"" }
}
</script>
