<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value ? rawData.value : {}))

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Dental & Aesthetic Clinic')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const bizPhone = computed(() => cleanString(b.value?.phone) || '')
const bizAddress = computed(() => cleanString(b.value?.address) || '')
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail) || '')
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 3)
const bizLatitude = computed(() => safeNumber(b.value?.latitude))
const bizLongitude = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizBorough = computed(() => cleanString(b.value?.complete_address?.borough) || '')

const hoursMap = computed(() => {
  const oh = b.value?.open_hours
  if (!oh || typeof oh !== 'object') return {}
  return oh as Record<string, string[]>
})

const reviewsList = computed(() => {
  const revs = safeArray(b.value?.user_reviews)
  return revs.filter((r: any) => cleanString(r?.Description || r?.text_original))
})

const galleryImages = computed(() => {
  const imgs = safeArray(b.value?.images)
  const cleaned = imgs.map((i: any) => cleanString(i)).filter(Boolean)
  if (cleaned.length === 0 && bizThumbnail.value) {
    cleaned.push(bizThumbnail.value)
  }
  return cleaned.slice(0, 9)
})

const currentYear = new Date().getFullYear()

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Professional ${bizCategory.value.toLowerCase()} located in ${bizCity.value}. Offering high-quality dental care with gentle, modern approaches. Read reviews and get in touch.`,
  ogTitle: `${bizTitle.value} | ${bizCategory.value}`,
  ogDescription: `Professional ${bizCategory.value.toLowerCase()} located in ${bizCity.value}. Offering high-quality dental care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | ${bizCategory.value}`,
  twitterDescription: `Professional ${bizCategory.value.toLowerCase()} located in ${bizCity.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayWeekday = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  const tz = cleanString(b.value?.timezone)
  try {
    if (tz) {
      const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: tz }
      todayWeekday.value = new Intl.DateTimeFormat('en-US', options).format(d)
    } else {
      todayWeekday.value = days[d.getDay()]
    }
  } catch {
    todayWeekday.value = days[d.getDay()]
  }
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

function handleFormSubmit() {
  formError.value = ''
  if (formWebsite.value) {
    // Honeypot triggered, fail silently with success message
    formStatus.value = 'success'
    return
  }
  const nameVal = cleanString(formName.value)
  const emailVal = cleanString(formEmail.value)
  const msgVal = cleanString(formMessage.value)

  if (!nameVal) {
    formError.value = 'Please enter your name.'
    return
  }
  if (!emailVal || !emailVal.includes('@') || !emailVal.includes('.')) {
    formError.value = 'Please enter a valid email address.'
    return
  }
  if (!msgVal) {
    formError.value = 'Please enter your message.'
    return
  }

  const recipient = '' // no direct email provided in JSON
  const subject = encodeURIComponent(`Enquiry from ${nameVal} via website`)
  const body = encodeURIComponent(`Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${cleanString(formPhone.value) || 'Not provided'}\n\nMessage:\n${msgVal}`)

  // Since emails array is empty, fallback or construct mailto if we want, or open mail client without prefilled TO if empty, or use a placeholder support email
  const mailtoUrl = `mailto:?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans selection:bg-cyan-100 selection:text-cyan-900 [--brand:#0e7490] [--brand-dark:#155e75] [--brand-soft:#ecfeff] [--brand-ink:#164e63]">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ bizTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-semibold text-lg tracking-tight block text-neutral-900 leading-tight">
              {{ bizTitle }}
            </span>
            <span class="text-xs text-neutral-500 font-medium">
              {{ bizCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-medium text-neutral-700 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            {{ bizPhone }}
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-sm transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2.5 rounded-xl text-neutral-700 hover:bg-neutral-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-lg px-6 py-6 flex flex-col gap-4">
        <a href="#about" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Hours</a>
        <a href="#location" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">Location</a>
        <a href="#faq" @click="mobileMenuOpen = false" class="text-base font-medium text-neutral-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center gap-2 text-sm font-medium text-neutral-700">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            {{ bizPhone }}
          </a>
          <UButton to="#contact" @click="mobileMenuOpen = false" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden bg-gradient-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider mb-6 shadow-xs">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>{{ bizCategory }} in {{ bizCity }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance leading-[1.1] mb-6">
                Expert care for your healthy, radiant smile.
              </h1>

              <p class="text-lg sm:text-xl text-neutral-600 text-balance mb-8 max-w-2xl leading-relaxed">
                Welcome to <span class="font-semibold text-neutral-900">{{ bizTitle }}</span>. We provide modern, high-quality dental and aesthetic treatments in a clean, welcoming environment focused on your absolute comfort.
              </p>

              <div class="flex flex-wrap items-center gap-4 mb-10">
                <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all text-base">
                  Book an Appointment
                </UButton>
                <UButton v-if="bizPhone" :href="`tel:${bizPhone}`" color="neutral" variant="outline" class="border-neutral-300 hover:bg-neutral-50 text-neutral-800 font-semibold px-6 py-4 rounded-xl transition-all text-base">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  Call {{ bizPhone }}
                </UButton>
              </div>

              <!-- Rating Badge -->
              <div v-if="reviewRating" class="flex items-center gap-3 p-3.5 rounded-2xl bg-white border border-neutral-200/80 shadow-xs">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm">
                  <span class="font-bold text-neutral-900">{{ reviewRating.toFixed(1) }} Rating</span>
                  <span class="text-neutral-500 ml-1">({{ reviewCount }} verified Google reviews)</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Thumbnail -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 rounded-3xl bg-gradient-to-tr from-(--brand)/20 to-teal-100 blur-2xl opacity-60 -z-10"></div>
                <div class="rounded-3xl overflow-hidden border border-neutral-200/80 shadow-xl bg-neutral-100 aspect-4/3 sm:aspect-square flex items-center justify-center">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    :alt="bizTitle" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="text-center p-8 text-neutral-400 flex flex-col items-center justify-center">
                    <UIcon name="i-lucide-image" class="size-12 mb-2 text-neutral-300" />
                    <span class="text-sm font-medium">Professional Clinic Environment</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200/80 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 flex flex-col items-center">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-neutral-400 mb-1">Quality Care</span>
              <span class="text-sm font-bold text-neutral-900">5.0 Star Standard</span>
            </div>

            <div class="p-4 flex flex-col items-center">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-neutral-400 mb-1">Location</span>
              <span class="text-sm font-bold text-neutral-900">{{ bizBorough || bizCity }}</span>
            </div>

            <div class="p-4 flex flex-col items-center">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-neutral-400 mb-1">Opening Days</span>
              <span class="text-sm font-bold text-neutral-900">Mon - Sat Available</span>
            </div>

            <div class="p-4 flex flex-col items-center">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <span class="text-xs uppercase tracking-wider font-semibold text-neutral-400 mb-1">Patient Comfort</span>
              <span class="text-sm font-bold text-neutral-900">Pain-Free Approach</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-neutral-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-neutral-200/60 text-neutral-700 text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Modern, clean, and welcoming dental care in {{ bizCity }}.
              </h2>

              <p class="text-neutral-600 text-base leading-relaxed">
                At <span class="font-semibold text-neutral-900">{{ bizTitle }}</span>, patient comfort and clinical excellence come first. Whether you are visiting for routine maintenance like scaling or specialized dental treatments, our professional team ensures a smooth, pain-free experience tailored to your needs.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm text-neutral-700"><span class="font-semibold">Modern Facility:</span> Clean, contemporary environment equipped with advanced dental care technology.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm text-neutral-700"><span class="font-semibold">Patient Education:</span> Thorough explanations before every procedure so you feel relaxed and informed.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center mt-0.5 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <p class="text-sm text-neutral-700"><span class="font-semibold">Gentle Approach:</span> Highly regarded for painless scaling and sensitive patient handling.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="rounded-2xl overflow-hidden shadow-md bg-white border border-neutral-200/80 aspect-4/5">
                  <img v-if="galleryImages[0]" :src="galleryImages[0]" alt="Clinic interior" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  <div v-else class="w-full h-full bg-neutral-200 flex items-center justify-center text-neutral-400">Clinic View</div>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="rounded-2xl overflow-hidden shadow-md bg-white border border-neutral-200/80 aspect-4/5">
                  <img v-if="galleryImages[1] || galleryImages[0]" :src="galleryImages[1] || galleryImages[0]" alt="Dental care" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                  <div v-else class="w-full h-full bg-neutral-200 flex items-center justify-center text-neutral-400">Dental Care</div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-wider font-semibold text-(--brand) mb-2 block">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">Professional Dental & Aesthetic Services</h2>
            <p class="text-neutral-600">Comprehensive solutions for all your dental health and aesthetic requirements.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200/80 hover:border-(--brand)/50 transition-all group">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">Dental Scaling & Cleaning</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Professional scaling procedures designed to remove plaque and tartar buildup, leaving your teeth clean, healthy, and refreshed.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200/80 hover:border-(--brand)/50 transition-all group">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">Comprehensive Dental Care</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Reliable diagnosis and treatments for everyday dental problems, ensuring long-term oral health and a confident smile.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-neutral-50 border border-neutral-200/80 hover:border-(--brand)/50 transition-all group">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">Aesthetic Treatments</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Aesthetic procedures tailored to enhance your natural beauty and boost your confidence with safe, professional care.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" class="py-24 bg-neutral-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-wider font-semibold text-(--brand) mb-2 block">Visual Tour</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">Inside Our Clinic</h2>
            <p class="text-neutral-600">A glimpse into our modern practice environment.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="rounded-2xl overflow-hidden shadow-sm bg-white border border-neutral-200/80 aspect-4/3">
              <img :src="img" :alt="`${bizTitle} photo ${idx + 1}`" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" loading="lazy" referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs uppercase tracking-wider font-semibold text-(--brand)">Why Patients Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to gentle, high-quality dental excellence.
              </h2>
              <p class="text-neutral-600 text-base leading-relaxed">
                Our patients frequently highlight our gentle approach, thorough explanations, and welcoming atmosphere. We take the stress out of dental visits.
              </p>
              <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3.5 rounded-xl shadow-xs">
                Schedule Your Visit
              </UButton>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">Gentle Approach</h3>
                <p class="text-sm text-neutral-600">Procedures performed with utmost care to ensure you remain comfortable throughout.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-sparkle" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">Modern & Clean</h3>
                <p class="text-sm text-neutral-600">A pristine, modern clinical setting meeting high standards of hygiene and safety.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-message-square" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">Detailed Explanations</h3>
                <p class="text-sm text-neutral-600">The doctor takes time to explain every step so you feel completely at ease.</p>
              </div>

              <div class="p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-bold text-neutral-900 mb-2">Top-Rated Care</h3>
                <p class="text-sm text-neutral-600">Consistently rated 5 stars by patients for quality dental care in {{ bizCity }}.</p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready for a healthier, brighter smile?</h2>
          <p class="text-cyan-100 text-lg max-w-2xl mx-auto">
            Book your appointment today at {{ bizTitle }} and experience professional, pain-free dental care.
          </p>
          <div class="pt-4 flex flex-wrap justify-center gap-4">
            <UButton to="#contact" color="white" variant="solid" class="bg-white text-(--brand) hover:bg-neutral-100 font-semibold px-8 py-4 rounded-xl shadow-md">
              Book Appointment Now
            </UButton>
            <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center px-8 py-4 rounded-xl border border-white/30 text-white font-semibold hover:bg-white/10 transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 mr-2" />
              Call {{ bizPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-neutral-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-wider font-semibold text-(--brand) mb-2 block">Patient Feedback</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">Selected Reviews</h2>
            <p class="text-neutral-600">Read what our patients have to say about their experience.</p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviewsList" :key="idx" class="p-8 rounded-2xl bg-white border border-neutral-200/80 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center text-amber-400 mb-4">
                  <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed mb-6 italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>
              <div class="flex items-center gap-3 pt-4 border-t border-neutral-100">
                <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm shrink-0 overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ rev.Name ? rev.Name.charAt(0) : 'P' }}</span>
                </div>
                <div>
                  <span class="font-semibold text-sm text-neutral-900 block">{{ rev.Name || 'Verified Patient' }}</span>
                  <span class="text-xs text-neutral-400">{{ rev.When || 'Recent review' }}</span>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-neutral-500 py-12">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-wider font-semibold text-(--brand) mb-2 block">Timing</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">Opening Hours</h2>
            <p class="text-neutral-600">Visit us during our operational hours.</p>
          </div>

          <div class="rounded-2xl border border-neutral-200/80 overflow-hidden bg-neutral-50/50 shadow-xs">
            <div v-if="Object.keys(hoursMap).length > 0" class="divide-y divide-neutral-200/80">
              <div 
                v-for="(times, day) in hoursMap" 
                :key="day" 
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{ 'bg-(--brand-soft)/60 font-semibold text-(--brand-ink)': todayWeekday === day }"
              >
                <span class="text-neutral-900 flex items-center gap-2">
                  {{ day }}
                  <span v-if="todayWeekday === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
                </span>
                <span class="text-neutral-600">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
            <div v-else class="p-8 text-center text-neutral-500">
              Opening hours information not currently available.
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="bizAddress" id="location" class="py-24 bg-neutral-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-wider font-semibold text-(--brand) mb-2 block">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">Our Location</h2>
            <p class="text-neutral-600">{{ bizAddress }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-neutral-900">Clinic Address</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                {{ bizAddress }}
              </p>
              <div v-if="bizPhone" class="flex items-center gap-3 pt-4 border-t border-neutral-100">
                <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-phone" class="size-5" />
                </div>
                <div>
                  <span class="text-xs text-neutral-400 block font-medium">Phone Number</span>
                  <a :href="`tel:${bizPhone}`" class="text-sm font-bold text-neutral-900 hover:text-(--brand)">{{ bizPhone }}</a>
                </div>
              </div>
              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizAddress)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center w-full py-3 px-4 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors text-sm shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-neutral-200/80 shadow-md h-[400px] bg-neutral-200">
              <iframe
                v-if="bizLatitude && bizLongitude"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${bizLatitude},${bizLongitude}&z=15&output=embed`"
                title="Clinic Location Map"
              ></iframe>
              <iframe
                v-else
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${encodeURIComponent(bizAddress)}&z=15&output=embed`"
                title="Clinic Location Map"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-wider font-semibold text-(--brand) mb-2 block">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-neutral-600">Find answers to common questions about our clinic and services.</p>
          </div>

          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80 open:bg-white open:shadow-xs transition-all">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                What are your opening hours?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We are open Monday through Saturday from 3:00 PM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80 open:bg-white open:shadow-xs transition-all">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                Where is the clinic located?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                {{ bizAddress || `Located in ${bizCity}.` }}
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80 open:bg-white open:shadow-xs transition-all">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                How can I book an appointment?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                You can easily book an appointment by calling us directly at {{ bizPhone || 'our contact number' }} or by submitting the contact form on this page.
              </p>
            </details>

            <details class="group p-6 rounded-2xl bg-neutral-50 border border-neutral-200/80 open:bg-white open:shadow-xs transition-all">
              <summary class="font-bold text-neutral-900 cursor-pointer flex items-center justify-between">
                What treatments do you offer?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180 text-neutral-500" />
              </summary>
              <p class="text-neutral-600 text-sm mt-4 leading-relaxed">
                We offer professional dental scaling, general dental care, and aesthetic treatments in a modern and welcoming environment.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-neutral-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs uppercase tracking-wider font-semibold text-(--brand) mb-2 block">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 mb-4">Contact Us</h2>
            <p class="text-neutral-600">Reach out for appointments, inquiries, or dental care consultations.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-neutral-200/80 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Clinic Information</h3>
                
                <div v-if="bizAddress" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 block font-medium">Address</span>
                    <span class="text-sm font-semibold text-neutral-900">{{ bizAddress }}</span>
                  </div>
                </div>

                <div v-if="bizPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 block font-medium">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-semibold text-neutral-900 hover:text-(--brand)">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-neutral-400 block font-medium">Hours</span>
                    <span class="text-sm font-semibold text-neutral-900">Mon - Sat: 3:00 PM – 9:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-neutral-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-sm text-neutral-600 mb-6">Fill out the form below to prepare your message.</p>

              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="name" class="block text-sm font-semibold text-neutral-700 mb-2">Your Name *</label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                      placeholder="John Doe"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-semibold text-neutral-700 mb-2">Email Address *</label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-neutral-700 mb-2">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-neutral-700 mb-2">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-2 focus:ring-(--brand)/20 outline-hidden transition-all text-sm"
                    placeholder="Tell us about your dental care needs or questions..."
                  ></textarea>
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium space-y-1" aria-live="polite">
                  <p class="font-bold">Email application opened successfully!</p>
                  <p class="text-xs">Your email app should have opened with your message ready. If it did not open automatically, please contact us directly by phone at {{ bizPhone }}.</p>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-all text-base cursor-pointer flex items-center justify-center gap-2"
                  >
                    <span>Open Email App to Send Message</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </button>
                  <p class="text-xs text-neutral-400 text-center mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16 border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg">
                {{ bizTitle.charAt(0) }}
              </div>
              <span class="font-bold text-lg text-white tracking-tight">
                {{ bizTitle }}
              </span>
            </div>
            <p class="text-sm text-neutral-400 max-w-sm leading-relaxed">
              Professional dental and aesthetic care in {{ bizCity }}. Dedicated to clean, modern, and gentle treatments for your optimal oral health.
            </p>
          </div>

          <div class="space-y-4">
            <span class="text-xs font-bold uppercase tracking-wider text-white">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="text-xs font-bold uppercase tracking-wider text-white">Contact Info</span>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone"><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a></li>
              <li v-if="bizAddress" class="text-neutral-400">{{ bizAddress }}</li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ currentYear }} {{ bizTitle }}. All rights reserved.</p>
          <p>{{ bizCategory }} in {{ bizCity }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 z-30 flex items-center gap-3 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-lg">
      <a 
        v-if="bizPhone" 
        :href="`tel:${bizPhone}`" 
        class="flex-1 py-3 px-4 rounded-xl bg-neutral-100 hover:bg-neutral-200 text-neutral-950 font-semibold text-center text-sm flex items-center justify-center gap-2 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton 
        to="#contact" 
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-center text-sm flex items-center justify-center gap-2 shadow-sm"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </UButton>
    </div>

  </div>
</template>
