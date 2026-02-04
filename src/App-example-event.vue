<!-- Donde se coloca la logica -->
<script setup>

// Metodo
const activar = (message) => {
  console.log(message)
}

</script>

<!-- Para la estructura HTML -->
<template>
  <h1>Hola Amigo!!</h1>

  <!-- Hay varias formas de hacer events -->
  <button v-on:click="activar('Hola izquierda')">Activame izquierda</button>
  <button @click="activar('Hola derecho')">Activame derecho</button>
  <button @click="activar('Hola medio')">Activame medio</button>

</template>

<!-- Para los estilos -->
<style>
h1 {
  color: red;
}
</style>
