<template>
  <header class="sticky top-0 z-50 bg-surface/80 backdrop-blur-md border-b border-surface-container-high">
    <div class="max-w-6xl mx-auto px-5 md:px-8 h-16 flex items-center justify-between">
      <router-link to="/" class="font-display text-lg font-semibold tracking-tight text-on-surface">
        Rehan Egi Junior
      </router-link>
      <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-on-surface-variant">
        <a href="#tentang" class="hover:text-primary transition-colors duration-120 ease-out">Tentang</a>
        <a href="#proyek" class="hover:text-primary transition-colors duration-120 ease-out">Proyek</a>
        <a href="#keahlian" class="hover:text-primary transition-colors duration-120 ease-out">Keahlian</a>
        <a href="#pengalaman" class="hover:text-primary transition-colors duration-120 ease-out">Pengalaman</a>
        <a href="#kontak" class="hover:text-primary transition-colors duration-120 ease-out">Kontak</a>
      </nav>
      <div class="flex items-center gap-3">
        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-medium bg-success-container text-success-container-on font-sans" style="color: var(--color-on-success-container)">
          <span class="w-2 h-2 rounded-full bg-success animate-pulse"></span>
          Tersedia untuk proyek baru
        </span>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
</script>
