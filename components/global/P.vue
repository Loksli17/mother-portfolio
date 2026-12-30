
<script setup lang="ts">

    defineProps<{
        text: string,
    }>();

</script>


<template>

    <p class="
        w-[800px] 
        w-1520:w-[600px]
        w-1280:w-full

        text-[26px] 
        w-1520:text-[23px]
        w-640:text-[21px]
    ">
        {{ text }}
    </p>

</template>