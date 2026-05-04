<script setup>
import UserDropdown from './UserDropdown.vue';


import { ref } from 'vue';


const isOpen = ref(false);

</script>

<template>

    <header class="sticky top-0 z-30 border-b border-slate-200 bg-white/90 backdrop-blur 
    dark:border-slate-800 dark:bg-slate-900/90">
        <!-- Naigiation -->
        <nav class="mx-auto flex items-center justify-between px-6 py-4">
            <!-- Logo -->
            <a href="" class="flex items-center gap-3">
                <div class="flex h-10 w-10 items-center justify-center rounded-2xl bg-indigo-600 text-sm font-bold text-white shadow-sm">
                    LS
                </div>
                <div>
                    <h1 class="text-lg font-bold leading-tight dark:text-white">LearnSpace</h1>
                    <p class="text-sx text-gray-500">Student Dashboard</p>
                </div>
            </a>
            <!-- Desktop menu -->
            <ul class="hidden md:flex">
                <li class="flex gap-10 text-gray-500 font-medium dark:text-white">
                    <a href="" class="transition hover:text-indigo-600">Dashboard</a>
                    <a href="" class="transition hover:text-indigo-600">Course</a>
                    <a href="" class="transition hover:text-indigo-600">Assignments</a>
                    <a href="" class="transition hover:text-indigo-600">Progress</a>
                </li>
            </ul>
            <!-- container Profile + Student -->
            <div class="hidden md:flex gap-3 items-center px-2 py-1 border border-gray-300 rounded-2xl shadow-sm cursor-pointer select-none
                transition hover:border-indigo-600"
                @click="isOpen = !isOpen">
                <div class="bg-indigo-200 h-8 w-8 p-1 rounded-4xl text-center text-indigo-800 font-bold">ST</div>
                <h2 class="dark:text-white">Student</h2>
                <div class="dark:text-white">▼</div>
                <!-- dropdown -->
                <UserDropdown v-if="isOpen" class="absolute top-20"/>
            </div>
        </nav>
    </header>

</template>

<style scoped></style>