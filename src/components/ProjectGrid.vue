<template>
  <div class="max-w-6xl mx-auto grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
    <ProjectCard v-for="project in projects" :key="project.title" :project="project" />
  </div>
</template>

<script setup lang="ts">
import ProjectCard from './ProjectCard.vue'

interface Project {
  title: string
  description: string
  tags: string[]
  liveUrl?: string
  detailUrl?: string
}

const projects: Project[] = [
  {
    title: 'Marketplace Platform',
    description: 'E-commerce platform dengan arsitektur mikro layanan dan checkout real-time.',
    tags: ['Vue 3', 'Node.js', 'PostgreSQL', 'Redis'],
    liveUrl: '#',
    detailUrl: '#project-marketplace'
  },
  {
    title: 'Dashboard Analitik',
    description: 'Panel kontrol performa real-time dengan visualisasi data interaktif.',
    tags: ['Nuxt 3', 'D3.js', 'WebSocket', 'Tailwind CSS'],
    liveUrl: '#',
    detailUrl: '#project-dashboard'
  },
  {
    title: 'API Gateway',
    description: 'Service routing otentikasi dan rate-limiting untuk berbagai klien mobile.',
    tags: ['Go', 'Koa', 'Docker', 'NGINX'],
    liveUrl: '#',
    detailUrl: '#project-api-gateway'
  },
]

</script>
