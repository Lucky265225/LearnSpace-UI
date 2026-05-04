<script setup>
import AppNavbar from './components/AppNavbar.vue';
import CourseCard from './components/CourseCard.vue';
import StarCard from './components/StarCard.vue';

import { ref } from 'vue';

const courses = ref([
  {id:"INT250",status:"In Progress",title:"CSS Framework",desc:"Learn how to build responsive and interactive web applications using Vue.js and Tailwind CSS.",prog:72},
  {id:"INT161",status:"In Progress",title:"Object-Oriented Programming",desc:"Practice Java Programming, objetc-oriented design, and software development principles.",prog:58}
])

</script>

<template>
  
  <div class="min-h-screen bg-gray-50 dark:bg-slate-800">
    <AppNavbar/>
    <StarCard/>
    <CourseCard :courses="courses"/>
  </div>

</template>

<style scoped></style>
