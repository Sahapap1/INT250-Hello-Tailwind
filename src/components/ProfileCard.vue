<script setup>
defineProps([
    "profileimg",
    "background",
    "name",
    "subHeading",
    "followers",
    "following",
    "projects",
    "facebookLink",
    "igLink",
    "githubLink"
]);
</script>

<template>
    <!-- Card -->
    <div class="bg-white shadow-lg rounded-2xl min-w[320px] overflow-hidden text-center hover:-translate-y-3 duration-200 ease-in-out">
        <!-- Image Header / Profile Picture -->
        <div class="relative min-h-32 bg-cover bg-center" :style="'background-image: url(' + background + ')'">
            <img :src="profileimg" alt="Profile Image" class="inline-block w-32 h-32 rounded-full object-center object-cover border-6 border-white absolute 
            top-full left-1/2 transform -translate-1/2">
        </div>

        <!-- Subheading -->
        <div class="px-6 pt-20 pb-2 ">
            <h2 class="font-bold text-gray-800 text-2xl mb-2">
                {{ name }}
            </h2>
            <h3 class="text-gray-600 text-lg ">
                {{ subHeading }}
            </h3>
        </div>

        <!-- Social -->
        <div class="px-6 pt-2 pb-6 flex justify-center gap-4">
            <a class="cursor-pointer p-1 rounded-full hover:bg-gray-200 h-9 w-9 flex justify-center items-center" :href="facebookLink"  target="_blank">
                <i class="fa-brands fa-facebook text-2xl"></i>
            </a>
            <a class="cursor-pointer p-1 rounded-full hover:bg-gray-200 h-9 w-9 flex justify-center items-center" :href="igLink " target="_blank">
                <i class="fa-brands fa-instagram text-2xl"></i>
            </a>
            <a class="cursor-pointer p-1 rounded-full hover:bg-gray-200 h-9 w-9 flex justify-center items-center" :href="githubLink"  target="_blank">
                <i class="fa-brands fa-github text-2xl"></i>
            </a>
        </div>

        <!-- Stats -->
        <div class="p-6 border-t border-gray-200 flex items-center justify-center gap-6">
            <!-- Followers -->
            <div>
                <h4 class="text-gray-600 text-sm ">Followers</h4>
                <p class="font-bold text-gray-800 text-2xl">{{ followers }}</p>
            </div>
            <!-- Following -->
            <div>
                <h4 class="text-gray-600 text-sm ">Following</h4>
                <p class="font-bold text-gray-800 text-2xl">{{ following }}</p>
            </div>

            <!-- Project -->
            <div>
                <h4 class="text-gray-600 text-sm ">Project</h4>
                <p class="font-bold text-gray-800 text-2xl">{{ projects }}</p>
            </div>
        </div>
    </div>
</template>

<style scoped></style>