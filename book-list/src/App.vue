<script setup>
import { ref, reactive } from 'vue';

//ref é utilizado para primitivos como números e strings
let count = ref(0);

//reactive para objetos
let courses = reactive( [
  {title: "Javascript"},
  {title: "React"},
  {title: "Vue"}
]);

let newCourse = {};
function addCourse(){
  courses.push(newCourse);
  newCourse = {};
}

</script>

<template>
  <div>
    <h1>Lista de cursos</h1>

<ul>
  <li v-for="course in courses" :key="course.title">
    {{ course.title }}
  </li>
</ul>
<br>
<input v-model="newCourse.title" type="text">
<button @click="addCourse()">Adicionar</button>
</div>
</template>

<style scoped>

</style>
