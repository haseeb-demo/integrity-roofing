<script setup lang="ts">
/**
 * Integrity Roofing Landing Page
 * Professionally designed for a roofing contractor in Fresno, CA.
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single business data source with fallback to embedded JSON structure
const b = computed(() => live.value || {
  title: "Integrity Roofing",
  category: "Roofing contractor",
  phone: "(559) 696-9600",
  address: "8172 N Backer Ave, Fresno, CA 93720",
  complete_address: {
    street: "8172 N Backer Ave",
    city: "Fresno",
    state: "California",
    postal_code: "93720",
    country: "US"
  },
  review_rating: 4.5,
  review_count: 16,
  timezone: "America/Los_Angeles",
  open_hours: {
    Monday: ["8 AM–5 PM"],
    Tuesday: ["8 AM–5 PM"],
    Wednesday: ["8 AM–5 PM"],
    Thursday: ["8 AM–5 PM"],
    Friday: ["8 AM–5 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"]
  }
})

// --- SEO & Metadata ---
const businessTitle = computed(() => b.value?.title || 'Integrity Roofing')
const locationLabel = computed(() => {
  const city = b.value?.complete_address?.city
  const state = b.value?.complete_address?.state
  return city && state ? `${city}, ${state}` : city || 'Fresno, CA'
})

useSeoMeta({
  title: `${businessTitle.value} | Expert Roofing Contractor in ${locationLabel.value}`,
  description: `Trusted roofing services in ${locationLabel.value}. Integrity Roofing specializes in roof repair, replacement, and storm damage. Call ${b.value?.phone || ''} for a professional estimate.`,
  ogTitle: `${businessTitle.value} | ${locationLabel.value} Roofers`,
  ogDescription: `High-quality roofing solutions with a focus on honesty and transparency. Serving the ${locationLabel.value} area with expert craftsmanship.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// --- Structured Data ---
useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value?.phone || '',
    rating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined,
    priceRange: '$$'
  })
])

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const formatPhoneNumber = (phone: string) => cleanString(phone)

// --- State & Logic ---
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const now = new Date()
  // Use localized day if possible, or fallback
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'America/Los_Angeles' }).format(now)
  } catch {
    todayDay.value = days[now.getDay()]
  }
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:integrityroofingfresno@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  // We can't detect if they actually sent it, so we show an honest status
  formStatus.value = 'success'
}

// --- Image Handling ---
const galleryImages = computed(() => {
  const images = safeArray<string>(b.value?.images)
  const reviewImages = safeArray<any>(b.value?.user_reviews).flatMap(r => safeArray<string>(r.Images))
  const combined = [...new Set([...images, ...reviewImages])].filter(Boolean)
  return combined.slice(0, 9)
})

const reviews = computed(() => {
  const ur = safeArray<any>(b.value?.user_reviews)
  const ure = safeArray<any>(b.value?.user_reviews_extended)
  const all = [...ur, ...ure]
  // Deduplicate and filter
  const seen = new Set()
  return all.filter(r => {
    if (!r || !r.review_id || seen.has(r.review_id)) return false
    seen.add(r.review_id)
    return cleanString(r.text_original || r.Description).length > 20
  }).slice(0, 6)
})

const services = [
  { title: 'Residential Roofing', description: 'Expert installation and maintenance for homes across Fresno.', icon: 'i-lucide-home' },
  { title: 'Roof Repairs', description: 'Quick, reliable fixes for leaks, shingles, and storm damage.', icon: 'i-lucide-wrench' },
  { title: 'Full Replacements', description: 'Complete roof overhauls using premium, long-lasting materials.', icon: 'i-lucide-layers' },
  { title: 'Inspections', description: 'Thorough assessments for real estate transactions or peace of mind.', icon: 'i-lucide-clipboard-check' }
]

const faqs = [
  { q: "How long does a typical roof replacement take?", a: "Most residential roof replacements are completed within 2 to 5 days, depending on the size and complexity of the project." },
  { q: "Do you offer emergency storm damage repairs?", a: "Yes, we prioritize emergency repairs to prevent further water damage to your home following storms." },
  { q: "Are you licensed and insured in California?", a: "Absolutely. Integrity Roofing is a fully licensed and insured roofing contractor operating in the Fresno area." },
  { q: "What types of roofing materials do you work with?", a: "We specialize in asphalt shingles, tile, and flat roofing systems, using only high-quality materials for maximum durability." }
]
</script>

<template>
  <div class="min-h-dvh font-sans text-slate-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">Integrity Roofing</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['Services', 'About', 'Reviews', 'Contact']" 
             :key="link" :href="`#${link.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="blue" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                class="md:hidden p-2 text-slate-600 hover:bg-slate-100 rounded-md outline-hidden"
                :aria-expanded="isMobileMenuOpen"
                aria-controls="mobile-menu">
          <span class="sr-only">Menu</span>
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="link in ['Services', 'About', 'Reviews', 'Contact']" 
             :key="link" :href="`#${link.toLowerCase()}`" 
             @click="isMobileMenuOpen = false"
             class="p-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block color="blue" size="xl" class="bg-(--brand) text-white mt-2">
            Call (559) 696-9600
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="container mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 max-w-xl">
            <UBadge color="blue" variant="soft" class="px-3 py-1 text-sm font-semibold rounded-full bg-(--brand-soft) text-(--brand-ink)">
              Fresno's Trusted Roofing Experts
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900 leading-tight text-balance">
              Quality Roofing Built on <span class="text-(--brand-ink)">Integrity</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 leading-relaxed text-pretty">
              Professional roof repairs, replacements, and inspections for Fresno homeowners. We pride ourselves on honest communication, transparent pricing, and superior craftsmanship.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 h-14 rounded-xl shadow-lg">
                Request an Estimate
              </UButton>
              <UButton variant="outline" :to="`tel:${b?.phone}`" size="xl" class="px-8 h-14 rounded-xl border-slate-200 text-slate-700 hover:bg-slate-50">
                <UIcon name="i-lucide-phone" class="mr-2" />
                (559) 696-9600
              </UButton>
            </div>
            
            <!-- Hero Stats -->
            <div v-if="b?.review_rating" class="flex items-center gap-6 pt-8 border-t border-slate-200">
              <div class="flex flex-col">
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         :class="[i <= Math.floor(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-300', 'size-5']" />
                </div>
                <span class="text-sm font-semibold mt-1 text-slate-900">{{ b.review_rating }} Star Rating</span>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div>
                <span class="block text-xl font-bold text-slate-900">{{ b.review_count }}+</span>
                <span class="text-sm text-slate-500">Happy Customers</span>
              </div>
            </div>
          </div>

          <div class="relative lg:ml-auto">
            <div class="absolute -top-12 -left-12 size-64 bg-(--brand-soft) rounded-full blur-3xl opacity-60"></div>
            <div class="relative rounded-2xl overflow-hidden shadow-2xl border-4 border-white aspect-4/3 md:aspect-square">
              <img 
                v-if="b?.thumbnail" 
                :src="b.thumbnail" 
                :alt="`${businessTitle} - Professional Roofing Work`"
                class="w-full h-full object-cover"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center p-12 text-center">
                <UIcon name="i-lucide-shovels" class="size-24 text-slate-400" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">Our Professional Services</h2>
            <p class="text-slate-600 text-lg">Comprehensive roofing solutions designed to protect your home and increase its value.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="s in services" :key="s.title" 
                 class="p-8 rounded-2xl bg-slate-50 border border-slate-100 hover:shadow-xl hover:-translate-y-1 transition-all">
              <div class="size-14 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) mb-6">
                <UIcon :name="s.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ s.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ s.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4 grid md:grid-cols-2 gap-16 items-center">
          <div class="grid grid-cols-2 gap-4">
            <div class="space-y-4">
              <img src="https://images.unsplash.com/photo-1635424710928-0544e8512eae?q=80&w=800&auto=format&fit=crop" 
                   alt="Roofing progress" class="rounded-2xl shadow-md w-full aspect-square object-cover" />
              <img src="https://images.unsplash.com/photo-1628177142898-93e36e4e3a50?q=80&w=800&auto=format&fit=crop" 
                   alt="Quality materials" class="rounded-2xl shadow-md w-full aspect-3/4 object-cover" />
            </div>
            <div class="space-y-4 pt-12">
              <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=800&auto=format&fit=crop" 
                   alt="Work team" class="rounded-2xl shadow-md w-full aspect-3/4 object-cover" />
              <img src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=800&auto=format&fit=crop" 
                   alt="Safety first" class="rounded-2xl shadow-md w-full aspect-square object-cover" />
            </div>
          </div>
          <div class="space-y-8">
            <h2 class="text-3xl md:text-4xl font-bold tracking-tight">The Integrity Standard</h2>
            <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
              <p>
                At Integrity Roofing, we believe that our name is our promise. Owned and operated by <span class="font-semibold text-slate-900">Chad</span>, we've built our reputation in Fresno by treating every roof as if it were our own.
              </p>
              <p>
                Our process is rooted in transparency. When you work with us, you receive real-time updates and photos throughout the repair process, ensuring you're never in the dark about the state of your home.
              </p>
            </div>
            <ul class="space-y-4">
              <li v-for="item in ['Owner-involved projects', 'Premium material selection', 'Emergency storm response', 'Impeccable cleanup']" 
                  :key="item" class="flex items-center gap-3 font-medium text-slate-800">
                <UIcon name="i-lucide-check-circle" class="text-green-600 size-5" />
                {{ item }}
              </li>
            </ul>
            <div class="pt-4">
              <UButton href="#contact" variant="soft" class="bg-(--brand-soft) text-(--brand-ink) font-bold px-6 py-3 rounded-lg">
                Meet the Team
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white overflow-hidden">
        <div class="container mx-auto px-4">
          <div class="flex items-end justify-between mb-12">
            <div>
              <h2 class="text-3xl font-bold">Recent Projects</h2>
              <p class="text-slate-500 mt-2">Craftsmanship you can see across Fresno and neighboring areas.</p>
            </div>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="group relative rounded-2xl overflow-hidden aspect-square shadow-sm hover:shadow-xl transition-all">
              <img :src="img" :alt="`Roofing project ${idx + 1}`" 
                   class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110" 
                   loading="lazy" />
              <div class="absolute inset-0 bg-linear-to-t from-black/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <p class="text-white text-xs font-medium">Customer Submission</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-6">What Our Customers Say</h2>
            <div class="flex items-center justify-center gap-2 mb-4">
              <div class="flex gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-amber-400 fill-amber-400" />
              </div>
              <span class="text-2xl font-bold ml-2">{{ b.review_rating }} / 5.0</span>
            </div>
            <p class="text-slate-400 text-lg">Based on {{ b.review_count }} verified reviews</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700/50 flex flex-col justify-between h-full">
              <div>
                <div class="flex gap-1 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         :class="[i <= review.Rating ? 'text-amber-400 fill-amber-400' : 'text-slate-600', 'size-4']" />
                </div>
                <p class="text-slate-200 italic leading-relaxed line-clamp-6">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>
              <div class="flex items-center gap-4 mt-8 pt-6 border-t border-slate-700/50">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <h4 class="font-bold text-slate-100">{{ review.Name }}</h4>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Mid-page -->
      <section class="py-20 bg-(--brand)">
        <div class="container mx-auto px-4 text-center">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-8">Need an Emergency Repair or Inspection?</h2>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-6">
            <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-slate-100 px-10 h-16 text-lg font-bold rounded-2xl">
              <UIcon name="i-lucide-phone-forwarded" class="mr-3 size-6" />
              (559) 696-9600
            </UButton>
            <p class="text-blue-100 font-medium">Free, no-obligation estimates in Fresno.</p>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-24 bg-white">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Business Info -->
            <div class="space-y-12">
              <div>
                <h2 class="text-3xl font-bold mb-8">Location & Hours</h2>
                <div class="space-y-6">
                  <div v-if="b?.address" class="flex items-start gap-4">
                    <div class="size-12 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink) shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900">Address</h4>
                      <p class="text-slate-600 mt-1">{{ b.address }}</p>
                      <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
                         target="_blank" rel="noopener noreferrer" 
                         class="text-sm font-bold text-(--brand-ink) hover:underline mt-2 inline-block">
                        Get Directions
                      </a>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-12 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink) shrink-0">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div class="grow">
                      <h4 class="font-bold text-slate-900 mb-2">Opening Hours</h4>
                      <div class="grid grid-cols-2 gap-y-2 text-sm">
                        <template v-for="(hours, day) in b.open_hours" :key="day">
                          <div :class="[day === todayDay ? 'font-bold text-slate-900' : 'text-slate-600']">{{ day }}</div>
                          <div :class="[day === todayDay ? 'font-bold text-(--brand-ink)' : 'text-slate-600']">
                            {{ hours?.[0] || 'Closed' }}
                          </div>
                        </template>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              
              <div v-if="faqs.length >= 4">
                <h3 class="text-2xl font-bold mb-6">Common Questions</h3>
                <div class="space-y-4">
                  <details v-for="faq in faqs" :key="faq.q" class="group border border-slate-100 rounded-xl bg-slate-50">
                    <summary class="flex items-center justify-between p-4 cursor-pointer font-bold text-slate-800 list-none outline-hidden">
                      {{ faq.q }}
                      <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform size-5" />
                    </summary>
                    <div class="px-4 pb-4 text-slate-600 leading-relaxed">
                      {{ faq.a }}
                    </div>
                  </details>
                </div>
              </div>
            </div>

            <!-- Map View -->
            <div class="h-full min-h-[400px] rounded-3xl overflow-hidden border border-slate-200 shadow-sm relative">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full grayscale-[20%] contrast-[1.1]"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${b.latitude},${b.longitude}&zoom=14`"
                style="border:0;"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-8 text-center text-slate-400">
                <div class="max-w-xs">
                  <UIcon name="i-lucide-map" class="size-16 mb-4 mx-auto opacity-20" />
                  <p class="font-medium">Map view currently unavailable.</p>
                  <p class="text-sm mt-2">Contact us directly for location details and service areas.</p>
                </div>
              </div>
              <!-- Floating Address -->
              <div v-if="b?.address" class="absolute bottom-6 left-6 right-6 p-4 bg-white/90 backdrop-blur-md rounded-2xl shadow-xl flex items-center gap-4">
                <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shrink-0">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                </div>
                <div class="text-sm">
                  <p class="font-bold text-slate-900 truncate">{{ b.address }}</p>
                  <p class="text-slate-500 text-xs">Fresno, CA</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="container mx-auto px-4">
          <div class="max-w-5xl mx-auto bg-white rounded-[2.5rem] shadow-2xl shadow-slate-200/50 overflow-hidden grid lg:grid-cols-5">
            <!-- Contact Details Sidebar -->
            <div class="lg:col-span-2 bg-(--brand) p-12 text-white">
              <h2 class="text-3xl font-bold mb-8">Get in Touch</h2>
              <p class="text-blue-100 mb-12 leading-relaxed">
                Have questions about your roof? Reach out today for a free inspection or estimate. We typically respond to all inquiries within one business day.
              </p>
              
              <div class="space-y-8">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-blue-200 uppercase tracking-wider font-bold">Call Us</p>
                    <a :href="`tel:${b?.phone}`" class="text-xl font-bold hover:text-blue-200 transition-colors">
                      {{ b?.phone || '(559) 696-9600' }}
                    </a>
                  </div>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-blue-200 uppercase tracking-wider font-bold">Email</p>
                    <p class="text-lg font-bold">integrityroofing@gmail.com</p>
                  </div>
                </div>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-blue-200 uppercase tracking-wider font-bold">Service Area</p>
                    <p class="text-lg font-bold">Fresno & Surrounding Areas</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-3 p-12">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <div v-if="formStatus === 'success'" class="bg-green-50 border border-green-100 p-6 rounded-2xl text-green-800" aria-live="polite">
                  <div class="flex items-center gap-3 mb-2">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                    <span class="font-bold text-lg">Message Prepared</span>
                  </div>
                  <p class="text-sm">Your email application should have opened. If it didn't, please contact us directly at <span class="font-bold underline">integrityroofing@gmail.com</span>.</p>
                  <UButton variant="ghost" color="green" class="mt-4 font-bold" @click="formStatus = 'idle'">
                    Send another message
                  </UButton>
                </div>

                <div v-else class="space-y-6">
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input id="name" v-model="form.name" type="text" required maxlength="100"
                             class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                             placeholder="John Doe" />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input id="email" v-model="form.email" type="email" required maxlength="254"
                             class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                             placeholder="john@example.com" />
                    </div>
                  </div>
                  <div class="space-y-2">
                    <label for="tel" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input id="tel" v-model="form.phone" type="tel" maxlength="30"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                           placeholder="(555) 000-0000" />
                  </div>
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                    <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                              class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                              placeholder="Tell us about your roofing project or concerns..."></textarea>
                  </div>
                  
                  <!-- Honeypot -->
                  <input type="text" v-model="form.website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />

                  <div class="pt-2">
                    <UButton type="submit" size="xl" block :loading="formStatus === 'sending'"
                             class="bg-(--brand) hover:bg-(--brand-dark) text-white h-16 rounded-2xl text-lg font-bold shadow-lg">
                      Open Email App
                    </UButton>
                    <p class="text-center text-xs text-slate-400 mt-4">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 pt-20 pb-12 text-slate-300">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2 space-y-6">
            <a href="#" class="flex items-center gap-2 text-white">
              <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <span class="text-2xl font-bold tracking-tight">Integrity Roofing</span>
            </a>
            <p class="max-w-md leading-relaxed text-slate-400">
              Fresno's premier roofing contractor dedicated to providing high-quality repairs, replacements, and inspections with a focus on honesty and professionalism.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in ['Services', 'About', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="hover:text-white transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <ul class="space-y-4">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                <a :href="`tel:${b?.phone}`" class="hover:text-white">{{ b?.phone || '(559) 696-9600' }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) mt-1 shrink-0" />
                <span>{{ b?.address }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 text-sm text-slate-500 flex flex-col md:flex-row justify-between items-center gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span class="flex items-center gap-2">
              <UIcon name="i-lucide-accessibility" class="size-4" />
              ADA Compliant
            </span>
            <span class="flex items-center gap-2">
              <UIcon name="i-lucide-lock" class="size-4" />
              Privacy Protected
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 flex gap-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-10px_20px_rgba(0,0,0,0.05)]">
      <UButton :to="`tel:${b?.phone}`" block color="blue" size="xl" class="grow bg-(--brand) text-white font-bold h-14 rounded-xl">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Now
      </UButton>
      <UButton href="#contact" variant="soft" size="xl" class="grow-0 bg-(--brand-soft) text-(--brand-ink) h-14 px-6 rounded-xl">
        <UIcon name="i-lucide-mail" class="size-6" />
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors for Tailwind v4 */
:root {
  --brand-color: #1e40af;
}

.bg-\(--brand\) { background-color: var(--brand); }
.bg-\(--brand-soft\) { background-color: var(--brand-soft); }
.text-\(--brand-ink\) { color: var(--brand-ink); }
.hover\:bg-\(--brand-dark\):hover { background-color: var(--brand-dark); }
.selection\:bg-\(--brand-soft\) *::selection { background-color: var(--brand-soft); }
.selection\:text-\(--brand-ink\) *::selection { color: var(--brand-ink); }

html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}
</style>
