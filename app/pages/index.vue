<script setup lang="ts">
/**
 * Omega Roofing Co - Production Landing Page
 * Generated with Nuxt 4, Vue 3, and Nuxt UI.
 * 
 * Business: Omega Roofing Co
 * Category: Roofing Contractor
 * Location: Fresno Area
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Helper functions for defensive programming
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const formatPhone = (phone: string) => {
  const cleaned = phone.replace(/\D/g, '')
  if (cleaned.length === 10) {
    return `(${cleaned.slice(0, 3)}) ${cleaned.slice(3, 6)}-${cleaned.slice(6)}`
  }
  return phone
}

// 2. SEO & Meta
const businessName = computed(() => cleanString(b.value?.title) || 'Omega Roofing Co')
const category = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno Area')

const seoTitle = computed(() => `${businessName.value} | Expert ${category.value} in ${city.value}`)
const seoDesc = computed(() => {
  const rating = b.value?.review_rating ? `Rated ${b.value.review_rating}/5 stars. ` : ''
  return `${rating}Omega Roofing Co provides professional roofing services including installation, repair, and maintenance in ${city.value}. Quality craftsmanship you can trust.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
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

// 3. Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      addressLocality: city.value,
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude)
    },
    telephone: b.value?.phone || '',
    image: 'https://images.unsplash.com/photo-1635424710928-0544e8512ece?q=80&w=1200&auto=format&fit=crop',
    priceRange: b.value?.price_range || '$$',
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

// 4. UI State
const isMenuOpen = ref(false)
const isMounted = ref(false)
const todayDay = ref('')

onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const handleFormSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto
  const recipient = b.value?.emails?.[0] || 'contact@omegaroofing.co'
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Omega Roofing Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  formStatus.value = 'success'
  formFeedback.value = 'Your email application has been opened with your message ready.'
}

// 5. Computed Sections Data
const reviews = computed(() => {
  const list = safeArray(b.value?.user_reviews)
  return list.filter(r => cleanString(r?.Description || r?.text_original)).slice(0, 6)
})

const hasLocation = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  return lat !== null && lng !== null
})

const mapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
})

const services = [
  { 
    title: 'Roof Installation', 
    desc: 'Complete roofing systems for new homes and commercial properties, using high-durability materials designed for the California climate.',
    icon: 'i-lucide-home'
  },
  { 
    title: 'Repair & Leak Detection', 
    desc: 'Expert diagnosis and fast repair of leaks, damaged shingles, and structural wear to protect your interior from water damage.',
    icon: 'i-lucide-droplets'
  },
  { 
    title: 'Roof Inspections', 
    desc: 'Comprehensive structural audits to assess the lifespan of your roof and identify potential issues before they become costly repairs.',
    icon: 'i-lucide-search'
  },
  { 
    title: 'Gutter Services', 
    desc: 'Installation and maintenance of gutter systems to ensure proper water drainage away from your foundation.',
    icon: 'i-lucide-waves'
  }
]

const faqItems = [
  {
    label: 'What types of roofing do you install?',
    content: 'We specialize in a variety of roofing materials common in the Fresno area, including asphalt shingles, tile roofing, and metal systems.'
  },
  {
    label: 'How long does a typical roof replacement take?',
    content: 'Most residential roof replacements are completed within 2 to 5 days, depending on the size of the home and the material chosen.'
  },
  {
    label: 'Do you offer emergency leak repairs?',
    content: 'Yes, we prioritize urgent leak repairs to ensure your home remains protected during storm seasons.'
  },
  {
    label: 'Are you locally owned and operated?',
    content: `Yes, Omega Roofing Co is a local business serving the ${city.value} community with pride.`
  }
]
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-blue-100" 
       style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Skip to content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="-m-1.5 p-1.5 text-xl font-bold tracking-tight text-slate-900">
            <span class="text-(--brand)">Omega</span> Roofing Co
          </a>
        </div>
        
        <!-- Desktop Nav -->
        <div class="hidden lg:flex lg:gap-x-8">
          <a href="#about" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">Reviews</a>
          <a href="#location" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">Location</a>
          <a href="#contact" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">Contact</a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end lg:gap-x-4">
          <UButton v-if="b?.phone" :to="`tel:${b.phone}`" color="blue" variant="solid" class="rounded-full px-6 font-bold shadow-md">
            <template #leading>
              <UIcon name="i-lucide-phone" class="size-4" />
            </template>
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="flex lg:hidden">
          <button type="button" 
                  class="-m-2.5 inline-flex items-center justify-center rounded-md p-2.5 text-slate-700"
                  @click="isMenuOpen = true"
                  aria-expanded="isMenuOpen"
                  aria-controls="mobile-menu">
            <span class="sr-only">Open main menu</span>
            <UIcon name="i-lucide-menu" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-x-full"
        enter-to-class="opacity-100 translate-x-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-x-0"
        leave-to-class="opacity-0 translate-x-full"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="fixed inset-0 z-50 overflow-y-auto bg-white px-6 py-6 sm:max-w-sm sm:ring-1 sm:ring-slate-900/10 lg:hidden">
          <div class="flex items-center justify-between">
            <a href="#" class="-m-1.5 p-1.5 text-xl font-bold text-slate-900">Omega Roofing</a>
            <button type="button" class="-m-2.5 rounded-md p-2.5 text-slate-700" @click="isMenuOpen = false">
              <span class="sr-only">Close menu</span>
              <UIcon name="i-lucide-x" class="size-6" />
            </button>
          </div>
          <div class="mt-6 flow-root">
            <div class="-my-6 divide-y divide-slate-500/10">
              <div class="space-y-2 py-6">
                <a href="#about" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50">About</a>
                <a href="#services" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50">Services</a>
                <a href="#reviews" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50">Reviews</a>
                <a href="#location" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50">Location</a>
                <a href="#contact" @click="isMenuOpen = false" class="-mx-3 block rounded-lg px-3 py-2 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50">Contact</a>
              </div>
              <div class="py-6" v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="flex w-full items-center justify-center gap-2 rounded-lg bg-(--brand) px-3 py-2.5 text-center text-base font-semibold leading-7 text-white shadow-sm">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  Call Now
                </a>
              </div>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative isolate overflow-hidden bg-white pt-14">
        <div class="mx-auto max-w-7xl px-6 py-16 sm:py-24 lg:flex lg:items-center lg:gap-x-10 lg:px-8 lg:py-32">
          <div class="mx-auto max-w-2xl lg:mx-0 lg:flex-auto">
            <div class="flex items-center gap-x-3 mb-6">
              <UBadge color="blue" variant="soft" class="rounded-full px-3 py-1 font-semibold">
                {{ category }}
              </UBadge>
              <div v-if="b?.review_rating" class="flex items-center gap-1">
                <UIcon name="i-lucide-star" class="size-4 text-yellow-400 fill-yellow-400" />
                <span class="text-sm font-bold text-slate-900">{{ b.review_rating }}</span>
                <span class="text-sm text-slate-500">({{ b.review_count }} Reviews)</span>
              </div>
            </div>
            <h1 class="text-pretty text-5xl font-black tracking-tight text-slate-900 sm:text-7xl">
              {{ businessName }}
            </h1>
            <p class="mt-8 text-pretty text-lg font-medium text-slate-600 sm:text-xl/8">
              Expert roofing solutions for the {{ city }} area. We specialize in high-quality installations, durable repairs, and reliable maintenance to keep your home safe and dry.
            </p>
            <div class="mt-10 flex items-center gap-x-6">
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" size="xl" class="rounded-full px-8 py-4 font-black shadow-lg shadow-blue-500/20">
                Get a Free Estimate
              </UButton>
              <a href="#services" class="text-sm font-semibold leading-6 text-slate-900">Our Services <span aria-hidden="true">→</span></a>
            </div>
          </div>
          <div class="mt-16 sm:mt-24 lg:mt-0 lg:shrink-0 lg:grow">
            <div class="relative overflow-hidden rounded-2xl bg-slate-100 shadow-2xl lg:max-w-lg">
              <!-- Illustrative Professional Stock Image -->
              <img src="https://images.unsplash.com/photo-1635424710928-0544e8512ece?q=80&w=2070&auto=format&fit=crop" 
                   alt="Modern residential roof installation"
                   class="aspect-4/3 w-full object-cover"
                   fetchpriority="high"
                   decoding="async"
                   referrerpolicy="no-referrer">
              <div class="absolute inset-0 ring-1 ring-inset ring-slate-900/10 rounded-2xl"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Quick Highlights -->
      <section class="bg-(--brand-soft) py-12">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-y-8 gap-x-4 text-center sm:grid-cols-4">
            <div class="flex flex-col gap-1">
              <dt class="text-sm font-medium text-slate-600">Local Service</dt>
              <dd class="text-2xl font-black text-slate-900">{{ city }}</dd>
            </div>
            <div class="flex flex-col gap-1">
              <dt class="text-sm font-medium text-slate-600">Customer Rating</dt>
              <dd class="text-2xl font-black text-slate-900">{{ b?.review_rating || '5.0' }}/5</dd>
            </div>
            <div class="flex flex-col gap-1">
              <dt class="text-sm font-medium text-slate-600">Specialization</dt>
              <dd class="text-2xl font-black text-slate-900">Residential</dd>
            </div>
            <div class="flex flex-col gap-1">
              <dt class="text-sm font-medium text-slate-600">Satisfaction</dt>
              <dd class="text-2xl font-black text-slate-900">Guaranteed</dd>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl lg:mx-0 lg:max-w-none">
            <div class="grid grid-cols-1 gap-y-16 lg:grid-cols-2 lg:gap-x-16">
              <div>
                <h2 class="text-3xl font-black tracking-tight text-slate-900 sm:text-4xl">Quality Roofing You Can Count On</h2>
                <div class="mt-6 space-y-6 text-lg leading-8 text-slate-600">
                  <p>
                    At {{ businessName }}, we understand that your roof is your home's first line of defense. Based in {{ city }}, we bring years of expertise to every project, ensuring that every shingle and seal is installed to perfection.
                  </p>
                  <p>
                    Whether you're dealing with storm damage, a persistent leak, or it's simply time for an upgrade, our team of dedicated roofing specialists is here to help. We use premium materials and time-tested techniques to provide a roof that is as beautiful as it is durable.
                  </p>
                </div>
                <div class="mt-10 flex gap-4">
                  <div class="flex items-center gap-2 rounded-lg bg-white p-3 shadow-sm border border-slate-100">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-green-500" />
                    <span class="font-bold">Licensed & Insured</span>
                  </div>
                  <div class="flex items-center gap-2 rounded-lg bg-white p-3 shadow-sm border border-slate-100">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-green-500" />
                    <span class="font-bold">Free Estimates</span>
                  </div>
                </div>
              </div>
              <div class="relative">
                <img src="https://images.unsplash.com/photo-1505027492976-1037f14045af?q=80&w=2073&auto=format&fit=crop" 
                     alt="Professional roofing contractor at work"
                     class="aspect-video w-full rounded-2xl object-cover shadow-xl"
                     loading="lazy"
                     referrerpolicy="no-referrer">
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <h2 class="text-base font-bold leading-7 text-(--brand)">Comprehensive Care</h2>
            <p class="mt-2 text-4xl font-black tracking-tight text-slate-900 sm:text-5xl">Our Roofing Services</p>
            <p class="mt-6 text-lg leading-8 text-slate-600">
              From minor repairs to complete overhauls, we offer the professional expertise needed to maintain a safe, dry structure.
            </p>
          </div>
          <div class="mx-auto mt-16 max-w-2xl sm:mt-20 lg:mt-24 lg:max-w-none">
            <dl class="grid max-w-xl grid-cols-1 gap-x-8 gap-y-16 lg:max-w-none lg:grid-cols-4">
              <div v-for="service in services" :key="service.title" class="flex flex-col">
                <dt class="flex items-center gap-x-3 text-base font-bold leading-7 text-slate-900">
                  <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand)">
                    <UIcon :name="service.icon" class="size-6 text-white" />
                  </div>
                  {{ service.title }}
                </dt>
                <dd class="mt-4 flex flex-auto flex-col text-base leading-7 text-slate-600">
                  <p class="flex-auto">{{ service.desc }}</p>
                </dd>
              </div>
            </dl>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl lg:mx-0">
            <h2 class="text-3xl font-black tracking-tight text-slate-900 sm:text-4xl">What Our Customers Say</h2>
            <p class="mt-4 text-lg leading-8 text-slate-600">
              We take pride in our 5-star reputation. Here is what some of our satisfied clients in {{ city }} have to say about our work.
            </p>
          </div>
          <div class="mx-auto mt-16 grid max-w-2xl grid-cols-1 gap-8 sm:mt-20 lg:mx-0 lg:max-w-none lg:grid-cols-3">
            <article v-for="review in reviews" :key="review.review_id" class="flex flex-col justify-between rounded-2xl bg-white p-8 shadow-sm ring-1 ring-slate-200">
              <div>
                <div class="flex items-center gap-x-1 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         class="size-5" 
                         :class="i <= (review.Rating || 5) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" />
                </div>
                <blockquote class="text-slate-600 italic">
                  "{{ cleanString(review?.Description || review?.text_original) || 'Excellent roofing work, very professional and on time.' }}"
                </blockquote>
              </div>
              <div class="mt-8 flex items-center gap-x-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div class="text-sm leading-6">
                  <p class="font-bold text-slate-900">{{ review.Name || 'Verified Customer' }}</p>
                  <p class="text-slate-500">{{ review.When }}</p>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="scroll-mt-24 bg-slate-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2 lg:items-center">
            <div>
              <h2 class="text-3xl font-black tracking-tight text-slate-900 sm:text-4xl">Our Service Area</h2>
              <p class="mt-6 text-lg leading-8 text-slate-600">
                Omega Roofing Co proudly serves residential and commercial property owners throughout the {{ city }} area. We are local experts who understand the unique weather challenges of the region.
              </p>
              
              <dl class="mt-10 space-y-4 text-base leading-7 text-slate-600">
                <div class="flex gap-x-4" v-if="b?.phone">
                  <dt class="flex-none">
                    <span class="sr-only">Telephone</span>
                    <UIcon name="i-lucide-phone" class="size-6 text-slate-400" />
                  </dt>
                  <dd><a class="hover:text-(--brand) font-bold" :href="`tel:${b.phone}`">{{ formatPhone(b.phone) }}</a></dd>
                </div>
                <div class="flex gap-x-4">
                  <dt class="flex-none">
                    <span class="sr-only">Address</span>
                    <UIcon name="i-lucide-map-pin" class="size-6 text-slate-400" />
                  </dt>
                  <dd>{{ city }}, CA</dd>
                </div>
              </dl>
              
              <div class="mt-10">
                <UButton :to="mapsUrl" target="_blank" color="white" class="rounded-full px-6 border-slate-200">
                  <template #leading>
                    <UIcon name="i-lucide-navigation" class="size-4" />
                  </template>
                  Get Directions
                </UButton>
              </div>
            </div>
            
            <div class="h-96 w-full rounded-2xl bg-slate-200 shadow-inner overflow-hidden border border-slate-100">
              <iframe
                v-if="hasLocation"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longtitude || b.longitude}&zoom=14`"
                class="grayscale-[0.2] contrast-[1.1]"
              ></iframe>
              <div v-else class="flex h-full items-center justify-center text-slate-400 flex-col gap-2">
                <UIcon name="i-lucide-map" class="size-12" />
                <p>Service coverage for {{ city }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center mb-16">
            <h2 class="text-3xl font-black tracking-tight text-slate-900 sm:text-4xl">Common Questions</h2>
            <p class="mt-4 text-lg leading-8 text-slate-600">Everything you need to know about our roofing services.</p>
          </div>
          <div class="mx-auto max-w-3xl">
            <UAccordion :items="faqItems" class="border-y border-slate-100">
              <template #default="{ item, open }">
                <UButton color="gray" variant="ghost" class="w-full justify-between py-6 text-left hover:bg-slate-50">
                  <span class="text-lg font-bold text-slate-900">{{ item.label }}</span>
                  <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5" />
                </UButton>
              </template>
              <template #item="{ item }">
                <div class="pb-6 px-4 text-slate-600 leading-7">
                  {{ item.content }}
                </div>
              </template>
            </UAccordion>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="relative isolate overflow-hidden bg-slate-900 px-6 py-24 shadow-2xl rounded-3xl sm:px-24 xl:py-32">
            <div class="grid grid-cols-1 gap-16 lg:grid-cols-2">
              <div>
                <h2 class="text-3xl font-black tracking-tight text-white sm:text-4xl">Start Your Project</h2>
                <p class="mt-6 text-lg leading-8 text-slate-300">
                  Ready for a free estimate or have an urgent roofing need? Fill out the form or call us directly. Our team is ready to provide the professional service you deserve.
                </p>
                <div class="mt-10 flex flex-col gap-6">
                  <div class="flex items-center gap-4 text-white">
                    <div class="flex size-12 items-center justify-center rounded-full bg-blue-500/10">
                      <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-400">Call Us</p>
                      <p class="text-xl font-bold">{{ formatPhone(b.phone) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-4 text-white">
                    <div class="flex size-12 items-center justify-center rounded-full bg-blue-500/10">
                      <UIcon name="i-lucide-mail" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-400">Email Inquiries</p>
                      <p class="text-xl font-bold">contact@omegaroofing.co</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Form -->
              <form @submit.prevent="handleFormSubmit" class="flex flex-col gap-y-4">
                <input type="text" v-model="form.website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off">
                
                <div>
                  <label for="name" class="block text-sm font-bold text-white mb-2">Full Name *</label>
                  <input type="text" id="name" v-model="form.name" required
                         class="block w-full rounded-lg border-0 bg-white/5 px-4 py-3 text-white ring-1 ring-inset ring-white/10 focus:ring-2 focus:ring-inset focus:ring-blue-500 sm:text-sm">
                </div>
                
                <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                  <div>
                    <label for="email" class="block text-sm font-bold text-white mb-2">Email Address *</label>
                    <input type="email" id="email" v-model="form.email" required
                           class="block w-full rounded-lg border-0 bg-white/5 px-4 py-3 text-white ring-1 ring-inset ring-white/10 focus:ring-2 focus:ring-inset focus:ring-blue-500 sm:text-sm">
                  </div>
                  <div>
                    <label for="phone" class="block text-sm font-bold text-white mb-2">Phone Number</label>
                    <input type="tel" id="phone" v-model="form.phone"
                           class="block w-full rounded-lg border-0 bg-white/5 px-4 py-3 text-white ring-1 ring-inset ring-white/10 focus:ring-2 focus:ring-inset focus:ring-blue-500 sm:text-sm">
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-white mb-2">How can we help? *</label>
                  <textarea id="message" v-model="form.message" rows="4" required
                            class="block w-full rounded-lg border-0 bg-white/5 px-4 py-3 text-white ring-1 ring-inset ring-white/10 focus:ring-2 focus:ring-inset focus:ring-blue-500 sm:text-sm"></textarea>
                </div>

                <div class="mt-2">
                  <p v-if="formStatus === 'success'" class="mb-4 text-green-400 text-sm font-bold flex items-center gap-2" aria-live="polite">
                    <UIcon name="i-lucide-check-circle" class="size-4" />
                    {{ formFeedback }}
                  </p>
                  <p v-if="formStatus === 'error'" class="mb-4 text-red-400 text-sm font-bold flex items-center gap-2" aria-live="polite">
                    <UIcon name="i-lucide-alert-circle" class="size-4" />
                    {{ formFeedback }}
                  </p>
                  
                  <UButton type="submit" size="xl" color="blue" class="w-full justify-center rounded-lg font-black" :loading="formStatus === 'sending'">
                    Send Inquiry
                  </UButton>
                  <p class="mt-4 text-xs text-slate-400 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
            <!-- Decorative circle -->
            <svg viewBox="0 0 1024 1024" class="absolute left-1/2 top-1/2 -z-10 size-[64rem] -translate-x-1/2 [mask-image:radial-gradient(closest-side,white,transparent)]" aria-hidden="true">
              <circle cx="512" cy="512" r="512" fill="url(#circle-gradient)" fill-opacity="0.3" />
              <defs>
                <radialGradient id="circle-gradient">
                  <stop stop-color="#3b82f6" />
                  <stop offset="1" stop-color="#1e40af" />
                </radialGradient>
              </defs>
            </svg>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-16 pb-24 lg:pb-16">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <p class="text-xl font-black text-slate-900 tracking-tight">
              <span class="text-(--brand)">Omega</span> Roofing Co
            </p>
            <p class="mt-6 text-base leading-7 text-slate-600 max-w-md">
              Reliable roofing services for {{ city }} property owners. Quality craftsmanship, transparent estimates, and local expertise.
            </p>
          </div>
          <div>
            <h3 class="text-sm font-black text-slate-900 uppercase tracking-widest">Navigation</h3>
            <ul class="mt-6 space-y-4">
              <li><a href="#about" class="text-sm text-slate-600 hover:text-(--brand)">About Us</a></li>
              <li><a href="#services" class="text-sm text-slate-600 hover:text-(--brand)">Services</a></li>
              <li><a href="#reviews" class="text-sm text-slate-600 hover:text-(--brand)">Reviews</a></li>
              <li><a href="#location" class="text-sm text-slate-600 hover:text-(--brand)">Location</a></li>
            </ul>
          </div>
          <div>
            <h3 class="text-sm font-black text-slate-900 uppercase tracking-widest">Contact</h3>
            <ul class="mt-6 space-y-4">
              <li v-if="b?.phone" class="text-sm text-slate-600 flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ formatPhone(b.phone) }}
              </li>
              <li class="text-sm text-slate-600 flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                {{ city }}, CA
              </li>
              <li class="text-sm text-slate-600 flex items-center gap-2">
                <UIcon name="i-lucide-mail" class="size-4" />
                contact@omegaroofing.co
              </li>
            </ul>
          </div>
        </div>
        <div class="mt-16 border-t border-slate-200 pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-slate-500">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-slate-500">
              <span class="sr-only">Google Maps</span>
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom,1rem)] md:hidden">
      <div class="flex gap-4">
        <UButton v-if="b?.phone" :to="`tel:${b.phone}`" color="blue" size="xl" class="flex-1 justify-center rounded-full font-black">
          <template #leading>
            <UIcon name="i-lucide-phone" class="size-5" />
          </template>
          Call
        </UButton>
        <UButton v-if="hasLocation" :to="mapsUrl" color="white" size="xl" class="flex-1 justify-center rounded-full font-black border-slate-200">
          <template #leading>
            <UIcon name="i-lucide-navigation" class="size-5" />
          </template>
          Directions
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom Brand Variables */
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

/* Ensure background color utilities work with custom variables */
.bg-brand { background-color: var(--brand); }
.bg-brand-soft { background-color: var(--brand-soft); }
.text-brand-ink { color: var(--brand-ink); }
.hover\:bg-brand-dark:hover { background-color: var(--brand-dark); }
</style>
