<template>
    <input class="text-center rounded p-1" type="number" :value="modelValue" @input="updateValue" :placeholder="placeholder" />
</template>

<script setup>
    defineProps({ modelValue: Number, placeholder: String })
    const emit = defineEmits(['update:modelValue'])

    function updateValue(event) {
        emit('update:modelValue', Number(event.target.value))
    }
</script>