<template>
  <input
    :type="type"
    :placeholder="placeholder"
    :value="modelValue"
    @input="$emit('update:modelValue', ($event.target as HTMLInputElement).value)"
    class="w-full rounded-md p-3 border border-outline text-sm text-on-surface bg-surface-container-lowest transition-colors duration-120 ease-out focus:outline-none focus:border-primary focus:shadow-sm"
  />
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface InputProps {
  type?: string
  placeholder?: string
  modelValue?: string
}

const props = withDefaults(defineProps<InputProps>(), {
  type: 'text',
  placeholder: '',
  modelValue: ''
})

defineEmits<{ (e: 'update:modelValue', value: string): void }>()

</script>