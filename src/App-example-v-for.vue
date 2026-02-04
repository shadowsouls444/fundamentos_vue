<!-- Donde se coloca la logica -->
<script setup>

const name = 'Vue dinamico'
const arrayColores = ["Red", "Blanco", "Negro"]

const activo = false

const objetoPersona = {
  id: 1,
  nombre: "Carlos",
  edad: 45
}

const personas = [
  {
    id: 1,
    nombre: 'Juan Pérez',
    edad: 28,
    email: 'juan.perez@email.com',
    telefono: '3001234567',
    activo: true,
    ciudad: 'Bogotá',
    rol: 'Desarrollador'
  },
  {
    id: 2,
    nombre: 'María Gómez',
    edad: 34,
    email: 'maria.gomez@email.com',
    telefono: '3019876543',
    activo: false,
    ciudad: 'Medellín',
    rol: 'Diseñadora'
  },
  {
    id: 3,
    nombre: 'Carlos Rodríguez',
    edad: 22,
    email: 'carlos.rodriguez@email.com',
    telefono: '3024567890',
    activo: true,
    ciudad: 'Cali',
    rol: 'Estudiante'
  },
  {
    id: 4,
    nombre: 'Ana Martínez',
    edad: 41,
    email: 'ana.martinez@email.com',
    telefono: '3045678901',
    activo: true,
    ciudad: 'Barranquilla',
    rol: 'Project Manager'
  }
]

</script>

<!-- Para la estructura HTML -->
<template>
  <h1>Hola {{ name }}</h1>

  <!-- Se coloca el nombre del elemento y luego se indica en que se array se va a recorrer -->
  <!-- :key -> identificador único que Vue usa para el renderizado -->
  <ul>
    <li v-for="(color, index) in arrayColores" :key="index">{{ index }} - {{ color }}</li>
  </ul>

  <div v-for="persona in personas" :key="persona.id">

    <h4>{{ persona.nombre }}</h4>
    <p>{{ persona.edad }}</p>

  </div>

  <!-- Para recorrer los atributos de un solo objeto -->
  <!-- El segundo parametro no seria el indice si no el nombre de la propiedad -->
  <ul>
    <li v-for="(valor, property, index) in objetoPersona" :key="valor">{{ property }}: {{ valor }} - {{ index }}</li>
  </ul>

  <!-- v-for con v-if -->
  <h1>For con if</h1>
  <div v-if="activo" v-for="persona in personas" :key="persona.id">

    <h4>{{ persona.nombre }}</h4>
    <p>{{ persona.edad }}</p>

  </div>

  <!-- v-for con v-if -->
  <h1>For con if dentro del for (solo edad mayor a 30)</h1>

  <!-- Le hace recorrido v-for pero no le agrega nada -->
  <template v-for="persona in personas" :key="persona.id">
    <li v-if="persona.edad > 30">{{ persona.nombre }} - {{ persona.edad }}</li>
  </template>

</template>

<!-- Para los estilos -->
<style>
h1 {
  color: red;
}
</style>
