<script setup>
import { ref } from 'vue';
import CourseModel from './CourseModel.vue';
import ToastNotification from './ToastNotification.vue';

defineProps({
    courses : Array
})

const open = ref(false)
const selectedCourse = ref(null)

const show = ref(false)


function openModal(course){
    selectedCourse.value = course
    open.value = true
}


function openToast(){
    show.value = true
    setTimeout(() => {
        show.value = false
    }, 2000);
}

</script>

<template>

    <!-- container for all -->
    <div class="mt-10 pb-5 mx-6">
        <!-- title -->
        <div>
            <h2 class="text-3xl font-bold dark:text-white">My Courses</h2>
            <p class="text-gray-400">Review your course progress and assignment status.</p>
        </div>
        <!--All cards -->
        <div class="mt-5 grid grid-cols-1 md:grid-cols-2 gap-10">
            <!-- card -->
            <div v-for="course in courses"
            class="border border-gray-300 p-5 rounded-2xl flex flex-col gap-3 dark:text-white">
                <!-- subject id + status -->
                <div class="flex justify-between">
                    <h4 class="px-2 py-1 bg-indigo-200 rounded-full text-indigo-600 font-medium">{{ course.id }}</h4>
                    <h4 class="px-2 py-1 bg-amber-200 rounded-full text-amber-600 font-medium">{{ course.status }}</h4>
                </div>
                <!-- subject name -->
                <h3 class="text-3xl font-bold">{{ course.title }}</h3>
                <!-- description -->
                <p class="text-gray-400">{{ course.desc }}</p>
                <!-- progress -->
                <div class="flex flex-col gap-2">
                    <div class="flex justify-between">
                        <p>Progress</p>
                        <p>{{ course.prog }} %</p>
                    </div>
                    <div>
                        <div class="w-full bg-gray-200 rounded-full h-4">
                            <div class="bg-blue-500 h-4 rounded-full" :style="{width: course.prog + '%'}"></div>
                        </div>
                    </div>
                </div>
                <!-- buttons -->
                <div class="flex gap-5 font-medium">
                    <button class="p-3 bg-indigo-600 text-white rounded-2xl 
                    transition hover:scale-110"
                    @click="openModal(course)">View Course Details</button>
                    <button class="p-3 border border-gray-300 rounded-2xl 
                    transition hover:scale-110"
                    @click="openToast()">Submit Assignment</button>
                </div>
            </div>
            <!-- Show Modal -->
            <CourseModel v-if="open" :course="selectedCourse" @close="open = false"/>
            <!-- Toast Submit -->
            <Transition
            enter-active-class="transition duration-300 ease-out"
            enter-from-class="opacity-0 translate-y-3"
            enter-to-class="opacity-100 translate-y-0"
            leave-active-class="transition duration-300 ease-in"
            leave-from-class="opacity-100 translate-y-0"
            leave-to-class="opacity-0 translate-y-3"
            >
                <ToastNotification v-if="show"/>
            </Transition>
        </div>
    </div>

    

</template>

<style scoped></style>