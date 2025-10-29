<template>
    <select class="text-center mt-3 mb-3 rounded p-2" :value="modelValue" @change="event => emit('update:modelValue', event.target.value)">
        <option value="+">Adição (+)</option>
        <option value="-">Subtração (-)</option>
        <option value="*">Multiplicação (*)</option>
        <option value="/">Divisão (/)</option>
    </select>
</template>

<script setup>
    defineProps({ modelValue: String })
    const emit = defineEmits(['update:modelValue'])
</script>