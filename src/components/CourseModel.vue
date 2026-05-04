<script setup>

defineProps({
    course: Object
})

const emit = defineEmits(['close'])

</script>

<template>

    <div class="fixed inset-0 bg-black/50 flex items-center justify-center" @click="emit('close')">
        <div class="h-auto w-128 bg-white p-6 rounded-xl relative flex flex-col gap-2
        dark:bg-slate-800 dark:text-white" @click.stop>
            <button class="absolute top-2 right-2" @click="emit('close')">
                ✕
            </button>
            
            <h4 class="px-2 py-1 w-fit bg-indigo-200 rounded-full text-indigo-600 font-medium">{{ course.id }}</h4>
            <h2 class="text-2xl font-bold">{{ course.title }}</h2>
            <p class="text-gray-500 dark:text-gray-200">{{ course.desc }}</p>
            <div class="bg-gray-100 rounded-2xl p-3 flex flex-col gap-2 dark:text-black">
                <p class="font-bold">Learning Progress</p>
                <div class="w-full bg-gray-200 rounded-full h-4">
                    <div class="bg-blue-500 h-4 rounded-full" :style="{width: course.prog + '%'}"></div>
                </div>
                <p class="text-gray-400">{{ course.prog }}% completed</p>
            </div>
            <div class="flex justify-end gap-2">
                <button class="px-2 py-1 font-bold border border-gray-300 rounded-lg" 
                @click="emit('close')">Close</button>
                <button class="px-2 py-1 font-bold text-white bg-indigo-600 rounded-lg">Start Learning</button>
            </div>
        </div>
    </div>

</template>

<style scoped></style>