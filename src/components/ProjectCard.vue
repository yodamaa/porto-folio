<template>
  <article class="bg-surface-container-low rounded-md overflow-hidden transition-colors duration-150 ease-out hover:bg-surface-dim">
    <div class="p-6">
      <h3 class="font-display text-headline-md font-medium tracking-tight text-on-background mb-2">{{ project.title }}</h3>
      <p class="text-body-md text-on-surface-variant line-clamp-3 mb-4">{{ project.description }}</p>
      <div class="flex flex-wrap gap-2">
        <TechChip v-for="tag in project.tags" :key="tag" :label="tag" />
      </div>
    </div>
    <footer class="p-4 flex items-center justify-between text-xs text-on-surface-variant">
      <span>Lihat detail teknis</span>
    </footer>
  </article>
</template>

<script setup lang="ts">
import TechChip from './TechChip.vue'

interface Project {
  title: string
  description: string
  tags: string[]
  liveUrl?: string
}

defineProps<{ project: Project }>()
</script>
