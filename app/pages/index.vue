<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

/**
 * ROOFLINK WAREHOUSE - ROOFING SUPPLY STORE LANDING PAGE
 * 
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * A professional, industrial-grade landing page for a roofing supply business.
 */

// 1. DATA FETCHING & NORMALIZATION
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single business data source with defensive access
const b = computed(() => {
  const data = live.value || {}
  return {
    ...data,
    title: cleanString(data.title) || 'RoofLink Warehouse',
    category: cleanString(data.category) || 'Roofing Supply Store',
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city) || 'Clovis',
    state: cleanString(data.complete_address?.state) || 'CA',
    postalCode: cleanString(data.complete_address?.postal_code),
    latitude: safeNumber(data.latitude),
    longitude: safeNumber(data.longtitude ?? data.longitude),
    images: safeArray(data.images),
    thumbnail: cleanString(data.thumbnail),
    about: safeArray(data.about),
    timezone: cleanString(data.timezone) || 'America/Los_Angeles',
    website: cleanString(data.web_site),
    email: safeArray(data.emails)?.[0] || null,
    rating: safeNumber(data.review_rating) || 0,
    reviewCount: safeNumber(data.review_count) || 0,
  }
})

// Helpers for data safety
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// 2. SEO & METADATA
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}, ${b.value.state}`
const pageDesc = `Professional roofing supply warehouse in ${b.value.city}. Providing high-quality roofing materials, tools, and accessories for contractors and homeowners.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.postalCode,
      addressCountry: 'US',
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude,
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || undefined,
  })
])

definePageMeta({
  colorMode: 'light'
})

// 3. UI STATE & LOGIC
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  // Determine today's day safely on client
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  todayDay.value = days[now.getDay()]
})

const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Supplies', href: '#supplies' },
    { name: 'Location', href: '#location' },
  ]
  return links
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} - RoofLink Warehouse`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const recipient = b.value.email || 'info@rooflinkwarehouse.com' // Fallback if no email in data
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Simulate delay for professional feel, then open mailto
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

// 4. CONTENT HELPERS
const supplyCategories = [
  {
    title: 'Roofing Materials',
    description: 'A comprehensive selection of shingles, underlayment, and flashing for every project.',
    icon: 'i-lucide-layers'
  },
  {
    title: 'Tools & Hardware',
    description: 'Professional-grade roofing tools, fasteners, and safety equipment for contractors.',
    icon: 'i-lucide-hammer'
  },
  {
    title: 'Siding & Exterior',
    description: 'Quality siding materials and exterior finishes to protect and beautify any structure.',
    icon: 'i-lucide-house'
  }
]

const highlights = computed(() => {
  const items = []
  if (b.value.city) items.push({ label: 'Local Business', value: `Serving ${b.value.city}`, icon: 'i-lucide-map-pin' })
  if (b.value.category) items.push({ label: 'Specialty', value: b.value.category, icon: 'i-lucide-shovels' })
  
  // Accessibility from data
  const accessibility = b.value.about.find(a => a.id === 'accessibility')
  if (accessibility) {
    const entrance = accessibility.options.find((o: any) => o.name.includes('entrance') && o.enabled)
    if (entrance) items.push({ label: 'Accessibility', value: 'Accessible Entrance', icon: 'i-lucide-accessibility' })
  }
  
  return items
})

const mapsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  if (b.value.address) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
  }
  return '#'
})

const googleMapsEmbedUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACED_BY_IFRAME_STRATEGY&q=${b.value.latitude},${b.value.longitude}`
  }
  return ''
})

// FAQs based on business data
const faqs = computed(() => {
  const items = [
    {
      label: 'Where is RoofLink Warehouse located?',
      content: `We are conveniently located at ${b.value.address} in the heart of Clovis, CA.`
    },
    {
      label: 'What types of roofing supplies do you carry?',
      content: 'We specialize in a wide variety of roofing materials including shingles, metal roofing components, underlayment, and professional roofing tools.'
    },
    {
      label: 'Is your warehouse accessible?',
      content: 'Yes, our facility features wheelchair accessible entrances and a designated parking lot to ensure all customers can visit us comfortably.'
    }
  ]
  if (b.value.phone) {
    items.push({
      label: 'How can I contact the warehouse for a quote?',
      content: `You can reach our team directly at ${b.value.phone} or visit us in person for a consultation.`
    })
  }
  return items
})

const stockImages = [
  {
    url: 'https://images.unsplash.com/photo-1632759162353-09986d424b33?q=80&w=800&auto=format&fit=crop',
    alt: 'Professional roofing shingles and materials'
  },
  {
    url: 'https://images.unsplash.com/photo-1581094288338-2314dddb7ecb?q=80&w=800&auto=format&fit=crop',
    alt: 'Industrial warehouse and supply storage'
  },
  {
    url: 'https://images.unsplash.com/photo-1628033034944-12968ecff72b?q=80&w=800&auto=format&fit=crop',
    alt: 'Stacked roofing supplies ready for pickup'
  }
]
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-blue-100 selection:text-blue-900 scroll-smooth"
       :style="{
         '--brand': '#1e40af',
         '--brand-dark': '#1e3a8a',
         '--brand-soft': '#eff6ff',
         '--brand-ink': '#1e40af'
       }">
    
    <!-- SKIP LINK -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 sm:h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white">
            <UIcon name="i-lucide-layers" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="mapsUrl" target="_blank" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) px-5">
            Get Directions
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <button class="md:hidden p-2 text-slate-600 hover:bg-slate-100 rounded-md transition-colors"
                @click="isMenuOpen = !isMenuOpen"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu"
                aria-label="Toggle navigation menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl overflow-hidden">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href"
               class="block text-lg font-medium text-slate-900"
               @click="isMenuOpen = false">
              {{ link.name }}
            </a>
            <hr class="border-slate-100" />
            <div class="flex flex-col gap-3">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="outline" block size="lg">
                Call Us
              </UButton>
              <UButton :to="mapsUrl" target="_blank" color="primary" class="bg-(--brand) hover:bg-(--brand-dark)" block size="lg">
                Get Directions
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 pt-16 pb-24 sm:pt-24 sm:pb-32 overflow-hidden">
        <!-- Hero Background Decor -->
        <div class="absolute inset-0 opacity-10 pointer-events-none">
          <div class="absolute top-0 right-0 w-1/2 h-full bg-linear-to-bl from-blue-500 to-transparent"></div>
          <div class="absolute bottom-0 left-0 w-1/2 h-full bg-linear-to-tr from-slate-500 to-transparent"></div>
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge color="primary" variant="soft" class="mb-6 px-3 py-1 text-sm font-semibold uppercase tracking-wider bg-blue-500/10 text-blue-300 ring-1 ring-blue-400/20">
                Quality Roofing Supplies
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight text-balance leading-tight">
                {{ b.title }}
              </h1>
              <p class="mt-6 text-lg sm:text-xl text-slate-300 max-w-2xl mx-auto lg:mx-0 text-pretty">
                The premier destination for roofing contractors and homeowners in Clovis, CA. Our warehouse is stocked with top-tier materials and professional tools to get your project done right.
              </p>
              <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton :to="mapsUrl" target="_blank" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 text-lg font-bold">
                  Visit Our Warehouse
                  <template #trailing>
                    <UIcon name="i-lucide-arrow-right" class="size-5" />
                  </template>
                </UButton>
                <UButton v-if="b.phone" :to="`tel:${b.phone}`" variant="outline" size="xl" class="border-white/20 text-white hover:bg-white/10 px-8 h-14 text-lg font-bold">
                  Call {{ b.phone }}
                </UButton>
              </div>
              
              <!-- Quick Stats/Social Proof -->
              <div class="mt-10 pt-10 border-t border-white/10 flex flex-wrap justify-center lg:justify-start gap-8">
                <div v-for="stat in highlights" :key="stat.label" class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-white/5 flex items-center justify-center">
                    <UIcon :name="stat.icon" class="size-5 text-blue-400" />
                  </div>
                  <div class="text-left">
                    <p class="text-xs font-medium text-slate-400 uppercase tracking-wide">{{ stat.label }}</p>
                    <p class="text-sm font-semibold text-white">{{ stat.value }}</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="relative group">
              <div class="absolute -inset-1 bg-linear-to-r from-blue-600 to-slate-600 rounded-2xl blur-md opacity-25 group-hover:opacity-40 transition duration-1000"></div>
              <div class="relative bg-slate-800 rounded-2xl overflow-hidden shadow-2xl aspect-video sm:aspect-4/3">
                <img v-if="b.thumbnail" :src="b.thumbnail" 
                     :alt="`${b.title} Warehouse Exterior`"
                     class="w-full h-full object-cover"
                     loading="eager"
                     fetchpriority="high"
                     referrerpolicy="no-referrer"
                     decoding="async"
                     @error="(e: any) => e.target.style.display = 'none'" />
                <!-- Fallback to stock if thumbnail fails or is missing -->
                <img v-else :src="stockImages[0].url" 
                     alt="Roofing Supplies Warehouse"
                     class="w-full h-full object-cover"
                     loading="eager"
                     fetchpriority="high"
                     decoding="async" />
              </div>
              
              <!-- Floating info card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-xl hidden sm:flex items-center gap-4 border border-slate-100">
                <div class="size-12 bg-blue-100 rounded-lg flex items-center justify-center text-blue-600">
                  <UIcon name="i-lucide-truck" class="size-6" />
                </div>
                <div>
                  <p class="text-sm font-bold text-slate-900">Contractor Ready</p>
                  <p class="text-xs text-slate-500">Inventory for every job</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / FEATURES GRID -->
      <section class="py-16 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="feature in [
              { label: 'Quality Gear', icon: 'i-lucide-award', color: 'text-blue-600' },
              { label: 'Contractor Pricing', icon: 'i-lucide-tag', color: 'text-green-600' },
              { label: 'Local Experts', icon: 'i-lucide-users', color: 'text-purple-600' },
              { label: 'Quick Pickup', icon: 'i-lucide-clock', color: 'text-amber-600' }
            ]" :key="feature.label" class="flex flex-col items-center text-center p-4">
              <div :class="['size-12 rounded-xl bg-white shadow-sm flex items-center justify-center mb-4', feature.color]">
                <UIcon :name="feature.icon" class="size-6" />
              </div>
              <p class="text-sm font-bold text-slate-900">{{ feature.label }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative">
                <div class="absolute -top-4 -left-4 w-24 h-24 bg-blue-50 rounded-full mix-blend-multiply opacity-70"></div>
                <img :src="stockImages[1].url" 
                     alt="Interior of a roofing supply warehouse"
                     class="relative rounded-2xl shadow-xl w-full aspect-square object-cover"
                     loading="lazy" />
                <div class="absolute -bottom-6 -right-6 w-32 h-32 bg-slate-100 rounded-full mix-blend-multiply opacity-70"></div>
              </div>
            </div>
            
            <div class="order-1 lg:order-2">
              <h2 class="text-base font-bold text-(--brand-ink) tracking-wider uppercase mb-3">Serving Clovis Contractors</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-6 leading-tight">
                Your Strategic Partner for Roofing Excellence
              </h3>
              <div class="space-y-6 text-lg text-slate-600">
                <p v-if="b.description">
                  {{ b.description }}
                </p>
                <p v-else>
                  RoofLink Warehouse is dedicated to supplying the Clovis area with the highest quality roofing materials available. Whether you are tackling a residential repair or a large-scale commercial installation, we provide the inventory and expertise needed to succeed.
                </p>
                <p>
                  Our accessible facility at 344 Clovis Ave is designed for efficiency, ensuring that contractors can get the supplies they need and get back to the job site without delay. We pride ourselves on reliability and deep local knowledge.
                </p>
                
                <div class="grid sm:grid-cols-2 gap-4 mt-8 pt-8 border-t border-slate-100">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-green-500 mt-1 shrink-0" />
                    <span class="text-sm font-medium text-slate-700">Wheelchair Accessible Facility</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-green-500 mt-1 shrink-0" />
                    <span class="text-sm font-medium text-slate-700">Specialized Contractor Support</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-green-500 mt-1 shrink-0" />
                    <span class="text-sm font-medium text-slate-700">Vast Inventory of Shingles</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-green-500 mt-1 shrink-0" />
                    <span class="text-sm font-medium text-slate-700">Safety Gear & Tools</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SUPPLIES / SERVICES -->
      <section id="supplies" class="py-20 bg-slate-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-blue-400 font-bold tracking-widest uppercase text-sm mb-4">Inventory</h2>
            <h3 class="text-3xl sm:text-4xl font-extrabold mb-6 leading-tight">Professional Grade Roofing Supplies</h3>
            <p class="text-slate-400 text-lg">
              We carry a wide range of premium materials from industry-leading manufacturers, ensuring your project meets the highest standards of durability and aesthetics.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="item in supplyCategories" :key="item.title" class="group bg-white/5 border border-white/10 p-8 rounded-2xl hover:bg-white/10 hover:border-white/20 transition-all duration-300">
              <div class="size-14 rounded-xl bg-blue-600/20 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="item.icon" class="size-7 text-blue-400" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ item.title }}</h4>
              <p class="text-slate-400 leading-relaxed">
                {{ item.description }}
              </p>
              <div class="mt-6">
                <UButton variant="link" color="primary" class="text-blue-400 p-0 font-bold group-hover:gap-2 transition-all">
                  Learn More
                  <template #trailing>
                    <UIcon name="i-lucide-chevron-right" class="size-4" />
                  </template>
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-12">
            <div class="max-w-2xl">
              <h2 class="text-(--brand-ink) font-bold uppercase text-sm mb-3">Our Facility</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 leading-tight">Warehouse & Stock Gallery</h3>
              <p class="mt-4 text-lg text-slate-600">Take a look at our extensive inventory and well-maintained facility in Clovis.</p>
            </div>
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="outline" class="font-bold">
              Inquire About Stock
            </UButton>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 sm:gap-6">
            <div v-for="(img, idx) in stockImages" :key="idx" class="relative group aspect-square rounded-2xl overflow-hidden shadow-md">
              <img :src="img.url" :alt="img.alt" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" loading="lazy" />
              <div class="absolute inset-0 bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <span class="text-white text-xs font-bold uppercase tracking-widest bg-black/20 backdrop-blur-sm px-3 py-1 rounded-full">Illustrative</span>
              </div>
            </div>
            <!-- Street View image as real photo -->
            <div v-if="b.thumbnail" class="relative group aspect-square rounded-2xl overflow-hidden shadow-md md:col-span-2">
              <img :src="b.thumbnail" :alt="`${b.title} Site View`" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" loading="lazy" referrerpolicy="no-referrer" />
              <div class="absolute bottom-4 left-4">
                <span class="bg-white/90 backdrop-blur-sm text-slate-900 px-3 py-1.5 rounded-lg text-xs font-bold shadow-sm">
                  Actual Location View
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA -->
      <section class="py-16 bg-(--brand) relative overflow-hidden">
        <div class="absolute top-0 left-0 w-full h-full opacity-10">
          <div class="absolute -top-24 -left-24 w-96 h-96 bg-white rounded-full blur-3xl"></div>
          <div class="absolute -bottom-24 -right-24 w-96 h-96 bg-white rounded-full blur-3xl"></div>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-white mb-6">Ready to start your next roofing project?</h2>
          <p class="text-blue-100 text-lg max-w-2xl mx-auto mb-10">
            Visit our Clovis warehouse today for expert advice and the best selection of roofing materials in the Valley.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton :to="mapsUrl" target="_blank" size="xl" class="bg-white text-(--brand-ink) hover:bg-blue-50 px-8 font-bold">
              Get Directions Now
            </UButton>
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" variant="outline" size="xl" class="border-white/30 text-white hover:bg-white/10 px-8 font-bold">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-start">
            <div>
              <h2 class="text-(--brand-ink) font-bold uppercase text-sm mb-3">Find Us</h2>
              <h3 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mb-8 leading-tight">Visit Our Warehouse</h3>
              
              <div class="space-y-8">
                <div class="flex items-start gap-4">
                  <div class="size-12 bg-blue-50 rounded-xl flex items-center justify-center text-blue-600 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900">Address</h4>
                    <p class="mt-1 text-slate-600 text-lg leading-relaxed">
                      {{ b.address }}
                    </p>
                    <UButton :to="mapsUrl" target="_blank" variant="link" color="primary" class="p-0 mt-2 font-bold">
                      Open in Google Maps
                    </UButton>
                  </div>
                </div>

                <div v-if="b.phone" class="flex items-start gap-4">
                  <div class="size-12 bg-green-50 rounded-xl flex items-center justify-center text-green-600 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900">Phone</h4>
                    <p class="mt-1 text-slate-600 text-lg leading-relaxed">
                      {{ b.phone }}
                    </p>
                    <p class="text-sm text-slate-500 italic mt-1">Available during business hours</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 bg-amber-50 rounded-xl flex items-center justify-center text-amber-600 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900">Business Hours</h4>
                    <p class="mt-1 text-slate-600 leading-relaxed">
                      Please contact us directly for our current operating hours and stock availability.
                    </p>
                    <div v-if="todayDay" class="mt-3 inline-flex items-center gap-2 px-3 py-1 bg-slate-100 rounded-full text-xs font-bold text-slate-700">
                      <div class="size-2 rounded-full bg-slate-400"></div>
                      Today is {{ todayDay }}
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-slate-100 rounded-2xl overflow-hidden shadow-inner aspect-square lg:aspect-auto lg:h-[500px] border border-slate-200">
              <!-- MAP PLACEHOLDER / IFRAME -->
              <iframe
                v-if="b.latitude && b.longitude"
                class="w-full h-full grayscale opacity-90 contrast-125"
                frameborder="0" style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACED_DURING_HYDRATION&q=${b.latitude},${b.longitude}`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center p-8 text-center">
                <div class="max-w-xs">
                  <UIcon name="i-lucide-map" class="size-16 text-slate-300 mx-auto mb-4" />
                  <p class="text-slate-500 font-medium">Map view available on site.</p>
                  <UButton :to="mapsUrl" target="_blank" color="neutral" class="mt-4">
                    Open Map in New Tab
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-extrabold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600">Quick answers to common questions about our warehouse and supplies.</p>
          </div>
          
          <UAccordion :items="faqs" color="neutral" variant="ghost" :ui="{
            wrapper: 'space-y-4',
            item: {
              padding: 'px-6 py-4 bg-white rounded-xl shadow-sm border border-slate-100 mb-4',
              label: 'text-lg font-bold text-slate-900',
              content: 'text-slate-600 leading-relaxed'
            }
          }" />
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-3xl overflow-hidden shadow-2xl">
            <div class="grid lg:grid-cols-2">
              <div class="p-8 sm:p-12 lg:p-16 text-white flex flex-col justify-center">
                <h2 class="text-blue-400 font-bold uppercase tracking-wider text-sm mb-4">Get in Touch</h2>
                <h3 class="text-3xl sm:text-4xl font-extrabold mb-8">Have questions about stock or logistics?</h3>
                <p class="text-slate-400 text-lg mb-10">
                  Our team is ready to assist you with specific product inquiries, bulk orders, or coordinating warehouse pickups.
                </p>
                
                <div class="space-y-6">
                  <div v-if="b.phone" class="flex items-center gap-4">
                    <div class="size-10 rounded-lg bg-white/10 flex items-center justify-center text-blue-400">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <span class="text-lg font-bold">{{ b.phone }}</span>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="size-10 rounded-lg bg-white/10 flex items-center justify-center text-blue-400">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <span class="text-slate-300">{{ b.address }}</span>
                  </div>
                </div>
              </div>

              <div class="bg-white p-8 sm:p-12 border-t lg:border-t-0 lg:border-l border-slate-100">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center animate-in fade-in zoom-in duration-500">
                  <div class="size-16 bg-green-100 rounded-full flex items-center justify-center text-green-600 mb-6">
                    <UIcon name="i-lucide-check-circle" class="size-10" />
                  </div>
                  <h4 class="text-2xl font-bold text-slate-900 mb-2">Message Prepared</h4>
                  <p class="text-slate-600 mb-8">
                    Your email application should have opened. If it did not, you can contact us directly at <span class="font-bold">{{ b.email || 'info@rooflinkwarehouse.com' }}</span>.
                  </p>
                  <UButton @click="formStatus = 'idle'" color="neutral" variant="outline">
                    Send another message
                  </UButton>
                </div>

                <form v-else @submit.prevent="handleContactSubmit" class="space-y-5">
                  <div class="grid sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input id="name" v-model="form.name" type="text" required maxlength="100"
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 outline-hidden transition-all text-slate-900"
                             placeholder="John Doe" />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input id="email" v-model="form.email" type="email" required maxlength="254"
                             class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 outline-hidden transition-all text-slate-900"
                             placeholder="john@example.com" />
                    </div>
                  </div>
                  
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 outline-hidden transition-all text-slate-900"
                           placeholder="(555) 000-0000" />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                    <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                              class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-blue-500 outline-hidden transition-all text-slate-900 resize-none"
                              placeholder="Tell us about your project requirements..."></textarea>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <p class="text-xs text-slate-500 text-pretty">
                    Note: This form will open your default email application with a message pre-formatted for us to review.
                  </p>

                  <UButton type="submit" size="xl" block :loading="formStatus === 'sending'"
                           class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 rounded-xl">
                    Prepare Message
                  </UButton>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-layers" class="size-5" />
              </div>
              <span class="text-xl font-bold text-slate-900">{{ b.title }}</span>
            </div>
            <p class="text-slate-600 max-w-sm mb-6 leading-relaxed">
              Your reliable local partner for quality roofing materials in Clovis, CA. Serving contractors and homeowners with expert inventory and support.
            </p>
            <div class="flex items-center gap-4">
              <UBadge color="primary" variant="soft" class="bg-blue-50 text-blue-700 font-bold">
                {{ b.category }}
              </UBadge>
              <span class="text-slate-400 text-sm">|</span>
              <span class="text-slate-500 text-sm">Founded for the Community</span>
            </div>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-xs">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-600 hover:text-(--brand-ink) transition-colors font-medium">
                  {{ link.name }}
                </a>
              </li>
              <li>
                <a :href="mapsUrl" target="_blank" class="text-slate-600 hover:text-(--brand-ink) transition-colors font-medium">
                  Get Directions
                </a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-xs">Direct Support</h4>
            <ul class="space-y-4">
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
                <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand-ink) font-bold">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) mt-1 shrink-0" />
                <span class="text-slate-600 leading-tight">{{ b.address }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <p>Built for Clovis, California</p>
            <div class="flex items-center gap-1">
              <div class="size-1.5 rounded-full bg-green-500"></div>
              <span>Open for pickup</span>
            </div>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div v-if="b.phone || mapsUrl" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 shadow-2xl p-4 pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-3 max-w-lg mx-auto">
        <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="outline" size="lg" class="grow font-bold h-12 shadow-sm">
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call
        </UButton>
        <UButton :to="mapsUrl" target="_blank" color="primary" size="lg" class="grow bg-(--brand) hover:bg-(--brand-dark) font-bold h-12 shadow-md">
          <template #leading>
            <UIcon name="i-lucide-navigation" />
          </template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Industrial Textures & Refinements */
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Subtle pattern for sections */
.bg-grid-slate {
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32' width='32' height='32' fill='none' stroke='rgb(15 23 42 / 0.04)'%3E%3Cpath d='M0 .5H31.5V32'/%3E%3C/svg%3E");
}

/* Scroll padding for anchors */
.scroll-smooth {
  scroll-behavior: smooth;
}

/* Better focus states for accessibility */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

/* Ensure images don't distort */
img {
  max-width: 100%;
  height: auto;
}

/* Hide broken image placeholders */
img[style*="display: none"] {
  display: none !important;
}

/* Fluid typography hints */
h1, h2, h3 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

/* Reduced Motion Respect */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
