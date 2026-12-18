<template>
  <span class="inline-flex items-center gap-2 rounded-sm px-3 py-1.5 text-on-surface-variant bg-surface-variant font-medium text-xs">
    <svg 
      v-if="iconData" 
      role="img" 
      viewBox="0 0 24 24" 
      class="w-4 h-4 shrink-0" 
      :style="{ fill: iconData.hex ? '#' + iconData.hex : 'currentColor' }"
    >
      <path :d="iconData.path" />
    </svg>
    <svg 
      v-else 
      viewBox="0 0 24 24" 
      class="w-4 h-4 shrink-0 fill-current opacity-60"
    >
      <circle cx="12" cy="12" r="8" />
    </svg>
    <span>{{ label }}</span>
  </span>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import {
  siNextdotjs,
  siReact,
  siHtml5,
  siCss,
  siTailwindcss,
  siBootstrap,
  siLaravel,
  siLivewire,
  siPhp,
  siMysql,
  siPostgresql,
  siGit,
  siGitlab,
  siSourcetree,
  siPostman,
  siPhpmyadmin
} from 'simple-icons'

const props = defineProps<{ label: string }>()

const iconMap: Record<string, any> = {
  'Next.js': siNextdotjs,
  'React.js': siReact,
  'HTML': siHtml5,
  'CSS': siCss,
  'Tailwind CSS': siTailwindcss,
  'Bootstrap': siBootstrap,
  'Laravel': siLaravel,
  'Livewire': siLivewire,
  'PHP': siPhp,
  'MySQL': siMysql,
  'PostgreSQL': siPostgresql,
  'Git': siGit,
  'GitLab': siGitlab,
  'Sourcetree': siSourcetree,
  'Postman': siPostman,
  'phpMyAdmin': siPhpmyadmin,
  'VS Code': {
    path: 'M23.15 2.587L18.22 0.42a1.054 1.054 0 0 0-1.155.228l-5.69 5.69-7.85-5.91a1.054 1.054 0 0 0-1.396.162L.475 2.553a1.054 1.054 0 0 0-.162 1.396l5.91 7.85-5.91 7.85a1.054 1.054 0 0 0 .162 1.396l2.054 1.968a1.054 1.054 0 0 0 1.396.162l7.85-5.91 5.69 5.69a1.054 1.054 0 0 0 1.155.228l4.93-2.167a1.054 1.054 0 0 0 .61-1.02V3.607a1.054 1.054 0 0 0-.61-1.02z',
    hex: '007ACC'
  }
}

const iconData = computed(() => {
  return iconMap[props.label] || null
})
</script>
