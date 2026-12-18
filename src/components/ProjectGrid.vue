<template>
  <section class="max-w-6xl mx-auto px-5 md:px-8 py-12">
    <div class="space-y-8">
      <h2 class="font-display text-headline-lg font-medium text-on-background">Studi Kasus Proyek</h2>
      <p class="text-body-md text-on-surface-variant max-w-2xl">Berikut adalah beberapa kasus proyek terakhir saya.</p>
      <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <ProjectCard
          v-for="project in projects"
          :key="project.title"
          :project="project"
          class="group bg-surface-container-low rounded-md overflow-hidden transition-colors duration-150 ease-out hover:bg-surface-dim"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import ProjectCard from './ProjectCard.vue'

interface Project {
  title: string
  description: string
  tags: string[]
  liveUrl?: string
}

const projects: Project[] = [
  {
    title: 'Marketplace Platform',
    description: 'E-commerce platform dengan arsitektur mikro layanan dan checkout real-time.',
    tags: ['Vue 3', 'Node.js', 'PostgreSQL', 'Redis']
  },
  {
    title: 'Dashboard Analitik',
    description: 'Panel kontrol performa real-time dengan visualisasi data interaktif.',
    tags: ['Nuxt 3', 'D3.js', 'WebSocket', 'Tailwind CSS']
  },
  {
    title: 'API Gateway',
    description: 'Service routing otentikasi dan rate-limiting untuk berbagai klien mobile.',
    tags: ['Go', 'Koa', 'Docker', 'NGINX']
  },
]
</script>
