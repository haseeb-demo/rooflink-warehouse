<script setup lang="ts">
/**
 * RoofLink Warehouse - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback for safety, though b is the source of truth
const b = computed(() => live.value || {
  title: "RoofLink Warehouse",
  category: "Roofing supply store",
  address: "344 Clovis Ave, Clovis, CA 93612",
  phone: "(571) 737-1574",
  complete_address: {
    city: "Clovis",
    state: "California",
    postal_code: "93612",
    street: "344 Clovis Ave"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ]
})

// --- Helpers & Normalization ---
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

const businessName = computed(() => cleanString(b.value?.title) || 'RoofLink Warehouse')
const category = computed(() => cleanString(b.value?.category) || 'Roofing supply store')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Clovis')
const fullAddress = computed(() => cleanString(b.value?.address) || '')
const phone = computed(() => cleanString(b.value?.phone) || '')

// --- SEO & Meta ---
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoTitle = `${businessName.value} | ${category.value} in ${city.value}`
const seoDesc = `Find professional-grade roofing supplies at ${businessName.value} in ${city.value}, ${b.value?.complete_address?.state || 'CA'}. Serving local contractors and homeowners with quality materials.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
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
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    telephone: phone.value,
    image: b.value?.thumbnail || '',
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined
  })
])

// --- State & Interaction ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// --- Contact Logic ---
const handleContact = () => {
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )
  
  const mailtoUrl = `mailto:${phone.value ? 'info@rooflinkwarehouse.example' : ''}?subject=${subject}&body=${body}`
  
  // Since we don't have a confirmed email in data, we use a fallback if possible or show address
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Navigation Items ---
const navLinks = computed(() => {
  const links = [
    { name: 'About', href: '#about' },
    { name: 'Supplies', href: '#supplies' },
    { name: 'Location', href: '#location' }
  ]
  links.push({ name: 'Contact', href: '#contact' })
  return links
})

// --- Image Strategy ---
const heroImage = "https://images.unsplash.com/photo-1635424710928-0544e8512eae?auto=format&fit=crop&q=80&w=1200" // Illustrative high-quality roof
const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images)
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  return imgs.slice(0, 9)
})

// --- Features & Accessibility ---
const accessibilityOptions = computed(() => {
  const access = b.value?.about?.find(a => a.id === 'accessibility')
  return safeArray<{ name: string, enabled: boolean }>(access?.options).filter(o => o.enabled)
})

const faqItems = [
  { label: 'What types of roofing supplies do you carry?', content: 'We specialize in a wide range of professional roofing materials, including shingles, underlayment, flashing, and essential tools for both residential and commercial projects.' },
  { label: 'Do you offer local pickup in Clovis?', content: `Yes, we are conveniently located at ${b.value?.address || '344 Clovis Ave'} for easy material pickup.` },
  { label: 'Are your facilities accessible?', content: 'Yes, we provide wheelchair accessible entrances and parking lots to ensure all our customers can visit us comfortably.' },
  { label: 'How can I get a quote for materials?', content: 'The best way to get accurate pricing for your specific project is to call us directly or visit our warehouse in Old Town Clovis.' }
]
</script>

<template>
  <div 
    class="min-h-screen bg-white text-neutral-900 selection:bg-blue-100"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;"
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-neutral-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo -->
          <a href="#" class="flex items-center gap-2 group">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0 group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-warehouse" class="size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-neutral-900">{{ businessName }}</span>
          </a>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              class="text-sm font-medium text-neutral-600 hover:text-(--brand-ink) transition-colors"
            >
              {{ link.name }}
            </a>
            <UButton 
              label="Call Now" 
              icon="i-lucide-phone"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
              :to="`tel:${phone}`"
            />
          </nav>

          <!-- Mobile Menu Toggle -->
          <button 
            @click="toggleMenu"
            class="md:hidden p-2 text-neutral-600 outline-hidden"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-100 shadow-xl p-4 space-y-2"
        >
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href"
            @click="closeMenu"
            class="block px-4 py-3 text-lg font-medium text-neutral-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) rounded-xl transition-colors"
          >
            {{ link.name }}
          </a>
          <div class="pt-4 pb-2">
            <UButton 
              block
              size="lg"
              label="Call Us Directly" 
              icon="i-lucide-phone"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl"
              :to="`tel:${phone}`"
            />
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-8 pb-16 md:pt-16 md:pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <UBadge 
              v-if="category"
              :label="category"
              color="primary"
              variant="subtle"
              class="px-3 py-1 text-xs font-bold uppercase tracking-wider rounded-full"
            />
            
            <h1 class="text-4xl md:text-6xl font-extrabold text-neutral-900 tracking-tight leading-[1.1] text-balance">
              The Foundation of Every Great Roof in <span class="text-(--brand-ink)">{{ city }}</span>
            </h1>
            
            <p class="text-lg md:text-xl text-neutral-600 max-w-xl leading-relaxed text-pretty">
              Professional-grade roofing materials for contractors and homeowners. From high-quality shingles to essential tools, we provide the durability your project deserves.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                size="xl"
                label="Get a Quote" 
                icon="i-lucide-arrow-right"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg transition-transform hover:-translate-y-0.5"
                href="#contact"
              />
              <UButton 
                v-if="fullAddress"
                size="xl"
                variant="ghost"
                label="Visit Warehouse" 
                icon="i-lucide-map-pin"
                class="text-neutral-700 hover:bg-neutral-50 px-8 py-4 rounded-xl border border-neutral-200"
                href="#location"
              />
            </div>

            <!-- Quick Stats -->
            <div class="flex flex-wrap gap-8 pt-4 border-t border-neutral-100">
              <div v-if="city" class="space-y-1">
                <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest">Location</p>
                <p class="text-sm font-semibold text-neutral-900">Old Town {{ city }}</p>
              </div>
              <div v-if="accessibilityOptions.length" class="space-y-1">
                <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest">Accessibility</p>
                <p class="text-sm font-semibold text-neutral-900">Fully Accessible</p>
              </div>
              <div v-if="phone" class="space-y-1">
                <p class="text-xs font-bold text-neutral-400 uppercase tracking-widest">Response</p>
                <p class="text-sm font-semibold text-neutral-900">Same-Day Support</p>
              </div>
            </div>
          </div>

          <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl group">
            <img 
              :src="heroImage" 
              alt="Professional roofing materials and shingles"
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
              fetchpriority="high"
              decoding="async"
              referrerpolicy="no-referrer"
            />
            <div class="absolute inset-0 bg-linear-to-t from-black/40 via-transparent to-transparent pointer-events-none"></div>
            <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/10 backdrop-blur-md rounded-2xl border border-white/20 text-white">
              <p class="text-sm font-medium opacity-90">Now serving Clovis, Fresno, and the Central Valley</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Highlights Section -->
      <section id="about" class="py-20 bg-neutral-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-square rounded-2xl overflow-hidden shadow-md">
                  <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=600" alt="Construction materials" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
                <div class="aspect-video rounded-2xl bg-(--brand) flex flex-col items-center justify-center text-white p-6 text-center shadow-lg">
                  <UIcon name="i-lucide-check-circle" class="size-10 mb-2" />
                  <p class="font-bold">Contractor Grade</p>
                  <p class="text-xs opacity-80">Built for Professionals</p>
                </div>
              </div>
              <div class="pt-12 space-y-4">
                <div class="aspect-video rounded-2xl bg-white border border-neutral-200 flex flex-col items-center justify-center text-(--brand-ink) p-6 text-center shadow-sm">
                  <UIcon name="i-lucide-truck" class="size-10 mb-2" />
                  <p class="font-bold">Local Pickup</p>
                  <p class="text-xs opacity-80">Old Town Clovis</p>
                </div>
                <div class="aspect-square rounded-2xl overflow-hidden shadow-md">
                  <img src="https://images.unsplash.com/photo-1517048676732-d65bc937f952?auto=format&fit=crop&q=80&w=600" alt="Modern warehouse" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
              </div>
            </div>

            <div class="order-1 lg:order-2 space-y-8">
              <h2 class="text-3xl md:text-4xl font-bold text-neutral-900 leading-tight">
                Your Local Partner in Professional Roofing Supplies
              </h2>
              <div class="space-y-4 text-lg text-neutral-600 leading-relaxed">
                <p>
                  RoofLink Warehouse is more than just a supply store; we are a dedicated resource for the Clovis construction community. Our facility at 344 Clovis Ave is strategically positioned to provide quick access to the materials you need to keep your projects on schedule.
                </p>
                <p>
                  We prioritize quality and accessibility, offering a wheelchair-accessible facility and professional-grade inventory that meets the rigorous standards of the Central Valley's top roofing contractors.
                </p>
              </div>

              <div class="grid sm:grid-cols-2 gap-6 pt-4">
                <div v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-blue-100 flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-accessibility" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-neutral-700">{{ opt.name }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services/Supplies Section -->
      <section id="supplies" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16 space-y-4">
          <h2 class="text-3xl md:text-5xl font-bold text-neutral-900 tracking-tight">Premium Roofing Inventory</h2>
          <p class="text-xl text-neutral-600 max-w-2xl mx-auto">Everything needed for a complete, weather-proof installation.</p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-3 gap-8">
          <div v-for="item in [
            { title: 'Asphalt Shingles', desc: 'Various styles and colors from industry-leading manufacturers for lasting curb appeal.', icon: 'i-lucide-layers' },
            { title: 'Underlayment', desc: 'Superior moisture barriers and synthetic felt for secondary protection layers.', icon: 'i-lucide-shield-check' },
            { title: 'Flashing & Metal', desc: 'Drip edges, valley flashing, and custom metal components for critical junctions.', icon: 'i-lucide-component' },
            { title: 'Roof Vents', desc: 'Attic ventilation systems to improve energy efficiency and roof longevity.', icon: 'i-lucide-wind' },
            { title: 'Sealants & Adhesives', desc: 'High-grade roof cements and weather-proofing adhesives for all surfaces.', icon: 'i-lucide-droplets' },
            { title: 'Installation Tools', desc: 'Nails, hammers, cutters, and professional safety equipment for roofing crews.', icon: 'i-lucide-hammer' }
          ]" :key="item.title" class="p-8 rounded-3xl bg-white border border-neutral-100 shadow-xs hover:shadow-xl transition-all hover:-translate-y-1 group">
            <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:scale-110 transition-transform">
              <UIcon :name="item.icon" class="size-8" />
            </div>
            <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ item.title }}</h3>
            <p class="text-neutral-600 leading-relaxed">{{ item.desc }}</p>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-20 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-12">
          <h2 class="text-3xl font-bold">Inside RoofLink Warehouse</h2>
          <p class="text-neutral-400 mt-2">Take a look at our facility and inventory in Clovis.</p>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-3 gap-4">
          <div 
            v-for="(img, idx) in galleryImages" 
            :key="img"
            :class="idx === 0 ? 'col-span-2 row-span-2 h-[400px] md:h-[600px]' : 'h-[200px] md:h-[290px]'"
            class="rounded-2xl overflow-hidden group relative"
          >
            <img 
              :src="img" 
              :alt="`Gallery image ${idx + 1} of ${businessName}`"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              loading="lazy"
              referrerpolicy="no-referrer"
              @error="(e) => (e.target as HTMLImageElement).parentElement?.remove()"
            />
            <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity"></div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-white scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-3xl font-bold text-neutral-900">Common Questions</h2>
            <p class="text-neutral-600">Everything you need to know about sourcing your supplies.</p>
          </div>
          <UAccordion 
            :items="faqItems" 
            class="space-y-4"
            variant="ghost"
            :ui="{ 
              item: { padding: 'px-4 pb-4 pt-2 text-neutral-600 leading-relaxed' },
              trigger: 'text-left font-bold text-neutral-900 text-lg py-4 px-4 hover:bg-neutral-50 rounded-xl transition-colors'
            }"
          />
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-neutral-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info Column -->
            <div class="space-y-12">
              <div>
                <h2 class="text-4xl font-extrabold text-neutral-900 tracking-tight">Connect With Our Team</h2>
                <p class="mt-4 text-xl text-neutral-600 leading-relaxed">
                  Need to check inventory or request a bulk quote? Our specialists are ready to help you find exactly what your project requires.
                </p>
              </div>

              <div class="space-y-8">
                <div v-if="phone" class="flex gap-6 items-start">
                  <div class="size-12 bg-white rounded-2xl shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0 border border-neutral-100">
                    <UIcon name="i-lucide-phone-call" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 uppercase text-xs tracking-widest mb-1">Direct Line</h3>
                    <a :href="`tel:${phone}`" class="text-2xl font-bold text-(--brand-ink) hover:underline">{{ phone }}</a>
                    <p class="text-neutral-500 mt-1">Available for quick inventory checks.</p>
                  </div>
                </div>

                <div v-if="fullAddress" class="flex gap-6 items-start">
                  <div class="size-12 bg-white rounded-2xl shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0 border border-neutral-100">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-neutral-900 uppercase text-xs tracking-widest mb-1">Visit Us</h3>
                    <p class="text-xl font-bold text-neutral-800">{{ fullAddress }}</p>
                    <p class="text-neutral-500 mt-1">Located in the heart of Old Town Clovis.</p>
                  </div>
                </div>
              </div>

              <!-- Today's Highlight -->
              <div class="p-6 bg-(--brand-soft) rounded-3xl border border-blue-100">
                <div class="flex items-center gap-3 text-(--brand-ink) mb-2">
                  <UIcon name="i-lucide-info" class="size-5" />
                  <span class="font-bold">Contact Notice</span>
                </div>
                <p class="text-sm text-blue-900 leading-relaxed">
                  For immediate material pricing and availability, we recommend calling us during standard business hours.
                </p>
              </div>
            </div>

            <!-- Form Column -->
            <div class="bg-white p-8 md:p-12 rounded-[2.5rem] shadow-xl border border-neutral-100 relative overflow-hidden">
              <div v-if="formStatus === 'success'" class="text-center py-12 space-y-6">
                <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check-circle" class="size-12" />
                </div>
                <h3 class="text-3xl font-bold text-neutral-900">Message Ready</h3>
                <p class="text-lg text-neutral-600">Your email application should have opened. If it didn't, please contact us directly at our phone number.</p>
                <UButton 
                  label="Send Another Message" 
                  variant="outline" 
                  class="mt-4"
                  @click="formStatus = 'idle'"
                />
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-neutral-700 ml-1">Full Name</label>
                    <input 
                      id="name"
                      v-model="contactForm.name"
                      type="text" 
                      required
                      maxlength="100"
                      placeholder="John Doe"
                      class="w-full px-5 py-4 bg-neutral-50 border border-neutral-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-700 ml-1">Email Address</label>
                    <input 
                      id="email"
                      v-model="contactForm.email"
                      type="email" 
                      required
                      maxlength="254"
                      placeholder="john@example.com"
                      class="w-full px-5 py-4 bg-neutral-50 border border-neutral-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-neutral-700 ml-1">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel" 
                    maxlength="30"
                    placeholder="(555) 000-0000"
                    class="w-full px-5 py-4 bg-neutral-50 border border-neutral-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-700 ml-1">How can we help?</label>
                  <textarea 
                    id="message"
                    v-model="contactForm.message"
                    required
                    maxlength="2000"
                    rows="4"
                    placeholder="Tell us about your roofing supply needs..."
                    class="w-full px-5 py-4 bg-neutral-50 border border-neutral-200 rounded-2xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit"
                    block
                    size="xl"
                    :loading="formStatus === 'sending'"
                    label="Send Enquiry" 
                    icon="i-lucide-send"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-5 rounded-2xl shadow-lg transition-transform hover:-translate-y-0.5 active:translate-y-0"
                  />
                  <p class="mt-4 text-center text-xs text-neutral-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="space-y-8">
            <div class="inline-flex items-center gap-2 px-4 py-2 bg-neutral-100 rounded-full text-neutral-700 text-sm font-bold">
              <UIcon name="i-lucide-navigation" class="size-4" />
              Directions
            </div>
            <h2 class="text-4xl font-extrabold text-neutral-900 leading-tight">Centrally Located in Clovis</h2>
            <div class="space-y-6 text-lg text-neutral-600">
              <p>Find us in the heart of Clovis, easily accessible from the CA-168 and North Clovis Avenue. Our warehouse is positioned to serve the entire Fresno Metropolitan Area efficiently.</p>
              
              <div class="p-6 bg-white border border-neutral-200 rounded-3xl shadow-sm space-y-4">
                <div class="flex items-center gap-4">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  <span class="font-bold text-neutral-900">{{ fullAddress }}</span>
                </div>
                <UButton 
                  label="Open in Google Maps" 
                  variant="outline"
                  icon="i-lucide-external-link"
                  class="w-full justify-center rounded-xl"
                  :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`"
                  target="_blank"
                />
              </div>
            </div>
          </div>

          <div class="h-[500px] bg-neutral-100 rounded-[2.5rem] overflow-hidden border border-neutral-200 shadow-inner relative group">
            <iframe
              v-if="fullAddress"
              width="100%"
              height="100%"
              frameborder="0"
              style="border:0"
              :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${encodeURIComponent(fullAddress)}`"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer"
              class="opacity-90 grayscale group-hover:grayscale-0 transition-all duration-700"
            ></iframe>
            <!-- Placeholder for maps if key is missing or for demo -->
            <div v-else class="flex items-center justify-center h-full text-neutral-400 flex-col gap-4">
              <UIcon name="i-lucide-map" class="size-16 opacity-20" />
              <p>Map View Unavailable</p>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white pt-20 pb-10 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16">
        <div class="space-y-6">
          <div class="flex items-center gap-2">
            <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
              <UIcon name="i-lucide-warehouse" class="size-5" />
            </div>
            <span class="text-xl font-bold tracking-tight">{{ businessName }}</span>
          </div>
          <p class="text-neutral-400 leading-relaxed">
            Premium roofing materials and supplies for the Clovis and Fresno area. Dedicated to contractor success and quality installations.
          </p>
        </div>

        <div>
          <h4 class="text-sm font-bold uppercase tracking-widest text-neutral-500 mb-6">Quick Links</h4>
          <ul class="space-y-4">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" class="text-neutral-300 hover:text-white transition-colors">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="text-sm font-bold uppercase tracking-widest text-neutral-500 mb-6">Warehouse</h4>
          <address class="not-italic text-neutral-300 space-y-4">
            <p v-if="fullAddress">{{ fullAddress }}</p>
            <p v-if="phone">
              <a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a>
            </p>
          </address>
        </div>

        <div>
          <h4 class="text-sm font-bold uppercase tracking-widest text-neutral-500 mb-6">Accessibility</h4>
          <div class="flex flex-wrap gap-2">
            <UBadge 
              v-for="opt in accessibilityOptions" 
              :key="opt.name" 
              :label="opt.name"
              color="neutral" 
              variant="subtle"
              class="bg-white/5 text-neutral-400 border-transparent text-[10px]"
            />
          </div>
        </div>
      </div>
      
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-10 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
        <p class="text-sm text-neutral-500">
          © {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
        </p>
        <div class="flex gap-8 text-neutral-500 text-sm">
          <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
          <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-neutral-100 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <div class="flex gap-3 max-w-lg mx-auto">
        <UButton 
          v-if="phone"
          block
          size="xl"
          icon="i-lucide-phone"
          label="Call Now"
          class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl"
          :to="`tel:${phone}`"
        />
        <UButton 
          v-if="fullAddress"
          size="xl"
          icon="i-lucide-navigation"
          class="bg-neutral-100 hover:bg-neutral-200 text-neutral-900 border-none rounded-xl"
          aria-label="Directions"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`"
          target="_blank"
        />
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth focus rings */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 4px;
}

/* Custom selection color */
::selection {
  background-color: var(--brand-soft);
  color: var(--brand-ink);
}

/* Hide scrollbar for clean UI */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
