<template>
    <p class="text-center"><strong>{{ resultado }}</strong></p>
</template>

<script setup>
    defineProps({ resultado: [Number, String] })
</script>