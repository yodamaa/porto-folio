<template>
  <section class="max-w-6xl mx-auto px-5 md:px-8 py-16">
    <div class="bg-surface-container-low p-8 rounded-md border border-surface-container-high space-y-6">
      <h2 class="font-display text-headline-lg font-medium text-on-background">Kontak</h2>
      <p class="text-body-lg text-on-surface-variant">Tersedia untuk proyek freelance, konsultasi, atau kolaborasi teknologi. Silakan kirim pesan melalui formulir berikut.</p>
      <form class="grid grid-cols-1 gap-6">
        <div>
          <label for="email" class="font-sans text-sm font-medium text-on-surface uppercase tracking-wider mb-1.5">Alamat email</label>
          <AppInput id="email" type="email" v-model="form.email" placeholder="contoh@domain.com" />
        </div>
        <div>
          <label for="subject" class="font-sans text-sm font-medium text-on-surface uppercase tracking-wider mb-1.5">Topik</label>
          <AppInput id="subject" v-model="form.subject" :placeholder="'Contoh: Kolaborasi proyek'"/>
        </div>
        <div>
          <label for="message" class="font-sans text-sm font-medium text-on-surface uppercase tracking-wider mb-1.5">Pesan</label>
          <textarea id="message" rows="5" class="w-full rounded-md p-3 border border-outline text-sm text-on-surface resize-none" v-model="form.message"></textarea>
        </div>
        <div class="flex justify-end">
          <AppButton class="mt-2 py-2 px-6 rounded-sm bg-primary text-on-primary hover:bg-primary-container transition-all duration-120 ease-out shadow-sm">Kirim Pesan</AppButton>
          <AppButton @click="copyEmail" class="mt-2 py-2 px-6 rounded-sm border border-outline text-xs font-medium text-on-outline hover:bg-surface-container transition-colors duration-120 ease-out ml-3">Salin email</AppButton>
        </div>
      </form>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import AppInput from './InputField.vue'
import AppButton from './Button.vue'

const form = ref({
  email: 'raka.pratama@example.com' as string,
  subject: '' as string,
  message: '' as string
})

const copyEmail = async () => {
  try {
    await navigator.clipboard.writeText(form.value.email)
    alert('Email disalin!')
  } catch (err) {
    alert('Gagal menyalin email')
  }
}
</script>
