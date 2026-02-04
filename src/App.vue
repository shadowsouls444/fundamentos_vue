<!-- Donde se coloca la logica -->
<script setup>

import { ref, computed } from 'vue'

// Asi le indicamos que la variable es reactivo
// El valor reactivo lo que devuelve es un objeto
const counter = ref(0)

const increment = () => {

  // Como ahora es un objeto accedemos a la propiedad value para poder obtener su valor
  counter.value++
}

const decrement = () => {

  counter.value--
}

const resetear = () => {

  counter.value = 0
}

const classCounter = computed(() => {

  if(counter.value === 0){
    return 'neutral'
  }

  if(counter.value > 0){
    return 'positivo'
  }

  if(counter.value < 0){
    return 'negativo'
  }

})

</script>

<!-- Para la estructura HTML -->
<template>
  <h1>Hola Amigo!!</h1>

  <!-- 
    Vue detecta que "counter" es un ref (objeto reactivo)
    Al usarlo en el template, Vue accede automáticamente a counter.value
    Se crea una dependencia reactiva entre este h1 y counter
    Cuando counter.value cambia, Vue vuelve a renderizar SOLO este texto
  -->
   <h1 :class="classCounter">Contador {{ counter }}</h1>
   <button @click="increment()">Incrementar</button>
   <button @click="decrement()">Restar</button>
   <button @click="resetear()">Reiniciar</button>

</template>

<!-- Para los estilos -->
<style>
h1 {
  color: black;
}

.positivo{
  color: green;
}

.negativo{
  color: red;
}

.neutral{
  color: black;
}
</style>
