<script setup lang="ts">
/**
 * Integrity Roofing - Professional Roofing Services in Fresno, CA
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Data Normalization
const b = computed(() => {
  const d = liveData.value || {}
  return {
    title: cleanString(d.title) || 'Integrity Roofing',
    category: cleanString(d.category) || 'Roofing Contractor',
    categories: safeArray(d.categories),
    description: cleanString(d.description),
    address: cleanString(d.address),
    complete_address: d.complete_address || {},
    phone: cleanString(d.phone),
    web_site: cleanString(d.web_site),
    review_rating: safeNumber(d.review_rating),
    review_count: safeNumber(d.review_count),
    reviews: safeArray(d.user_reviews).map(r => ({
      ...r,
      id: r.review_id || Math.random().toString(36),
      name: cleanString(r.Name) || 'Verified Customer',
      rating: safeNumber(r.Rating) || 5,
      text: cleanString(r.text_original || r.Description || r.text_translated),
      date: cleanString(r.published_at) || cleanString(r.When),
      avatar: r.ProfilePicture,
      images: safeArray(r.Images)
    })).filter(r => r.text.length > 10).slice(0, 6),
    hours: d.open_hours || {},
    coords: {
      lat: safeNumber(d.latitude),
      lng: safeNumber(d.longtitude ?? d.longitude)
    },
    thumbnail: d.thumbnail,
    images: safeArray(d.images),
    attributes: safeArray(d.about)
      .flatMap(g => safeArray(g.options))
      .filter(o => o.enabled)
      .map(o => o.name),
    email: safeArray(d.emails)?.[0] || ''
  }
})

// 3. SEO & Meta
const city = b.value.complete_address?.city || 'Fresno'
const pageTitle = `${b.value.title} | Professional ${b.value.category} in ${city}`
const pageDesc = `Reliable roofing services in ${city}. ${b.value.review_rating} star rated with ${b.value.review_count} reviews. Specializing in repairs, inspections, and emergency roofing.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// 4. Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// 5. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      addressRegion: b.value.complete_address?.state,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country
    },
    geo: b.value.coords.lat && b.value.coords.lng ? {
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    telephone: b.value.phone,
    rating: b.value.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined,
    image: b.value.thumbnail || 'https://images.unsplash.com/photo-1633050488507-33b8a370dfcd?q=80&w=1200&auto=format&fit=crop'
  })
])

// 6. UI State & Logic
const isMenuOpen = ref(false)
const todayDay = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Form Handler
const handleContact = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = b.value.email || 'office@integrityroofingfresno.com' // Fallback to descriptive placeholder if null
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  // Simulate a slight delay for better UX feel before opening app
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 400)
}

// Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const getDirectionsUrl = () => {
  if (b.value.coords.lat && b.value.coords.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.coords.lat},${b.value.coords.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
}

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100" 
       style="--brand: #2563eb; --brand-dark: #1d4ed8; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 bg-white px-4 py-2 shadow-lg rounded-md z-100">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0 shadow-sm">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="text-xl font-extrabold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
          <UButton 
            :to="`tel:${b.phone}`" 
            color="primary" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600" 
          @click="toggleMenu"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a href="#about" @click="closeMenu" class="px-4 py-3 rounded-lg hover:bg-slate-50 font-medium">About</a>
          <a href="#services" @click="closeMenu" class="px-4 py-3 rounded-lg hover:bg-slate-50 font-medium">Services</a>
          <a href="#reviews" @click="closeMenu" class="px-4 py-3 rounded-lg hover:bg-slate-50 font-medium">Reviews</a>
          <a href="#contact" @click="closeMenu" class="px-4 py-3 rounded-lg hover:bg-slate-50 font-medium text-(--brand)">Contact Us</a>
          <div class="pt-2 border-t border-slate-50">
            <UButton block :to="`tel:${b.phone}`" class="bg-(--brand) py-4 rounded-xl text-lg font-bold">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden bg-slate-900">
        <!-- Background Image with Overlay -->
        <div class="absolute inset-0 z-0">
          <img 
            src="https://images.unsplash.com/photo-1633050488507-33b8a370dfcd?q=80&w=1920&auto=format&fit=crop" 
            class="w-full h-full object-cover object-center opacity-40 scale-105 motion-safe:animate-slow-zoom"
            alt="New roof installation background"
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-slate-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32 grid lg:grid-cols-2 gap-12 items-center">
          <div class="text-white">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-white/10 backdrop-blur-md rounded-full border border-white/20 mb-6">
              <span class="size-2 rounded-full bg-emerald-400 animate-pulse"></span>
              <span class="text-xs font-bold uppercase tracking-widest text-emerald-100">Serving {{ city }} & Surroundings</span>
            </div>
            
            <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tight mb-6 leading-[1.1] text-balance">
              Quality Roofing with <span class="text-blue-400">Integrity</span> in Every Shingle.
            </h1>
            
            <p class="text-lg lg:text-xl text-slate-300 mb-10 max-w-xl text-pretty leading-relaxed">
              Professional roofing solutions you can trust. From emergency repairs to complete replacements, Chad and his expert crew deliver top-notch work at a fair price.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                size="xl" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-10 py-5 rounded-2xl shadow-xl shadow-blue-500/20"
                :to="`tel:${b.phone}`"
              >
                Get a Free Quote
              </UButton>
              <UButton 
                size="xl" 
                variant="outline"
                class="border-white/30 text-white hover:bg-white/10 px-10 py-5 rounded-2xl"
                href="#services"
              >
                Our Services
              </UButton>
            </div>

            <!-- Trust Badge -->
            <div v-if="b.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex -space-x-2">
                <UAvatar 
                  v-for="r in b.reviews.slice(0, 3)" 
                  :key="r.id"
                  :src="r.avatar" 
                  size="sm"
                  class="ring-2 ring-slate-900"
                />
              </div>
              <div class="text-sm">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4" />
                </div>
                <span class="text-slate-400">{{ b.review_rating }} Rating ({{ b.review_count }} Reviews)</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="relative z-20 -mt-10 max-w-6xl mx-auto px-4">
        <div class="bg-white rounded-3xl shadow-2xl border border-slate-100 p-8 grid md:grid-cols-4 gap-8">
          <div class="flex flex-col items-center text-center">
            <UIcon name="i-lucide-award" class="size-8 text-(--brand) mb-2" />
            <span class="text-2xl font-bold text-slate-900">{{ b.review_rating }} / 5</span>
            <span class="text-xs text-slate-500 uppercase tracking-widest font-semibold">Customer Rating</span>
          </div>
          <div class="flex flex-col items-center text-center border-slate-100 md:border-l">
            <UIcon name="i-lucide-clock" class="size-8 text-(--brand) mb-2" />
            <span class="text-2xl font-bold text-slate-900">Emergency</span>
            <span class="text-xs text-slate-500 uppercase tracking-widest font-semibold">Response Available</span>
          </div>
          <div class="flex flex-col items-center text-center border-slate-100 md:border-l">
            <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand) mb-2" />
            <span class="text-2xl font-bold text-slate-900">{{ city }}</span>
            <span class="text-xs text-slate-500 uppercase tracking-widest font-semibold">Locally Owned</span>
          </div>
          <div class="flex flex-col items-center text-center border-slate-100 md:border-l">
            <UIcon name="i-lucide-check-circle" class="size-8 text-(--brand) mb-2" />
            <span class="text-2xl font-bold text-slate-900">Honest Quotes</span>
            <span class="text-xs text-slate-500 uppercase tracking-widest font-semibold">No Hidden Fees</span>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 lg:py-32 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="absolute -top-10 -left-10 size-64 bg-blue-50 rounded-full blur-3xl opacity-60"></div>
              <h2 class="text-4xl lg:text-5xl font-extrabold text-slate-900 mb-8 tracking-tight">More Than Just a Name: It's Our Promise.</h2>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                Integrity Roofing, led by Chad, was built on the foundation of honesty and professional excellence. We understand that your roof is the most critical protection for your home and family.
              </p>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Reviewers consistently highlight our commitment to transparency—we text photos throughout the repair process so you know exactly what is happening on your roof. We use higher-quality materials than the competition to ensure lasting results.
              </p>
              
              <ul class="space-y-4 mb-10">
                <li v-for="item in ['Owner-led inspections', 'Transparent photo progress', 'High-grade roofing materials', 'Impeccable cleanup process']" 
                    :key="item" class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check" class="size-5 text-emerald-500 shrink-0" />
                  {{ item }}
                </li>
              </ul>

              <div class="flex items-center gap-6 p-6 bg-(--brand-soft) rounded-2xl border border-blue-100">
                <div class="size-16 rounded-full bg-white shadow-md flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-user" class="size-8 text-(--brand)" />
                </div>
                <div>
                  <p class="text-sm font-semibold text-(--brand-ink) uppercase tracking-wider mb-1">Founder & Owner</p>
                  <p class="text-xl font-bold text-slate-900">Chad at Integrity Roofing</p>
                </div>
              </div>
            </div>
            
            <div class="grid grid-cols-2 gap-6">
              <div class="space-y-6">
                <img src="https://images.unsplash.com/photo-1628413993904-94ecb60f1239?q=80&w=400&auto=format&fit=crop" 
                     class="rounded-3xl shadow-lg w-full aspect-4/5 object-cover" alt="Roof construction" loading="lazy" />
                <div class="bg-slate-900 p-8 rounded-3xl text-white text-center">
                  <p class="text-4xl font-bold mb-1">5★</p>
                  <p class="text-slate-400 text-sm font-medium">Average Review</p>
                </div>
              </div>
              <div class="pt-12 space-y-6">
                <div class="bg-(--brand) p-8 rounded-3xl text-white text-center">
                  <p class="text-4xl font-bold mb-1">100%</p>
                  <p class="text-blue-100 text-sm font-medium">Locally Focused</p>
                </div>
                <img src="https://images.unsplash.com/photo-1516714819001-8ee7a13b71d7?q=80&w=400&auto=format&fit=crop" 
                     class="rounded-3xl shadow-lg w-full aspect-4/5 object-cover" alt="Roof shingles detail" loading="lazy" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-widest mb-3">Our Expertise</h2>
          <p class="text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight mb-6">Built to Last, Protected to Endure.</p>
          <p class="max-w-2xl mx-auto text-slate-600 text-lg">We provide comprehensive roofing services tailored to the Fresno climate, ensuring your home stays dry through every storm.</p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-3 gap-8">
          <!-- Card 1 -->
          <div class="bg-white p-10 rounded-3xl shadow-sm hover:shadow-xl transition-all border border-slate-100 group">
            <div class="size-16 bg-blue-50 rounded-2xl flex items-center justify-center mb-8 group-hover:bg-(--brand) transition-colors">
              <UIcon name="i-lucide-home" class="size-8 text-(--brand) group-hover:text-white" />
            </div>
            <h3 class="text-2xl font-bold text-slate-900 mb-4">Residential Roofing</h3>
            <p class="text-slate-600 leading-relaxed mb-6">Complete roof replacements and new installations using premium shingles and weatherproofing systems. Built for Fresno heat and winter rains.</p>
            <ul class="space-y-3">
              <li class="flex items-center gap-2 text-sm font-medium text-slate-500">
                <UIcon name="i-lucide-check" class="size-4 text-emerald-500" /> Architectural Shingles
              </li>
              <li class="flex items-center gap-2 text-sm font-medium text-slate-500">
                <UIcon name="i-lucide-check" class="size-4 text-emerald-500" /> Underlayment Systems
              </li>
            </ul>
          </div>

          <!-- Card 2 -->
          <div class="bg-white p-10 rounded-3xl shadow-sm hover:shadow-xl transition-all border border-slate-100 group">
            <div class="size-16 bg-blue-50 rounded-2xl flex items-center justify-center mb-8 group-hover:bg-(--brand) transition-colors">
              <UIcon name="i-lucide-wrench" class="size-8 text-(--brand) group-hover:text-white" />
            </div>
            <h3 class="text-2xl font-bold text-slate-900 mb-4">Emergency Repairs</h3>
            <p class="text-slate-600 leading-relaxed mb-6">Storm damage or unexpected leaks? We specialize in quick, effective repairs that prevent further damage to your interior ceilings.</p>
            <ul class="space-y-3">
              <li class="flex items-center gap-2 text-sm font-medium text-slate-500">
                <UIcon name="i-lucide-check" class="size-4 text-emerald-500" /> Leak Detection
              </li>
              <li class="flex items-center gap-2 text-sm font-medium text-slate-500">
                <UIcon name="i-lucide-check" class="size-4 text-emerald-500" /> Tarping & Patching
              </li>
            </ul>
          </div>

          <!-- Card 3 -->
          <div class="bg-white p-10 rounded-3xl shadow-sm hover:shadow-xl transition-all border border-slate-100 group">
            <div class="size-16 bg-blue-50 rounded-2xl flex items-center justify-center mb-8 group-hover:bg-(--brand) transition-colors">
              <UIcon name="i-lucide-search" class="size-8 text-(--brand) group-hover:text-white" />
            </div>
            <h3 class="text-2xl font-bold text-slate-900 mb-4">Roof Inspections</h3>
            <p class="text-slate-600 leading-relaxed mb-6">Buying a home or checking for storm wear? Chad provides thorough inspections with detailed photo evidence and fair repair quotes.</p>
            <ul class="space-y-3">
              <li class="flex items-center gap-2 text-sm font-medium text-slate-500">
                <UIcon name="i-lucide-check" class="size-4 text-emerald-500" /> Pre-purchase Inspections
              </li>
              <li class="flex items-center gap-2 text-sm font-medium text-slate-500">
                <UIcon name="i-lucide-check" class="size-4 text-emerald-500" /> Damage Assessments
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Customer Feedback / Reviews -->
      <section id="reviews" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight">Voices of Integrity</h2>
              <p class="text-lg text-slate-600 mt-4 max-w-xl">Don't just take our word for it—read why your neighbors in Fresno trust Chad and the crew for their roofing needs.</p>
            </div>
            <div class="bg-(--brand-soft) p-6 rounded-3xl border border-blue-100 flex items-center gap-6">
              <div class="text-4xl font-black text-(--brand-ink)">{{ b.review_rating }}</div>
              <div>
                <div class="flex gap-1 text-amber-500 mb-1">
                  <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5 fill-current" />
                </div>
                <p class="text-sm font-bold text-slate-500 uppercase tracking-wider">Based on {{ b.review_count }} Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in b.reviews" 
              :key="review.id"
              class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar :src="review.avatar" size="lg" class="shadow-sm" />
                  <div>
                    <p class="font-bold text-slate-900 leading-tight">{{ review.name }}</p>
                    <p class="text-xs text-slate-400">{{ review.date }}</p>
                  </div>
                </div>
                <div class="flex gap-1 text-amber-500 mb-4">
                  <UIcon name="i-lucide-star" v-for="i in review.rating" :key="i" class="size-4 fill-current" />
                </div>
                <blockquote class="text-slate-600 leading-relaxed italic line-clamp-6">
                  "{{ review.text }}"
                </blockquote>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="b.reviews.some(r => r.images.length > 0)" class="py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-4xl font-extrabold mb-4">Our Work in Action</h2>
          <p class="text-slate-400">Photos submitted by our satisfied customers during and after the roofing process.</p>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="columns-2 md:columns-3 lg:columns-4 gap-4 space-y-4">
            <template v-for="r in b.reviews">
              <img 
                v-for="(img, idx) in r.images" 
                :key="`${r.id}-${idx}`"
                :src="img" 
                class="w-full rounded-2xl shadow-lg hover:scale-102 transition-transform cursor-pointer"
                alt="Roofing project photo"
                loading="lazy"
              />
            </template>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl md:text-5xl font-black text-white mb-8 tracking-tight">Need a roofer you can trust?</h2>
          <div class="flex flex-col sm:flex-row gap-6 justify-center">
            <UButton 
              :to="`tel:${b.phone}`" 
              size="xl" 
              class="bg-white text-(--brand-ink) font-black px-12 py-6 rounded-2xl shadow-2xl"
            >
              Call Chad Now: {{ b.phone }}
            </UButton>
            <UButton 
              href="#contact" 
              size="xl" 
              variant="outline"
              class="border-white/30 text-white font-bold px-12 py-6 rounded-2xl hover:bg-white/10"
            >
              Send Message
            </UButton>
          </div>
          <p class="text-blue-100 mt-8 font-medium">Serving all of Fresno, CA and surrounding areas.</p>
        </div>
      </section>

      <!-- Contact & Info Section -->
      <section id="contact" class="py-24 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Info Column -->
            <div>
              <h2 class="text-4xl font-extrabold text-slate-900 mb-8 tracking-tight">Get in Touch</h2>
              <p class="text-lg text-slate-600 mb-12 leading-relaxed">
                Whether it's a minor leak or a full roof replacement, Chad and the Integrity Roofing crew are ready to help. Reach out via phone or the form below.
              </p>

              <div class="space-y-10">
                <div class="flex gap-6">
                  <div class="size-14 bg-blue-50 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Direct Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand) transition-colors">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>

                <div v-if="b.address" class="flex gap-6">
                  <div class="size-14 bg-blue-50 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Location</p>
                    <p class="text-lg font-bold text-slate-900 mb-2">{{ b.address }}</p>
                    <UButton variant="link" :to="getDirectionsUrl()" target="_blank" class="p-0 text-(--brand) font-bold">
                      Get Directions <UIcon name="i-lucide-arrow-right" class="size-4" />
                    </UButton>
                  </div>
                </div>

                <div v-if="Object.keys(b.hours).length > 0" class="flex gap-6">
                  <div class="size-14 bg-blue-50 rounded-2xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div class="grow">
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-3">Service Hours</p>
                    <div class="grid grid-cols-2 sm:grid-cols-1 gap-y-2">
                      <div 
                        v-for="(h, day) in b.hours" 
                        :key="day" 
                        class="flex justify-between text-sm max-w-xs"
                        :class="day === todayDay ? 'font-bold text-(--brand-ink)' : 'text-slate-600'"
                      >
                        <span>{{ day }}</span>
                        <span>{{ Array.isArray(h) ? h[0] : h }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="bg-white p-8 lg:p-12 rounded-[2.5rem] border border-slate-100 shadow-2xl relative overflow-hidden">
              <div class="absolute top-0 right-0 p-8 text-slate-50 select-none pointer-events-none">
                <UIcon name="i-lucide-mail" class="size-32" />
              </div>
              
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Tell us about your roofing needs and we'll contact you shortly.</p>

              <form @submit.prevent="handleContact" class="space-y-5 relative">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all bg-slate-50/50"
                      placeholder="John Doe"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all bg-slate-50/50"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone Number (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all bg-slate-50/50"
                    placeholder="(555) 000-0000"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">What do you need help with?</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-5 py-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all bg-slate-50/50 resize-none"
                    placeholder="Describe your roof issue..."
                  ></textarea>
                </div>

                <UButton 
                  type="submit" 
                  block 
                  size="xl" 
                  :disabled="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-5 rounded-xl shadow-lg shadow-blue-500/20 disabled:opacity-50"
                >
                  {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send My Message' }}
                </UButton>

                <p class="text-center text-xs text-slate-400">
                  By clicking send, your email app will open with your message ready.
                </p>

                <!-- Feedback -->
                <div v-if="formStatus === 'success'" class="mt-4 p-4 bg-emerald-50 text-emerald-700 rounded-xl text-sm border border-emerald-100" aria-live="polite">
                  <p class="font-bold mb-1">Your email app should have opened.</p>
                  <p>If it didn't, please email us directly at {{ b.email || 'office@integrityroofingfresno.com' }}.</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-4xl font-extrabold text-center mb-16 text-slate-900 tracking-tight">Common Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-800 list-none">
                Do you provide free roofing quotes?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, Chad provides thorough inspections and fair, transparent quotes for all roofing needs. We take the time to explain exactly what your roof needs and why.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-800 list-none">
                How do I know what's happening on my roof during repairs?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                We believe in total transparency. Our crew texts photos to you throughout the repair process, providing real-time updates and explanations of the work being performed.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer font-bold text-slate-800 list-none">
                Do you handle emergency leak repairs?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Absolutely. We specialize in rapid response for storm damage and significant leaks, often completing repairs within 24 hours of the initial call to prevent further interior damage.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Location Map -->
      <section v-if="b.address" class="h-[450px] relative w-full overflow-hidden grayscale contrast-125">
        <iframe 
          :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b.address)}&center=${b.coords.lat},${b.coords.lng}&zoom=14`"
          class="absolute inset-0 w-full h-full border-0"
          allowfullscreen 
          loading="lazy" 
          referrerpolicy="no-referrer-when-downgrade"
        ></iframe>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-32 md:pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
        <div class="col-span-1 lg:col-span-1">
          <div class="flex items-center gap-2 mb-6">
            <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
              <UIcon name="i-lucide-shield-check" class="size-5" />
            </div>
            <span class="text-xl font-extrabold tracking-tight">{{ b.title }}</span>
          </div>
          <p class="text-slate-400 leading-relaxed text-sm">
            Fresno's premier roofing contractor dedicated to quality work and honest service. Chad and the crew deliver excellence in every project.
          </p>
        </div>

        <div>
          <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Navigation</h4>
          <ul class="space-y-4 text-slate-400 text-sm">
            <li><a href="#about" class="hover:text-white transition-colors">About Our Crew</a></li>
            <li><a href="#services" class="hover:text-white transition-colors">Roofing Services</a></li>
            <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
            <li><a href="#contact" class="hover:text-white transition-colors">Get a Quote</a></li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Service Area</h4>
          <ul class="space-y-4 text-slate-400 text-sm">
            <li>{{ city }}, CA</li>
            <li>North Fresno</li>
            <li>Clovis & Surrounding Areas</li>
            <li>Emergency Dispatch Available</li>
          </ul>
        </div>

        <div>
          <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Direct Contact</h4>
          <p class="text-slate-400 text-sm mb-4">{{ b.address }}</p>
          <a :href="`tel:${b.phone}`" class="text-lg font-bold text-white block mb-2">{{ b.phone }}</a>
          <UButton :to="getDirectionsUrl()" target="_blank" variant="solid" color="white" size="xs" class="mt-4 rounded-lg">
            Google Maps <UIcon name="i-lucide-external-link" class="size-3" />
          </UButton>
        </div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500">
        <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
        <p>Expertly serving Fresno, California with honesty and professional integrity.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <div class="flex gap-4">
        <UButton 
          block 
          :to="`tel:${b.phone}`" 
          size="xl" 
          class="bg-(--brand) flex-1 font-bold rounded-xl py-4"
        >
          <UIcon name="i-lucide-phone-call" class="mr-2" /> Call Now
        </UButton>
        <UButton 
          block 
          :to="getDirectionsUrl()" 
          target="_blank"
          size="xl" 
          variant="outline"
          class="border-slate-200 text-slate-700 flex-1 font-bold rounded-xl py-4"
        >
          <UIcon name="i-lucide-map" class="mr-2" /> Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@keyframes slow-zoom {
  from { transform: scale(1); }
  to { transform: scale(1.15); }
}

.animate-slow-zoom {
  animation: slow-zoom 20s ease-in-out infinite alternate;
}

/* Custom scrollbar for better design feel */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Standard HTML resetting */
html {
  -webkit-tap-highlight-color: transparent;
}
</style>
</template>
