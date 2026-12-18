<template>
  <section class="max-w-6xl mx-auto px-5 md:px-8 py-12">
    <div class="space-y-4 mb-8">
      <h2 class="font-display text-headline-lg font-medium text-on-background">Keahlian & Tumpukan Teknologi</h2>
      <p class="text-body-md text-on-surface-variant max-w-2xl">Teknologi dan kerangka kerja yang dikuasai untuk merancang aplikasi berskala produksi tinggi.</p>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      <div v-for="category in categories" :key="category.name" class="bg-surface-container-low p-6 rounded-md border border-surface-container-high space-y-4">
        <h3 class="font-sans font-semibold text-title-md text-on-background">{{ category.name }}</h3>
        <div class="flex flex-wrap gap-2">
          <TechChip v-for="tech in category.items" :key="tech" :label="tech" />
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import TechChip from './TechChip.vue'

const categories = [
  {
    name: 'Frontend',
    items: ['Vue.js', 'Nuxt 3', 'TypeScript', 'Tailwind CSS', 'Vite', 'HTML5/CSS3']
  },
  {
    name: 'Backend',
    items: ['Node.js', 'Express', 'Go', 'REST API', 'GraphQL', 'PostgreSQL']
  },
  {
    name: 'System Design',
    items: ['Microservices', 'State Management', 'Caching', 'Clean Architecture', 'Performance']
  },
  {
    name: 'DevOps & Tooling',
    items: ['Git', 'Docker', 'Vercel', 'CI/CD Pipelines', 'Linux', 'Vitest']
  }
]
</script>
