<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', {
  default: () => null
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental care services in Karachi. Providing quality treatments and oral hygiene solutions.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: 'Professional dental care services in Karachi. Providing quality treatments and oral hygiene solutions.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'}`,
  twitterDescription: 'Professional dental care services in Karachi.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

// Form state
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function submitForm() {
  if (form.value.website) return
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\nMessage: ${form.value.message}`)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    <nav class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <a href="#hero" class="text-xl font-bold text-(--brand)">{{ b?.title || 'Elite Dentistry' }}</a>
          <div class="hidden md:flex gap-6 items-center">
            <a href="#about" class="text-sm hover:text-(--brand)">About</a>
            <a href="#hours" class="text-sm hover:text-(--brand)">Hours</a>
            <a href="#contact" class="text-sm bg-(--brand) text-white px-4 py-2 rounded-md hover:bg-(--brand-dark)">Contact Us</a>
          </div>
          <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="md:hidden p-2">
            <i-lucide-menu class="size-6" />
          </button>
        </div>
      </div>
    </nav>

    <div v-if="isMobileMenuOpen" class="md:hidden border-b p-4 bg-gray-50 space-y-4">
      <a href="#about" @click="isMobileMenuOpen = false" class="block">About</a>
      <a href="#hours" @click="isMobileMenuOpen = false" class="block">Hours</a>
      <a href="#contact" @click="isMobileMenuOpen = false" class="block text-(--brand)">Contact Us</a>
    </div>

    <header id="hero" class="py-20 bg-(--brand-soft)">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold text-gray-900 mb-6">{{ b?.title }}</h1>
        <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">Providing high-quality dental care and professional oral hygiene services in Karachi.</p>
        <div class="flex gap-4 justify-center">
          <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-md font-medium hover:bg-(--brand-dark)">Book Appointment</a>
        </div>
      </div>
    </header>

    <main id="about" class="py-16 px-4 max-w-4xl mx-auto">
      <h2 class="text-3xl font-bold mb-6">About Our Clinic</h2>
      <p class="text-lg leading-relaxed text-gray-700">
        Elite Dentistry Karachi is a specialized dental clinic dedicated to providing comprehensive oral health care. 
        We prioritize patient comfort and use professional standards to ensure healthy smiles for our community.
      </p>
    </main>

    <section id="hours" class="py-16 bg-gray-50">
      <div class="max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">Opening Hours</h2>
        <div class="grid md:grid-cols-2 gap-4">
          <div v-for="(times, day) in b?.open_hours" :key="day" class="flex justify-between p-3 bg-white border border-gray-100 rounded-md">
            <span class="font-medium">{{ day }}</span>
            <span class="text-gray-600">{{ times.join(', ') }}</span>
          </div>
        </div>
      </div>
    </section>

    <section id="contact" class="py-16 px-4 max-w-4xl mx-auto">
      <h2 class="text-3xl font-bold mb-8">Get In Touch</h2>
      <div class="grid md:grid-cols-2 gap-12">
        <div>
          <p class="mb-4"><strong>Phone:</strong> {{ b?.phone }}</p>
          <p class="mb-4"><strong>Address:</strong> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}</p>
        </div>
        <form @submit.prevent="submitForm" class="space-y-4">
          <input type="text" v-model="form.website" class="hidden" aria-hidden="true" tabindex="-1" />
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="form.name" required class="w-full p-2 border rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input type="email" v-model="form.email" required class="w-full p-2 border rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required class="w-full p-2 border rounded-md" rows="4"></textarea>
          </div>
          <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white py-2 rounded-md hover:bg-(--brand-dark)">
            {{ status === 'sending' ? 'Sending...' : 'Send Enquiry' }}
          </button>
          <p v-if="status === 'success'" class="text-sm text-(--brand-ink)">Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'info@example.com' }}.</p>
        </form>
      </div>
    </section>

    <footer class="py-8 text-center border-t border-gray-100 text-gray-500 text-sm">
      &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Elite Dentistry' }}. All rights reserved.
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white text-center py-3 rounded-md font-bold">Call Now</a>
    </div>
  </div>
</template>
