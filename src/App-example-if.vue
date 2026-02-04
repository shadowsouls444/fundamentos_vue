<!-- Donde se coloca la logica -->
<script setup>

const name = 'Vue dinamico'
const color = "color: blue"
const arrayColores = ["Red", "Blanco", "Negro"]
const activo = false

</script>

<!-- Para la estructura HTML -->
<template>  
  <h1>Hola {{ name }}</h1>

  <!-- Aqui se aplica property binding -->
  <!-- Hay dos formas de hacerlo -->

  <!--<h2 v-bind:style="color"> Soy azul</h2>-->
  <h2>{{ arrayColores }}</h2>
  <h2 :style="color"> Soy azul</h2>
  <h2 :style="`color: ${arrayColores[0]}`"> Soy azul</h2>

  <!-- Ejemplo de directivas (con v-if) -->
  <h2 v-if="activo">Estoy activo</h2>
  <h2 v-if="!activo">Estoy inactivo</h2>

  <!-- Usando else -->
  <h2 v-if="activo">Estoy activo</h2>
  <h2 v-else>Estoy inactivo</h2>

    <!-- Usando else if -->
  <h2 v-if="activo === true">Estoy activo</h2>
  <h2 v-else-if="activo === false">Estoy inactivo</h2>
  <h2 v-else>Estoy indeciso</h2>

  <h2>
    {{ activo ? 'Estoy activo' : 'Estoy inactivo' }}
  </h2>

  <!-- Cuando activo es true se muestra -->
  <h2 v-show="activo">Estoy activo v-show</h2>
</template>

<!-- Para los estilos -->
<style>
h1 {
  color: red;
}
</style>
