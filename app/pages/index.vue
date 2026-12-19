<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source
const b = computed(() => live.value)

// Helper: Clean strings and handle N/A cases
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

// Helper: Safe array processing
function safeArr<T>(arr: unknown): T[] {
  return Array.isArray(arr) ? arr as T[] : []
}

// Helper: Number validation
function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Derived Coordinates
const coords = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lng = safeNum(b.value?.longitude ?? b.value?.longtitude)
  return (lat !== null && lng !== null) ? { lat, lng } : null
})

// Reviews Processing
const allReviews = computed(() => {
  const basic = safeArr<{ review_id: string; Name?: string; Rating?: number; Description?: string; ProfilePicture?: string; published_at?: string; text_original?: string; Images?: string[] }>(b.value?.user_reviews)
  const extended = safeArr<any>(b.value?.user_reviews_extended)
  
  const merged = [...basic, ...extended]
  const seen = new Set()
  return merged.filter(r => {
    if (!r?.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return !!(r.Description || r.text_original)
  }).slice(0, 6)
})

// Gallery Processing (Max 9)
const galleryImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  safeArr<string>(b.value?.images).forEach(i => imgs.add(i))
  
  // Add customer photos if identified
  allReviews.value.forEach(r => {
    safeArr<string>(r.Images).forEach(img => imgs.add(img))
  })
  
  return Array.from(imgs).slice(0, 9)
})

/**
 * STATE & NAVIGATION
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

function toggleMenu() { isMenuOpen.value = !isMenuOpen.value }
function closeMenu() { isMenuOpen.value = false }

/**
 * SEO & SCHEMA
 */
const bizName = computed(() => clean(b.value?.title) || 'Integrity Roofing')
const bizCategory = computed(() => clean(b.value?.category) || 'Roofing Contractor')
const bizCity = computed(() => clean(b.value?.complete_address?.city) || 'Fresno')

useSeoMeta({
  title: `${bizName.value} | Expert ${bizCategory.value} in ${bizCity.value}, CA`,
  description: `Integrity Roofing provides professional roof repairs and installation in Fresno. Highly rated with ${b.value?.review_rating} stars based on ${b.value?.review_count} reviews.`,
  ogTitle: `${bizName.value} - Professional Roofing Services`,
  ogDescription: `Trusted roofing solutions in ${bizCity.value}. "Integrity" isn't just our name—it's how we work.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: bizName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: coords.value ? {
      latitude: coords.value.lat,
      longitude: coords.value.lng
    } : undefined,
    telephone: b.value?.phone,
    rating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: safeArr<string>(times)[0]?.split('–')[0] || '08:00',
      closes: safeArr<string>(times)[0]?.split('–')[1] || '17:00'
    }))
  })
])

/**
 * OG IMAGES (Mandatory)
 */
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

/**
 * FORM HANDLING
 */
const emailRecipient = computed(() => b.value?.emails?.[0] || '')

async function handleContact() {
  if (form.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Integrity Roofing Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  // mailto fallback as no direct server API is provided
  window.location.href = `mailto:${emailRecipient.value}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Gallery', to: '#gallery' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 [--brand:#1e3a8a] [--brand-dark:#172554] [--brand-soft:#eff6ff] [--brand-ink:#1e3a8a]">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-lg rounded-md outline-hidden border-2 border-(--brand)">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand)" />
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ bizName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm hover:shadow-md active:scale-95">
            <UIcon name="i-lucide-phone" class="mr-2 size-4" />
            Call Now
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 outline-hidden" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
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
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 space-y-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMenu" class="block text-lg font-medium text-slate-700 py-2">
            {{ link.label }}
          </a>
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center w-full py-4 rounded-xl bg-(--brand) text-white font-bold shadow-sm">
            <UIcon name="i-lucide-phone" class="mr-2 size-5" />
            Call {{ b.phone }}
          </a>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO -->
      <section class="relative min-h-[85vh] flex items-center pt-10 pb-20 overflow-hidden">
        <div class="absolute inset-0 z-0">
          <div class="absolute inset-0 bg-linear-to-r from-white via-white/90 to-transparent z-10"></div>
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            :alt="bizName"
            class="w-full h-full object-cover object-center opacity-40"
            referrerpolicy="no-referrer"
            fetchpriority="high"
            loading="eager"
            decoding="async"
          />
          <div v-else class="w-full h-full bg-slate-50 flex items-center justify-center">
            <UIcon name="i-lucide-construction" class="size-64 text-slate-200" />
          </div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-20">
          <div class="max-w-2xl space-y-8">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-3 fill-current" />
              Trusted in {{ bizCity }}
            </div>
            <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 tracking-tight leading-[1.1] text-balance">
              {{ bizName }} <span class="text-(--brand)">Roofing</span> Solutions
            </h1>
            <p class="text-lg md:text-xl text-slate-600 leading-relaxed text-pretty">
              Quality roof repairs, inspections, and installations with a focus on honesty and transparency. Serving <strong>{{ bizCity }}</strong> and surrounding areas with professional roofing expertise.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-(--brand) text-white font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl active:scale-95">
                Request a Free Quote
              </a>
              <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-white text-slate-900 border-2 border-slate-200 font-bold text-lg hover:bg-slate-50 transition-all active:scale-95">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                Call {{ b.phone }}
              </a>
            </div>

            <div v-if="b?.review_count" class="flex items-center gap-4 pt-4 border-t border-slate-100">
              <div class="flex text-yellow-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5 fill-current', i > Math.round(b.review_rating || 0) ? 'text-slate-200' : '']" />
              </div>
              <span class="text-sm font-medium text-slate-600">
                <strong>{{ b.review_rating }}/5</strong> based on {{ b.review_count }} verified reviews
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 md:gap-12">
            <div class="space-y-2">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Category</p>
              <p class="text-lg font-bold text-slate-900">{{ bizCategory }}</p>
            </div>
            <div class="space-y-2">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Location</p>
              <p class="text-lg font-bold text-slate-900">{{ bizCity }}, CA</p>
            </div>
            <div class="space-y-2" v-if="b?.open_hours">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Today's Hours</p>
              <p class="text-lg font-bold text-slate-900">
                <template v-if="todayDay && b.open_hours[todayDay]">
                  {{ b.open_hours[todayDay][0] }}
                </template>
                <template v-else>Open Mon-Fri</template>
              </p>
            </div>
            <div class="space-y-2">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Experience</p>
              <p class="text-lg font-bold text-slate-900 italic">Highly Recommended</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative rounded-3xl overflow-hidden aspect-square shadow-2xl">
              <img 
                v-if="galleryImages[1]" 
                :src="galleryImages[1]" 
                class="absolute inset-0 w-full h-full object-cover" 
                alt="Our roofing work"
                loading="lazy"
                decoding="async"
              />
              <div v-else class="absolute inset-0 bg-(--brand-soft) flex items-center justify-center">
                <UIcon name="i-lucide-home" class="size-32 text-(--brand)" />
              </div>
            </div>
            <div class="space-y-8">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 leading-tight">
                Quality You Can Trust, <br /><span class="text-(--brand)">Integrity</span> You Can See.
              </h2>
              <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
                <p v-if="b?.description">{{ b.description }}</p>
                <p v-else>
                  At <strong>{{ bizName }}</strong>, we understand that your roof is your home's first line of defense. Our hands-on approach, led by our owner Chad, ensures that every project—from small repairs to full replacements—is handled with the utmost professional care and top-tier materials.
                </p>
                <p>
                  Customers value our commitment to transparency. We provide photo updates throughout the repair process, ensuring you know exactly what is being done to protect your investment.
                </p>
              </div>
              <ul class="space-y-3">
                <li v-for="opt in safeArr<any>(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-500 shrink-0" />
                  {{ opt.name }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Professional Roofing Services</h2>
            <p class="text-lg text-slate-600 leading-relaxed">
              From emergency leak repairs to detailed inspections, our crew provides reliable solutions for residential roofing needs in {{ bizCity }}.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-hammer" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-4">Roof Repairs</h3>
              <p class="text-slate-600 leading-relaxed">Expert fixes for tile, shingle, and composite roofs. We address leaks, broken tiles, and storm damage quickly to prevent ceiling damage.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-orange-50 text-orange-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-search" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-4">Roof Inspections</h3>
              <p class="text-slate-600 leading-relaxed">Thorough assessments for homebuyers and homeowners. Our inspections identify potential issues before they become costly emergencies.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-xl bg-red-50 text-red-600 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-zap" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-4">Emergency Support</h3>
              <p class="text-slate-600 leading-relaxed">Quick response to active leaks during storms. We prioritize emergency repairs to secure your home and minimize water damage.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY -->
      <section id="gallery" v-if="galleryImages.length >= 3" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div class="space-y-4">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Project Gallery</h2>
              <p class="text-lg text-slate-600">A visual look at our recent work and the repair process we document for our clients.</p>
            </div>
          </div>

          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="img" :class="['relative overflow-hidden rounded-2xl bg-slate-100', idx === 0 ? 'col-span-2 row-span-2' : 'aspect-square']">
              <img 
                :src="img" 
                class="w-full h-full object-cover transition-transform duration-500 hover:scale-105" 
                :alt="`Roofing project ${idx + 1}`"
                loading="lazy"
                decoding="async"
              />
              <div v-if="idx > 0 && idx < 5" class="absolute bottom-4 left-4 inline-flex items-center px-2 py-1 rounded bg-black/50 text-white text-[10px] font-bold uppercase backdrop-blur-xs">
                Verified Work
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-16 items-start">
            <div class="space-y-8 sticky top-32">
              <h2 class="text-4xl font-bold tracking-tight">What Our Clients Are Saying</h2>
              <div class="p-8 rounded-3xl bg-white/5 border border-white/10 space-y-6">
                <div class="flex items-center gap-4">
                  <span class="text-6xl font-black text-(--brand-soft)">{{ b.review_rating || '4.5' }}</span>
                  <div>
                    <div class="flex text-yellow-400 mb-1">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5 fill-current', i > Math.round(b.review_rating || 0) ? 'text-white/20' : '']" />
                    </div>
                    <p class="text-white/60 text-sm font-medium">Average across {{ b.review_count }} reviews</p>
                  </div>
                </div>
                <div class="space-y-3">
                  <div v-for="(count, stars) in b.reviews_per_rating" :key="stars" class="flex items-center gap-3">
                    <span class="text-xs font-bold text-white/40 w-2">{{ stars }}</span>
                    <div class="h-1.5 grow bg-white/10 rounded-full overflow-hidden">
                      <div class="h-full bg-yellow-400 rounded-full" :style="{ width: `${(count / b.review_count) * 100}%` }"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-2 grid sm:grid-cols-2 gap-8">
              <div v-for="review in allReviews" :key="review.review_id" class="p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/[0.08] transition-colors flex flex-col gap-6">
                <div class="flex items-center gap-4">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" class="size-12 rounded-full object-cover" referrerpolicy="no-referrer" />
                  <div v-else class="size-12 rounded-full bg-white/10 flex items-center justify-center font-bold text-(--brand-soft)">
                    {{ review.Name?.[0] || 'U' }}
                  </div>
                  <div>
                    <h4 class="font-bold text-white">{{ review.Name }}</h4>
                    <div class="flex text-yellow-400/80 scale-75 origin-left">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4 fill-current', i > (review.Rating || 5) ? 'text-white/10' : '']" />
                    </div>
                  </div>
                </div>
                <p class="text-white/70 leading-relaxed line-clamp-6 text-sm italic">
                  "{{ review.text_original || review.Description }}"
                </p>
                <div v-if="review.published_at" class="mt-auto text-[10px] uppercase font-bold tracking-widest text-white/30 pt-4 border-t border-white/5">
                  Published {{ new Date(review.published_at).toLocaleDateString() }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS -->
      <section class="py-24 bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-xl mx-auto bg-slate-50 p-8 md:p-12 rounded-3xl border border-slate-200">
            <h2 class="text-2xl font-bold text-center mb-8 flex items-center justify-center gap-3">
              <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
              Business Hours
            </h2>
            <div class="space-y-4">
              <div v-for="(hours, day) in b.open_hours" :key="day" :class="['flex justify-between items-center py-3 border-b border-slate-200 last:border-0', todayDay === day ? 'text-(--brand) font-bold' : 'text-slate-600']">
                <span class="flex items-center gap-2">
                  {{ day }}
                  <span v-if="todayDay === day" class="size-1.5 rounded-full bg-(--brand) animate-pulse"></span>
                </span>
                <span>{{ hours[0] }}</span>
              </div>
            </div>
            <p class="mt-8 text-center text-xs text-slate-400 font-medium uppercase tracking-wider">Timezone: {{ b.timezone }}</p>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-4xl font-extrabold text-slate-900 tracking-tight">Let's Protect Your Home</h2>
                <p class="text-lg text-slate-600 leading-relaxed max-w-md">
                  Reach out for a reliable quote or to schedule a roof inspection. Our crew is ready to help you with honest, high-quality roofing.
                </p>
              </div>

              <div class="grid gap-8">
                <div v-if="b?.phone" class="flex items-center gap-6 group">
                  <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center transition-colors group-hover:bg-(--brand) group-hover:text-white">
                    <UIcon name="i-lucide-phone" class="size-7" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Call Us Directly</p>
                    <a :href="`tel:${b.phone}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b?.address" class="flex items-center gap-6 group">
                  <div class="size-14 rounded-2xl bg-slate-100 text-slate-600 flex items-center justify-center transition-colors group-hover:bg-slate-200">
                    <UIcon name="i-lucide-map-pin" class="size-7" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Our Location</p>
                    <p class="text-lg font-bold text-slate-900 leading-snug">{{ b.address }}</p>
                  </div>
                </div>

                <div class="flex items-center gap-6 group">
                  <div class="size-14 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-7" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-1">Guaranteed Service</p>
                    <p class="text-lg font-bold text-slate-900">Professional Workmanship</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-slate-50 p-8 md:p-12 rounded-[2.5rem] border border-slate-200 shadow-sm">
              <div v-if="formStatus === 'success'" class="text-center py-12 space-y-4 animate-in fade-in slide-in-from-bottom-4">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-mail-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Draft Prepared!</h3>
                <p class="text-slate-600 max-w-sm mx-auto">Your email app should have opened with your enquiry. Please review and hit send!</p>
                <button @click="formStatus = 'idle'" class="mt-6 text-(--brand) font-bold hover:underline">Send another enquiry</button>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-bold text-slate-700 ml-1">Your Name *</label>
                    <input id="name" v-model="form.name" required type="text" placeholder="John Doe" class="w-full px-5 py-4 bg-white border border-slate-300 rounded-xl outline-hidden focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" placeholder="john@example.com" class="w-full px-5 py-4 bg-white border border-slate-300 rounded-xl outline-hidden focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-bold text-slate-700 ml-1">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="(555) 000-0000" class="w-full px-5 py-4 bg-white border border-slate-300 rounded-xl outline-hidden focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-700 ml-1">Project Details *</label>
                  <textarea id="message" v-model="form.message" required rows="5" placeholder="Tell us about your roofing needs..." class="w-full px-5 py-4 bg-white border border-slate-300 rounded-xl outline-hidden focus:border-(--brand) focus:ring-4 focus:ring-(--brand-soft) transition-all resize-none"></textarea>
                </div>

                <div class="pt-2">
                  <button type="submit" :disabled="formStatus === 'sending'" class="w-full py-5 px-8 rounded-2xl bg-(--brand) text-white font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl active:scale-[0.98] disabled:opacity-50 flex items-center justify-center gap-2">
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                    <span>{{ formStatus === 'sending' ? 'Preparing...' : 'Request Quote' }}</span>
                  </button>
                  <p class="text-center text-[10px] text-slate-400 mt-4 font-bold uppercase tracking-widest leading-relaxed">
                    This form will open your default email application to send the message.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- MAP SECTION -->
      <section v-if="coords || b?.address" class="py-12 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="rounded-3xl overflow-hidden shadow-sm border border-slate-200 aspect-video md:aspect-[21/9]">
            <iframe
              v-if="coords"
              width="100%"
              height="100%"
              style="border:0;"
              loading="lazy"
              allowfullscreen
              referrerpolicy="no-referrer-when-downgrade"
              :src="`https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${coords.lat},${coords.lng}`"
              class="grayscale brightness-90 contrast-75"
            ></iframe>
            <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-8 text-center">
              <div>
                <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4 mx-auto" />
                <p class="text-slate-500 font-bold">{{ b?.address }}</p>
                <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" target="_blank" class="text-(--brand) font-bold mt-2 inline-block">Get Directions</a>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-white pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-12 lg:gap-8 pb-16 border-b border-white/5">
          <div class="col-span-2 lg:col-span-1 space-y-6">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand-soft)" />
              <span class="text-2xl font-bold tracking-tight">{{ bizName }}</span>
            </div>
            <p class="text-white/50 text-sm leading-relaxed max-w-xs">
              Professional roofing contractor in Fresno, CA. "Integrity" isn't just our name—it's the core of how we serve our community.
            </p>
          </div>
          
          <div class="space-y-6">
            <h4 class="text-sm font-bold uppercase tracking-widest text-white/30">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-white/60 hover:text-white transition-colors text-sm font-medium">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div class="space-y-6">
            <h4 class="text-sm font-bold uppercase tracking-widest text-white/30">Contact</h4>
            <ul class="space-y-4 text-sm text-white/60 font-medium">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b.phone }}
              </li>
              <li v-if="b?.address" class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 mt-0.5 shrink-0" />
                {{ b.address }}
              </li>
            </ul>
          </div>

          <div class="space-y-6 text-right lg:text-left">
            <h4 class="text-sm font-bold uppercase tracking-widest text-white/30">Quick Actions</h4>
            <a href="#contact" class="inline-block px-6 py-3 rounded-xl bg-white text-slate-900 font-bold text-sm hover:bg-slate-100 transition-colors">Request Quote</a>
          </div>
        </div>

        <div class="pt-12 flex flex-col md:flex-row justify-between items-center gap-8">
          <p class="text-white/30 text-xs font-bold tracking-widest uppercase">
            &copy; {{ new Date().getFullYear() }} {{ bizName }}. All rights reserved.
          </p>
          <div class="flex items-center gap-8">
             <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-white/30 hover:text-white transition-colors">
               <UIcon name="i-lucide-external-link" class="size-5" />
             </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-6 left-4 right-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-2 p-2 bg-slate-900/95 backdrop-blur-md rounded-2xl shadow-2xl border border-white/10">
        <a :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-4 bg-(--brand) text-white font-bold rounded-xl active:scale-[0.98] transition-transform">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </a>
        <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" target="_blank" class="flex-1 flex items-center justify-center gap-2 py-4 bg-white/10 text-white font-bold rounded-xl active:scale-[0.98] transition-transform">
          <UIcon name="i-lucide-navigation" class="size-5" />
          Directions
        </a>
      </div>
    </div>

  </div>
</template>

<style>
/* Nuxt UI Overrides & Custom Polish */
:root {
  --brand-color: #1e3a8a;
}

::selection {
  background-color: #dbeafe;
  color: #1e3a8a;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

@keyframes fade-in { from { opacity: 0; } to { opacity: 1; } }
@keyframes slide-up { from { transform: translateY(1rem); opacity: 0; } to { transform: translateY(0); opacity: 1; } }

.animate-in {
  animation-duration: 600ms;
  animation-fill-mode: both;
  animation-timing-function: cubic-bezier(0.16, 1, 0.3, 1);
}

.fade-in { animation-name: fade-in; }
.slide-in-from-bottom-4 { animation-name: slide-up; }

/* Hide broken images gracefully */
img {
  content-visibility: auto;
}

img:not([src]), img[src=""] {
  display: none !important;
}
</style>
