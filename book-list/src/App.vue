<script setup>
import { ref } from 'vue';

//ref é utilizado para primitivos como números e strings
let count = ref(0);

function increase (){
  count.value++; //o valor da variável fica dentro do value
}
function decrease (){
  count.value--;
}

console.log(count)
console.log(count.value)

</script>

<template>
  <div>
<h1>{{count}}</h1>
<button @click="increase">Adicionar + 1</button>
<button @click="decrease">Diminuir - 1</button>
  </div>
 
</template>

<style scoped>

</style>
