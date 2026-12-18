<template>
  <section class="max-w-6xl mx-auto px-5 md:px-8 py-16">
    <h2 class="font-display text-headline-lg font-medium text-on-background mb-12">Riwayat Profesional</h2>
    <div class="relative space-y-8 before:absolute before:inset-0 before:ml-5 before:-translate-x-px md:before:mx-auto md:before:translate-x-0 before:h-full before:w-0.5 before:bg-surface-dim before:content-['']">
      <div v-for="(milestone, index) in milestones" :key="index" class="relative flex items-center justify-between md:justify-normal md:odd:flex-row-reverse group is-active">
        <div class="flex items-center justify-center w-10 h-10 rounded-full border-4 border-background bg-primary shadow-sm shrink-0 md:order-1 md:group-odd:-translate-x-1/2 md:group-even:translate-x-1/2">
          <span class="w-2 h-2 rounded-full bg-white"></span>
        </div>
        <div class="w-[calc(100%-4rem)] md:w-[calc(50%-2.5rem)] p-6 bg-surface-container-low rounded-md border border-surface-container-high shadow-sm">
          <div class="flex items-center justify-between mb-2">
            <span class="font-mono text-mono-sm text-primary">{{ milestone.year }}</span>
          </div>
          <h3 class="font-sans font-semibold text-title-md text-on-background mb-1">{{ milestone.title }}</h3>
          <p class="text-body-md text-on-surface-variant">{{ milestone.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const milestones = [
  { year: '2024 — Sekarang', title: 'Full-Stack Developer', description: 'Memimpin arsitektur frontend untuk startup teknologi di Jakarta.' },
  { year: '2022 — 2024', title: 'Senior Frontend Engineer', description: 'Optimasi performa UI untuk aplikasi e-commerce berskala nasional.' },
  { year: '2020 — 2022', title: 'Backend Developer', description: 'Pengembangan infrastruktur mikro-layanan menggunakan Node.js dan PostgreSQL.' },
  { year: '2018 — 2020', title: 'Frontend Developer', description: 'Awal karir profesional fokus pada UI komponen dan sistem desain.' }
]
</script>
