<template>
    <section class="bg-white dark:bg-[#141414] flex flex-col h-full flex-grow">
        <div id="projects-card"
        class="mx-auto max-w-4xl flex flex-col flex-1 h-full w-full py-8 px-2 md:px-0 justify-start md:justify-center">
        <br>
        <div id="projects-card"
        class="mx-auto max-w-4xl flex flex-col flex-1 h-full w-full py-8 px-2 md:px-0 justify-start md:justify-center">
        <h1 class="text-dark font-bold dark:text-white text-2xl md:text-4xl">Certificates</h1>
        <br>
        <!-- Wrapper Grid -->
        <div class="pt-5 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="pt in cert" :key="pt.id" class="flex flex-col h-full">
                <div
                class="flex flex-col w-full h-full border-2 border-gray-200 dark:border-light rounded shadow-sm">
                <!-- Image on top -->
                <img alt="" aria-hidden="true"
                class="w-full object-cover cursor-pointer hover:opacity-90 transition" :src="pt.img"
                @click="openImage(pt.img)" />
                
                <!-- Content below -->
                <!-- <div class="p-4 flex flex-col flex-grow space-y-3">   
                <p class="text-dark dark:text-white flex-grow">{{ pt.description }}</p>
                </div> -->
    </div>
</div>
</div>

<br>
</div>
</div>
<div v-if="showImage" class="fixed inset-0 z-50 flex items-center justify-center bg-black bg-opacity-80"
@click.self="closeImage">
<div class="relative max-w-4xl w-full p-4">
    <button class="absolute top-2 right-2 text-white text-2xl font-bold" @click="closeImage">
        ✕
    </button>
    <img :src="activeImage" alt="Preview" class="w-full h-auto rounded shadow-lg" />
</div>
</div>
</section>
</template>

<script>
import { projects, cert } from '../data/MyProjects'

export default {
    data() {
        return {
            projects,
            cert,
            showImage: false,
            activeImage: null
        };
    },
    methods: {
        openImage(img) {
            this.activeImage = img
            this.showImage = true
        },
        closeImage() {
            this.showImage = false
            this.activeImage = null
        }
    }
}
</script>