<template>
  <span class="inline-flex items-center gap-1 rounded-sm px-3 py-1.5 text-mono-xs text-on-surface-variant bg-surface-variant font-medium text-xs">{{ label }}</span>
</template>

<script setup lang="ts">
defineProps<{ label: string }>()
</script>
