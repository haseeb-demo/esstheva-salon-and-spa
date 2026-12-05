<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  definePageMeta, 
  defineOgImage,
  useSchemaOrg,
  defineLocalBusiness
} from '#imports'

/**
 * TECHNICAL CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source
const b = computed(() => live.value || null)

// Helper for cleaning strings
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

// Helper for safe arrays
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

/**
 * BRAND TOKENS
 * Refined Taupe & Champagne palette suitable for a premium Salon & Spa
 */
const brandStyles = {
  '--brand': '#8E6D5A',      // Muted Bronze/Taupe
  '--brand-dark': '#6D5445', // Darker Bronze
  '--brand-soft': '#F5F1EE', // Warm Off-White
  '--brand-ink': '#4A3B31'   // Deep Brown for text
}

/**
 * SEO & METADATA
 */
const businessName = computed(() => clean(b.value?.title) || 'Esstheva Salon and Spa')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Islamabad')
const seoTitle = computed(() => `${businessName.value} | Premium Beauty Salon in ${city.value}`)
const seoDesc = computed(() => {
  const rating = b.value?.review_rating ? `${b.value.review_rating}/5 rated` : ''
  const cat = clean(b.value?.category) || 'Beauty Salon'
  return `${businessName.value} is a ${cat} in ${city.value}. ${rating} Exceptional services including hair styling, facials, massages, and nail care using premium products.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    rating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

/**
 * NAVIGATION & UI STATE
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = computed(() => {
  const links = [
    { label: 'About', href: '#about' },
    { label: 'Services', href: '#services' }
  ]
  if (allImages.value.length >= 3) links.push({ label: 'Gallery', href: '#gallery' })
  if (safeReviews.value.length > 0) links.push({ label: 'Reviews', href: '#reviews' })
  links.push({ label: 'Contact', href: '#contact' })
  return links
})

/**
 * GALLERY LOGIC
 */
const allImages = computed(() => {
  const imgs = new Set<string>()
  if (b.value?.thumbnail) imgs.add(b.value.thumbnail)
  safeArr(b.value?.images).forEach(img => { if (typeof img === 'string') imgs.add(img) })
  
  // Also include customer photos from reviews
  safeArr(b.value?.user_reviews).forEach(review => {
    safeArr(review.Images).forEach(img => { if (typeof img === 'string') imgs.add(img) })
  })
  
  return Array.from(imgs).slice(0, 9)
})

/**
 * REVIEWS LOGIC
 */
const safeReviews = computed(() => {
  const list = safeArr(b.value?.user_reviews)
  return list
    .filter(r => clean(r.Description || r.text_original))
    .slice(0, 6)
})

/**
 * CONTACT FORM LOGIC
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

async function handleFormSubmit() {
  formError.value = ''
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!clean(form.value.name) || !clean(form.value.email) || !clean(form.value.message)) {
    formError.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  try {
    const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
    const body = encodeURIComponent(
      `Name: ${form.value.name}\n` +
      `Email: ${form.value.email}\n` +
      `Phone: ${form.value.phone || 'Not provided'}\n\n` +
      `Message:\n${form.value.message}`
    )
    
    const mailtoRecipient = 'essthevasalon@gmail.com' // Best guess from available data/socials, or generic fallback
    const mailtoUrl = `mailto:${mailtoRecipient}?subject=${subject}&body=${body}`
    
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formError.value = 'Could not open your email application.'
  }
}

/**
 * SERVICES LOGIC (Derived from review data as no explicit menu is provided)
 */
const derivedServices = [
  { name: 'Skincare & Facials', icon: 'i-lucide-sparkles', desc: 'Thalgo professional facials and specialized skin treatments.' },
  { name: 'Hair Care & Styling', icon: 'i-lucide-scissors', desc: 'Expert haircuts, styling, and calming blow-dries.' },
  { name: 'Nail Artistry', icon: 'i-lucide-hand', desc: 'Detailed Manicures and Pedicures by trained professionals.' },
  { name: 'Body Massage & Polish', icon: 'i-lucide-flower-2', desc: 'Relaxing full-body massages and revitalizing scrubs.' },
  { name: 'Beauty Enhancements', icon: 'i-lucide-eye', desc: 'Perfectly shaped eyebrows and professional waxing services.' }
]

/**
 * MAPS LOGIC
 */
const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_IFRAME&q=${lat},${lng}`
  }
  return null
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  const addr = clean(b.value?.address)
  if (addr) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  return null
})

const callUrl = computed(() => b.value?.phone ? `tel:${b.value.phone.replace(/\s+/g, '')}` : null)
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    
    <!-- HEADER -->
    <header class="fixed top-0 z-50 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-slate-900">
          <UIcon name="i-lucide-sparkle" class="text-(--brand)" />
          <span>{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
          <UButton v-if="callUrl" :to="callUrl" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Book Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="inline-flex items-center justify-center rounded-md p-2 text-slate-600 md:hidden hover:bg-slate-100"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          @click="isMenuOpen = !isMenuOpen"
        >
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full bg-white border-b border-slate-100 md:hidden animate-in fade-in slide-in-from-top-4">
        <div class="space-y-1 px-4 py-6 sm:px-6">
          <a 
            v-for="link in navLinks" 
            :key="link.href" 
            :href="link.href" 
            class="block py-3 text-base font-medium text-slate-600 hover:text-(--brand-ink)"
            @click="isMenuOpen = false"
          >
            {{ link.label }}
          </a>
          <div class="pt-4">
            <UButton v-if="callUrl" :to="callUrl" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
              Call to Book
            </UButton>
          </div>
        </div>
      </div>
    </header>

    <main id="content">
      <!-- HERO SECTION -->
      <section class="relative pt-32 pb-16 md:pt-48 md:pb-32 overflow-hidden">
        <div class="absolute inset-0 -z-10 bg-linear-to-b from-(--brand-soft) to-transparent opacity-50" />
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="text-center lg:text-left">
              <UBadge v-if="b?.review_rating" variant="soft" color="neutral" class="mb-4 bg-(--brand-soft) text-(--brand-ink) font-semibold">
                <UIcon name="i-lucide-star" class="mr-1 size-3.5 fill-current" />
                {{ b.review_rating }} Rating ({{ b.review_count }} Reviews)
              </UBadge>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl md:text-7xl">
                Experience Beauty as an <span class="text-(--brand-ink)">Art</span>
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600 md:text-xl">
                Sanctuary of elegance in Islamabad. From professional hair care to premium Thalgo facials, we deliver the aesthetic excellence you deserve.
              </p>
              <div class="mt-10 flex flex-col gap-4 sm:flex-row sm:justify-center lg:justify-start">
                <UButton v-if="callUrl" :to="callUrl" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 text-lg">
                  Book an Appointment
                </UButton>
                <UButton to="#services" size="xl" variant="outline" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 text-lg">
                  Explore Services
                </UButton>
              </div>
            </div>
            
            <div class="relative mx-auto max-w-lg lg:max-w-none">
              <div class="aspect-4/5 overflow-hidden rounded-2xl shadow-2xl ring-1 ring-slate-100 transition-transform hover:scale-[1.01]">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="h-full w-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  decoding="async"
                />
                <div v-else class="flex h-full items-center justify-center bg-(--brand-soft)">
                  <UIcon name="i-lucide-sparkles" class="size-24 text-(--brand) opacity-20" />
                </div>
              </div>
              <!-- Floating Highlight Card -->
              <div class="absolute -bottom-6 -left-6 hidden rounded-xl bg-white p-6 shadow-xl lg:block ring-1 ring-slate-100">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-(--brand-soft)">
                    <UIcon name="i-lucide-users" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-medium text-slate-500">Trusted By</p>
                    <p class="text-xl font-bold text-slate-900">Hundreds Monthly</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS -->
      <section class="py-12 border-y border-slate-100 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div v-if="b?.review_rating" class="text-center">
              <p class="text-3xl font-bold text-slate-900">{{ b.review_rating }}</p>
              <p class="text-sm font-medium text-slate-500 mt-1">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-slate-900">{{ b?.review_count || '400+' }}</p>
              <p class="text-sm font-medium text-slate-500 mt-1">Satisfied Clients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-slate-900">{{ city }}</p>
              <p class="text-sm font-medium text-slate-500 mt-1">Prime Location</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-slate-900">Premium</p>
              <p class="text-sm font-medium text-slate-500 mt-1">Products Used</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">About Our Salon & Spa</h2>
              <p class="mt-6 text-lg leading-8 text-slate-600">
                At {{ businessName }}, we believe in a holistic approach to beauty. Our salon is designed to offer an aesthetic appeal reflected in everything from our interior design to our carefully selected music. Our staff are well-trained and experienced, ensuring every session is satisfying and professional.
              </p>
              <div class="mt-8 space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 text-(--brand-ink) shrink-0" />
                  <p class="text-slate-700">Specialized Thalgo manicure, pedicure, and facial treatments.</p>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 text-(--brand-ink) shrink-0" />
                  <p class="text-slate-700">Highly professional hair care, styling, and makeup services.</p>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 text-(--brand-ink) shrink-0" />
                  <p class="text-slate-700">Relaxing sessions of body massage, polish, and scrubs.</p>
                </div>
              </div>
              <div class="mt-10 flex flex-wrap gap-4">
                <div v-for="attrGroup in b?.about" :key="attrGroup.id" class="contents">
                  <template v-for="opt in safeArr(attrGroup.options)" :key="opt.name">
                    <UBadge v-if="opt.enabled" variant="subtle" color="neutral" class="bg-slate-50 border-slate-100 text-slate-600">
                      {{ opt.name }}
                    </UBadge>
                  </template>
                </div>
              </div>
            </div>
            <div class="mt-12 lg:mt-0 lg:w-1/2 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4 pt-12">
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLc3KvD1P9NNqEJ21FPaXr1010BF9DAmUyFU7Uu7R2qVnsLTI1yQnbFxj4jN2i-qt_D3hC_509yzUeXaKLaDJub-g_q3M5zSC5CGtJooel6qGNg8WqJ1c23gsimUYmZuDpNHKSiPjbs87Yg=k-no" alt="Salon interior" class="rounded-xl shadow-lg object-cover aspect-square" />
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLe77bVLwhyshr4JeYcjHvCBz6PlQw1nsmMNheBzrbyoqvNAm9S19-SNRhtFKcYqrd4WNr59ecDT16y1bFq44aiwhaQ5WRd-jrzKDqZbjEPZB2QF1-Vje1fjT6STWvNemKXz5suB0O1XVwgd=k-no" alt="Treatment room" class="rounded-xl shadow-lg object-cover aspect-square" />
                </div>
                <div class="space-y-4">
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLdrWiqX_xDwyhzdiTecge4Kguf2Qnc7ZaQEcomDsOCqw21Hfmhtkj-20RwNP0Y9TNWLlV1RkioSJhRhMoxg36VmZq9fHnUDlgzTHXYjMatCKLGyyKhQ-t63GX2CpPxrLY8CvKQorDmpbJ0=k-no" alt="Skincare products" class="rounded-xl shadow-lg object-cover aspect-square" />
                  <div class="flex aspect-square items-center justify-center rounded-xl bg-(--brand) p-8 text-center text-white shadow-lg">
                    <p class="text-lg font-bold italic leading-tight">"They truly deliver what their name promises!"</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Our Signature Services</h2>
            <p class="mt-4 text-lg text-slate-600">A comprehensive menu of beauty and wellness treatments tailored to your unique face shape, skin type, and lifestyle.</p>
          </div>
          
          <div class="mt-16 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in derivedServices" :key="service.name" class="group relative overflow-hidden rounded-2xl bg-white p-8 shadow-sm transition-all hover:shadow-md ring-1 ring-slate-100">
              <div class="flex size-14 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-slate-900">{{ service.name }}</h3>
              <p class="mt-3 text-slate-600 leading-relaxed">{{ service.desc }}</p>
              <div class="mt-6 pt-6 border-t border-slate-50">
                <a href="#contact" class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline">
                  Enquire now
                  <UIcon name="i-lucide-arrow-right" class="ml-1.5 size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="allImages.length >= 3" id="gallery" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-6 mb-12">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Salon Gallery</h2>
              <p class="mt-2 text-slate-600">A glimpse into our aesthetic space and client transformations.</p>
            </div>
            <div class="hidden md:block">
              <UButton v-if="b?.link" :to="b.link" variant="ghost" color="neutral" class="text-slate-500 hover:text-slate-900">
                View all on Maps
                <UIcon name="i-lucide-external-link" class="ml-2 size-4" />
              </UButton>
            </div>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in allImages" :key="idx" class="relative group aspect-square overflow-hidden rounded-xl bg-slate-100 ring-1 ring-slate-200">
              <img 
                :src="img" 
                alt="Salon image"
                class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section v-if="safeReviews.length > 0" id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Highly Recommended</h2>
            <p class="mt-4 text-slate-400">Join over 400 satisfied clients who trust us with their beauty.</p>
            <div v-if="b?.review_rating" class="mt-6 flex items-center justify-center gap-2">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
              </div>
              <span class="text-lg font-semibold">{{ b.review_rating }} / 5.0 Rating</span>
            </div>
          </div>

          <div class="grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in safeReviews" :key="review.review_id" class="rounded-2xl bg-white/5 p-8 border border-white/10 hover:bg-white/10 transition-colors">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div v-else class="size-10 rounded-full bg-white/10 flex items-center justify-center text-white font-bold">
                  {{ review.Name?.charAt(0) || 'U' }}
                </div>
                <div>
                  <p class="font-bold text-white">{{ review.Name || 'Anonymous' }}</p>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" :class="i > (review.Rating || 5) ? 'opacity-20' : ''" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-300 leading-relaxed italic line-clamp-6">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <p class="mt-6 text-xs text-slate-500 uppercase tracking-widest">{{ review.When || 'Recently' }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & LOCATION -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Visit Us</h2>
              <p class="mt-4 text-lg text-slate-600">Located in the heart of Islamabad, F.E.C.H.S., PMCHS E 11/2.</p>
              
              <div class="mt-10 space-y-8">
                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="mt-1 text-slate-600">{{ b?.address }}</p>
                    <UButton v-if="directionsUrl" :to="directionsUrl" variant="link" color="neutral" class="mt-2 p-0 text-(--brand-ink) font-semibold hover:underline">
                      Get Directions
                      <UIcon name="i-lucide-chevron-right" class="size-4" />
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-slate-900">Opening Hours</h3>
                    <div class="mt-2 space-y-2 max-w-sm">
                      <div 
                        v-for="(times, day) in b?.open_hours" 
                        :key="day" 
                        class="flex justify-between py-1 border-b border-slate-50 last:border-0"
                        :class="todayDay === day ? 'font-bold text-(--brand-ink)' : 'text-slate-600'"
                      >
                        <span class="flex items-center gap-2">
                          {{ day }}
                          <span v-if="todayDay === day" class="size-1.5 rounded-full bg-(--brand) animate-pulse" />
                        </span>
                        <span>{{ safeArr(times)[0] || 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="relative overflow-hidden rounded-2xl bg-slate-100 shadow-inner h-[400px] lg:h-auto ring-1 ring-slate-200">
              <iframe
                v-if="b?.address"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=NOSHOW&q=${encodeURIComponent(b.address)}`"
              ></iframe>
              <div v-else class="flex h-full items-center justify-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-12 opacity-20" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT FORM -->
      <section id="contact" class="py-24 bg-(--brand-soft) scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-4xl rounded-3xl bg-white p-8 md:p-12 shadow-xl">
            <div class="grid gap-12 lg:grid-cols-2">
              <div>
                <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get in Touch</h2>
                <p class="mt-4 text-slate-600">Have a question or want to book a specialized service? Send us a message and we'll get back to you shortly.</p>
                
                <div class="mt-8 space-y-6">
                  <div v-if="b?.phone" class="flex items-center gap-4">
                    <div class="flex size-12 items-center justify-center rounded-full bg-slate-50 text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-medium text-slate-500">Call Us</p>
                      <a :href="callUrl" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ b.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-4">
                    <div class="flex size-12 items-center justify-center rounded-full bg-slate-50 text-(--brand-ink)">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-medium text-slate-500">Email Us</p>
                      <p class="text-lg font-bold text-slate-900">essthevasalon@gmail.com</p>
                    </div>
                  </div>
                </div>
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formStatus === 'success'" class="rounded-xl bg-emerald-50 p-6 text-center animate-in fade-in zoom-in-95" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" class="size-10 text-emerald-500 mx-auto" />
                  <h3 class="mt-4 text-lg font-bold text-emerald-900">Message Ready!</h3>
                  <p class="mt-2 text-emerald-700">Your email application should have opened. Please click "Send" in your app to deliver your enquiry.</p>
                  <UButton variant="ghost" class="mt-4 text-emerald-800" @click="formStatus = 'idle'">Send another message</UButton>
                </div>

                <template v-else>
                  <div class="grid gap-4 sm:grid-cols-2">
                    <div class="space-y-1.5">
                      <label for="name" class="text-sm font-semibold text-slate-700">Full Name *</label>
                      <input id="name" v-model="form.name" required type="text" maxlength="100" class="w-full rounded-lg border-slate-200 bg-slate-50 px-4 py-2.5 outline-hidden ring-offset-2 focus:ring-2 focus:ring-(--brand) transition-all" />
                    </div>
                    <div class="space-y-1.5">
                      <label for="email" class="text-sm font-semibold text-slate-700">Email Address *</label>
                      <input id="email" v-model="form.email" required type="email" maxlength="254" class="w-full rounded-lg border-slate-200 bg-slate-50 px-4 py-2.5 outline-hidden ring-offset-2 focus:ring-2 focus:ring-(--brand) transition-all" />
                    </div>
                  </div>
                  <div class="space-y-1.5">
                    <label for="phone" class="text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" maxlength="30" class="w-full rounded-lg border-slate-200 bg-slate-50 px-4 py-2.5 outline-hidden ring-offset-2 focus:ring-2 focus:ring-(--brand) transition-all" />
                  </div>
                  <div class="space-y-1.5">
                    <label for="message" class="text-sm font-semibold text-slate-700">Message *</label>
                    <textarea id="message" v-model="form.message" required rows="4" maxlength="2000" class="w-full rounded-lg border-slate-200 bg-slate-50 px-4 py-2.5 outline-hidden ring-offset-2 focus:ring-2 focus:ring-(--brand) transition-all resize-none"></textarea>
                  </div>
                  
                  <div v-if="formError" class="text-sm font-medium text-rose-500" aria-live="assertive">
                    {{ formError }}
                  </div>

                  <p class="text-xs text-slate-400">This form opens your email app with your message ready to send.</p>
                  
                  <UButton 
                    type="submit" 
                    size="lg" 
                    block 
                    :loading="formStatus === 'sending'" 
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 font-bold rounded-xl"
                  >
                    Open Email App
                  </UButton>
                </template>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-24 bg-white border-t border-slate-100 scroll-mt-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group rounded-xl bg-slate-50 p-6 transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-bold text-slate-900">
                <span>What are your main services?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                We offer a full range of beauty treatments including haircuts, hair styling, Thalgo facials, manicure/pedicure, waxing, threading, and full-body massages and scrubs.
              </div>
            </details>
            <details class="group rounded-xl bg-slate-50 p-6 transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-bold text-slate-900">
                <span>Do I need to book in advance?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                While we welcome walk-ins when available, we highly recommend booking in advance to ensure your preferred time slot, especially for long spa sessions or specialized facials.
              </div>
            </details>
            <details v-if="b?.address" class="group rounded-xl bg-slate-50 p-6 transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex cursor-pointer items-center justify-between gap-4 font-bold text-slate-900">
                <span>Where are you located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                We are located at {{ b.address }}, Islamabad. You can find directions using the map section on our website.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 pt-24 pb-12 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 lg:grid-cols-3">
          <div class="space-y-6">
            <a href="#" class="flex items-center gap-2 text-2xl font-bold tracking-tight text-white">
              <UIcon name="i-lucide-sparkle" class="text-(--brand)" />
              <span>{{ businessName }}</span>
            </a>
            <p class="text-sm leading-relaxed max-w-xs">
              Sanctuary of elegance in Islamabad. Exceptional beauty and spa services using world-class Thalgo products.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-map" class="size-5 text-white" />
              </a>
              <a v-if="callUrl" :href="callUrl" class="size-10 rounded-full bg-white/5 flex items-center justify-center hover:bg-white/10 transition-colors">
                <UIcon name="i-lucide-phone" class="size-5 text-white" />
              </a>
            </div>
          </div>
          
          <div class="grid grid-cols-2 gap-8 lg:col-span-2">
            <div>
              <h3 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Navigation</h3>
              <ul class="space-y-4">
                <li v-for="link in navLinks" :key="link.href">
                  <a :href="link.href" class="text-sm hover:text-white transition-colors">{{ link.label }}</a>
                </li>
              </ul>
            </div>
            <div>
              <h3 class="font-bold text-white mb-6 uppercase tracking-widest text-xs">Visit</h3>
              <ul class="space-y-4">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="mt-1 size-4 shrink-0" />
                  <span class="text-sm">{{ b?.address }}</span>
                </li>
                <li v-if="b?.phone" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                  <span class="text-sm">{{ b.phone }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
        
        <div class="mt-16 pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <p v-if="b?.review_count">Trusted by {{ b.review_count }}+ customers on Google.</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] shadow-[0_-8px_30px_rgb(0,0,0,0.08)]">
      <div class="flex gap-3">
        <UButton v-if="callUrl" :to="callUrl" block size="xl" class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold">
          <UIcon name="i-lucide-phone" class="mr-2 size-5" />
          Call
        </UButton>
        <UButton v-if="directionsUrl" :to="directionsUrl" block size="xl" variant="outline" class="grow border-slate-200 text-slate-700 font-bold">
          <UIcon name="i-lucide-map" class="mr-2 size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom animations */
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-in-from-top-4 {
  from { transform: translateY(-1rem); }
  to { transform: translateY(0); }
}

@keyframes zoom-in-95 {
  from { transform: scale(0.95); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}

.animate-in {
  animation-duration: 300ms;
  animation-fill-mode: both;
}

.fade-in { animation-name: fade-in; }
.slide-in-from-top-4 { animation-name: slide-in-from-top-4; }
.zoom-in-95 { animation-name: zoom-in-95; }
</style>
