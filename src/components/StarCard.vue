<script setup></script>

<template>

    <!-- container for all -->
    <div class="min-h-64 mx-6 rounded-2xl mt-10 bg-indigo-600">
        <!-- container for text -->
        <div class="p-10 space-y-5 text-white">
            <h3>Welcome back, Student 👋</h3>
            <h1 class="font-bold text-4xl">Continue your learning journey today.</h1>
            <p>Track your course, review assignments, and monitor your learning progress in one place.</p>
            <button class="bg-white text-indigo-600 font-medium p-5 rounded-2xl cursor-pointer select-none
                transition hover:scale-110">View My Courses</button>
        </div>
    </div>
    <!-- container for stack -->
    <div class="mt-10 mx-6 gap-10 grid grid-cols-2 md:grid-cols-4">
        <div class="min-h-24 border border-gray-300 rounded-2xl pl-5 flex flex-col justify-center shadow-md
        transition hover:-translate-y-1
        dark:bg-indigo-300">
            <h3 class="text-gray-400 text-lg dark:text-white">Active Courses</h3>
            <h1 class="text-3xl font-bold">3</h1>
        </div>
        <div class="min-h-24 border border-gray-300 rounded-2xl pl-5 flex flex-col justify-center shadow-md
        transition hover:-translate-y-1
        dark:bg-indigo-300">
            <h3 class="text-gray-400 text-lg dark:text-white">Pending Assignments</h3>
            <h1 class="text-3xl font-bold">2</h1>
        </div>
        <div class="min-h-24 border border-gray-300 rounded-2xl pl-5 flex flex-col justify-center shadow-md
        transition hover:-translate-y-1
        dark:bg-indigo-300">
            <h3 class="text-gray-400 text-lg dark:text-white">Completed Tasks</h3>
            <h1 class="text-3xl font-bold">8</h1>
        </div>
        <div class="min-h-24 border border-gray-300 rounded-2xl pl-5 flex flex-col justify-center shadow-md
        transition hover:-translate-y-1
        dark:bg-indigo-300">
            <h3 class="text-gray-400 text-lg dark:text-white">Overall Progress</h3>
            <h1 class="text-3xl font-bold">72%</h1>
        </div>
    </div>

</template>

<style scoped></style>