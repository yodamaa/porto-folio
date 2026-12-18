<template>
  <article class="group bg-surface-container-low border border-surface-container-high rounded-md overflow-hidden transition-all duration-120 ease-out hover:opacity-[0.9] hover:shadow-sm">
    <div class="p-6">
      <h3 class="font-display text-headline-md font-medium tracking-tight text-on-background mb-2">{{ project.title }}</h3>
      <p class="text-body-md text-on-surface-variant line-clamp-3 mb-6">{{ project.description }}</p>
      <div class="flex flex-wrap gap-2">
        <TechChip v-for="tag in project.tags" :key="tag" :label="tag" />
      </div>
    </div>
    <footer class="p-6 border-t border-surface-container flex items-center justify-between">
      <div class="flex items-center gap-2 text-xs text-on-surface-variant">
        <span class="w-2 h-2 rounded-full bg-success"></span>
        Selesai
      </div>
      <a :href="project.liveUrl" class="text-primary hover:text-primary-container transition-colors duration-120 ease-out font-medium text-sm font-sans">Lihat detail teknis</a>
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
