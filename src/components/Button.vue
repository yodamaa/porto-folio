<template>
  <button :type="type" :class="buttonClasses">
    <slot />
  </button>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface ButtonProps {
  type?: 'button' | 'submit' | 'reset'
  variant?: 'primary' | 'secondary' | 'outline'
}

const props = withDefaults(defineProps<ButtonProps>(), {
  type: 'button',
  variant: 'primary'
})

const buttonClasses = computed(() => {
  const base = 'inline-flex items-center justify-center px-6 py-3 rounded-sm font-medium text-sm transition-all duration-120 ease-out cursor-pointer'
  if (props.variant === 'primary') {
    return `${base} bg-primary text-on-primary hover:bg-primary-container shadow-sm`
  }
  if (props.variant === 'secondary') {
    return `${base} bg-surface-container-high text-on-surface hover:bg-surface-dim`
  }
  return `${base} border border-outline-variant text-on-surface hover:bg-surface-container`
})
</script>
