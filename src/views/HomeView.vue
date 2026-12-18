<template>
  <div class="min-h-screen bg-background text-on-background">
    <AppHeader />
    <main>
      <div id="beranda">
        <Hero />
      </div>
      <div id="statistik">
        <StatsBento />
      </div>
      <div id="proyek" class="py-8">
        <div class="max-w-6xl mx-auto px-5 md:px-8 mb-6">
          <h2 class="font-display text-headline-lg font-medium">Studi Kasus Proyek</h2>
        </div>
        <ProjectGrid />
      </div>
      <div id="keahlian">
        <TechChips />
      </div>
      <div id="pengalaman">
        <ExperienceTimeline />
      </div>
      <div id="kontak">
        <ContactForm />
      </div>
    </main>
    <Footer />
  </div>
</template>

<script setup lang="ts">
import AppHeader from '../components/AppHeader.vue'
import Hero from '../components/Hero.vue'
import StatsBento from '../components/StatsBento.vue'
import ProjectGrid from '../components/ProjectGrid.vue'
import TechChips from '../components/TechChips.vue'
import ExperienceTimeline from '../components/ExperienceTimeline.vue'
import ContactForm from '../components/ContactForm.vue'
import Footer from '../components/Footer.vue'
</script>
