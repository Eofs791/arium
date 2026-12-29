<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import { saberFrames } from '../../assets/saberFrames';

const currentFrame = ref(0);
let timer: number | undefined

onMounted(() => {
    timer = window.setInterval(() => {
        currentFrame.value = (currentFrame.value + 1) % saberFrames.length
    }, 3000)
})

onUnmounted(() => {
    clearInterval(timer)
})
</script>

<template>
    <pre class="text-[10px] leading-[14px] tracking-normal">{{ saberFrames[currentFrame] }}</pre>
</template>