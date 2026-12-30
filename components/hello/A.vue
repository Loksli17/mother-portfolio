

<script setup lang="ts">

    defineProps<{
        text: string
    }>();

    defineEmits<{
        'click-scroll': [PointerEvent],
    }>()

</script>


<template>

    <button  
        @click="$emit('click-scroll', $event)"
        class=" 
            w-max
            bg-default 
            py-[16px] 
            px-[40px] 
            text-[32px] 
            font-bold
            rounded-[10px]
            hover:bg-default-hover
            transition-all

            w-1520:text-[26px]
            w-1520:px-[32px]

            w-1024:text-[22px]
            w-1024:px-[25px]
            w-1024:py-[8px]
        "
    > 
        {{ text }} 
    </button>

</template>