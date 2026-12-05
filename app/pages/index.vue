<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 72.9675982,
  latitude: 33.6982599,
  title: "Esstheva Salon and Spa",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "MXX9+829 Esstheva Salon and Spa, Street 5 Hill Rd, F.E.C.H.S. PMCHS E 11/2 E-11, Islamabad, 44230, Pakistan",
  open_hours: {
    Friday: ["10 AM–8 PM"],
    Monday: ["10 AM–8 PM"],
    Saturday: ["10 AM–9 PM"],
    Sunday: ["10 AM–9 PM"],
    Thursday: ["10 AM–8 PM"],
    Tuesday: ["10 AM–8 PM"],
    Wednesday: ["10 AM–8 PM"]
  },
  phone: "+92 33454957",
  review_count: 417,
  review_rating: 4.8,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe_W3mNRcufsyW1VD5LahPnv7YW8TaAHyj7x_HEEHmzh7RRcmjDMo2uYJBiLh_GYX6DSOkfAd35tETs2JepwDhCIDgZroyKIPdgBn25nDSOr-6pObEzMUTcGEDRynexPYTIJtPK=w427-h240-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "F.E.C.H.S. PMCHS E 11/2 E-11",
    street: "MXX9+829, Street 5 Hill Rd",
    city: "Islamabad",
    postal_code: "44230",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible restroom", enabled: true }]
    }
  ],
  user_reviews: []
})

useSeoMeta({
  title: `${b.value?.title || 'Esstheva Salon and Spa'} | Beauty Salon in Islamabad`,
  description: `Experience professional beauty services, hair styling, massages, manicures, and facials at ${b.value?.title || 'Esstheva Salon and Spa'} in Islamabad. Rated 4.8/5 by over 400 clients.`,
  ogTitle: `${b.value?.title || 'Esstheva Salon and Spa'} | Beauty Salon in Islamabad`,
  ogDescription: `Professional beauty salon and spa offering massages, hair care, facials, manicures and pedicures in Islamabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Esstheva Salon and Spa'} | Beauty Salon`,
  twitterDescription: `Professional beauty salon and spa offering massages, hair care, facials, manicures and pedicures in Islamabad.`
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

useSchemaOrg([
  defineWebPage({
    name: b.value?.title || 'Esstheva Salon and Spa'
  }),
  defineWebSite({
    name: b.value?.title || 'Esstheva Salon and Spa'
  }),
  defineLocalBusiness({
    '@type': 'BeautySalon',
    name: b.value?.title || 'Esstheva Salon and Spa',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || undefined,
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      postalCode: b.value?.complete_address?.postal_code || '44230',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 33.6982599,
      longitude: b.value?.longitude || 72.9675982
    },
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating || 4.8,
      reviewCount: b.value?.review_count || 417
    }
  })
])

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const businessName = computed(() => cleanString(b.value?.title) || 'Esstheva Salon and Spa')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessRating = computed(() => b.value?.review_rating || 4.8)
const businessReviewCount = computed(() => b.value?.review_count || 417)
const businessAddress = computed(() => cleanString(b.value?.address) || 'Street 5 Hill Rd, E-11, Islamabad')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')

const formattedHours = computed(() => {
  const hours = b.value?.open_hours
  if (!hours || typeof hours !== 'object') return []
  return Object.entries(hours).map(([day, times]) => ({
    day,
    time: Array.isArray(times) ? times.join(', ') : String(times)
  }))
})

const currentWeekday = ref('')
onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentWeekday.value = formatter.format(new Date())
  } catch {
    currentWeekday.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

const reviews = computed(() => {
  const rawReviews = safeArray(b.value?.user_reviews)
  return rawReviews.filter(r => cleanString(r?.Description || r?.text_original)).slice(0, 6)
})

const reviewPhotos = computed(() => {
  const photos: string[] = []
  const rawReviews = safeArray(b.value?.user_reviews)
  for (const r of rawReviews) {
    const imgs = safeArray(r?.Images)
    for (const img of imgs) {
      if (typeof img === 'string' && img.trim()) {
        photos.push(img.trim())
      }
    }
  }
  if (cleanString(b.value?.thumbnail)) {
    photos.unshift(b.value.thumbnail)
  }
  return Array.from(new Set(photos)).slice(0, 9)
})

const enabledAttributes = computed(() => {
  const abouts = safeArray(b.value?.about)
  const list: string[] = []
  for (const group of abouts) {
    const options = safeArray(group?.options)
    for (const opt of options) {
      if (opt && opt.enabled && typeof opt.name === 'string') {
        list.push(opt.name)
      }
    }
  }
  return list
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = encodeURIComponent(businessAddress.value)
  return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lon = b.value?.longitude || b.value?.longtitude
  if (lat && lon) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`
})

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactErrorMsg = ref('')

function handleContactSubmit() {
  contactErrorMsg.value = ''
  
  if (contactForm.value.website.trim() !== '') {
    contactStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()
  const phone = contactForm.value.phone.trim()

  if (!name || name.length > 100) {
    contactErrorMsg.value = 'Please enter a valid name (maximum 100 characters).'
    contactStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    contactErrorMsg.value = 'Please enter a valid email address.'
    contactStatus.value = 'error'
    return
  }

  if (!message || message.length > 2000) {
    contactErrorMsg.value = 'Please enter a message (maximum 2000 characters).'
    contactStatus.value = 'error'
    return
  }

  contactStatus.value = 'sending'

  const recipient = 'info@essthevasalon.com' // Fallback or direct inquiry
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    contactStatus.value = 'success'
  } catch {
    contactStatus.value = 'error'
    contactErrorMsg.value = 'Could not open your email application automatically. Please contact us directly by phone or email.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-800 font-sans antialiased selection:bg-rose-100 selection:text-rose-900" style="--brand: #9f1239; --brand-dark: #881337; --brand-soft: #fff1f2; --brand-ink: #881337;">
    
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-stone-900 font-serif text-xl sm:text-2xl font-medium tracking-tight">
          <span class="text-(--brand)">✦</span> {{ businessName }}
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <span v-if="businessPhone" class="text-sm font-medium text-stone-700 hidden lg:inline">
            <UIcon name="i-lucide-phone" class="w-4 h-4 inline mr-1 text-(--brand)" />
            {{ businessPhone }}
          </span>
          <UButton 
            as="a"
            :href="businessPhone ? `tel:${businessPhone}` : '#contact'"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-full transition-shadow shadow-xs hover:shadow-md"
          >
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) rounded-lg"
          aria-label="Toggle navigation menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-nav"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-nav"
        class="md:hidden bg-white border-b border-stone-200 px-6 py-6 space-y-4 shadow-xl"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-stone-800">
          <a href="#about" @click="mobileMenuOpen = false" class="hover:text-(--brand)">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="hover:text-(--brand)">Services</a>
          <a href="#gallery" @click="mobileMenuOpen = false" class="hover:text-(--brand)">Gallery</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-(--brand)">Reviews</a>
          <a href="#hours" @click="mobileMenuOpen = false" class="hover:text-(--brand)">Hours</a>
          <a href="#location" @click="mobileMenuOpen = false" class="hover:text-(--brand)">Location</a>
          <a href="#faq" @click="mobileMenuOpen = false" class="hover:text-(--brand)">FAQ</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="hover:text-(--brand)">Contact Us</a>
        </nav>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="text-stone-700 font-medium flex items-center gap-2">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            {{ businessPhone }}
          </a>
          <UButton 
            as="a"
            href="#contact"
            @click="mobileMenuOpen = false"
            class="bg-(--brand) text-white text-center justify-center py-2.5 rounded-full"
          >
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-20 lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            alt="Esstheva Salon and Spa Interior" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
          />
          <div class="absolute inset-0 bg-gradient-to-r from-stone-950 via-stone-950/80 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md text-rose-200 text-xs sm:text-sm font-medium">
              <UIcon name="i-lucide-sparkles" class="w-4 h-4" />
              Premier Beauty Salon & Spa in {{ businessCity }}
            </div>

            <h1 class="text-4xl sm:text-6xl lg:text-7xl font-serif font-medium tracking-tight text-pretty">
              {{ businessName }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-light text-pretty max-w-2xl">
              Immerse yourself in complete relaxation and rejuvenation. From professional full-body massages and revitalizing Thalgo facials to exquisite hair care, expert styling, and meticulous manicures.
            </p>

            <div class="flex flex-wrap items-center gap-4 pt-2">
              <UButton 
                as="a"
                href="#contact"
                class="bg-rose-700 hover:bg-rose-800 text-white font-medium px-8 py-3.5 rounded-full shadow-lg transition-transform hover:-translate-y-0.5"
              >
                Book Your Session
              </UButton>
              <UButton 
                as="a"
                href="#services"
                variant="outline"
                class="bg-white/10 hover:bg-white/20 text-white border-white/20 font-medium px-8 py-3.5 rounded-full backdrop-blur-md transition-colors"
              >
                Explore Services
              </UButton>
            </div>

            <div class="flex items-center gap-6 pt-6 border-t border-white/10 text-sm text-stone-300">
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <span class="font-semibold text-white">{{ businessRating }}</span>
                <span>({{ businessReviewCount }} verified reviews)</span>
              </div>
              <div class="hidden sm:flex items-center gap-2">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-rose-400" />
                <span>{{ businessCity }}, Pakistan</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="bg-white border-b border-stone-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-stone-100 [&:nth-child(even)]:border-none">
            <div class="space-y-1 px-4">
              <p class="text-2xl sm:text-3xl font-serif font-medium text-stone-900">{{ businessRating }}/5.0</p>
              <p class="text-xs sm:text-sm text-stone-500">Client Rating on Google</p>
            </div>
            <div class="space-y-1 px-4">
              <p class="text-2xl sm:text-3xl font-serif font-medium text-stone-900">{{ businessReviewCount }}+</p>
              <p class="text-xs sm:text-sm text-stone-500">Satisfied Clients</p>
            </div>
            <div class="space-y-1 px-4">
              <p class="text-2xl sm:text-3xl font-serif font-medium text-stone-900">Expert</p>
              <p class="text-xs sm:text-sm text-stone-500">Trained Professional Staff</p>
            </div>
            <div class="space-y-1 px-4">
              <p class="text-2xl sm:text-3xl font-serif font-medium text-stone-900">Thalgo</p>
              <p class="text-xs sm:text-sm text-stone-500">Premium Products Stocked</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="space-y-6">
              <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">About Our Sanctuary</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900 text-pretty">
                A refined space designed to make your day extraordinary.
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                Located in the heart of {{ businessCity }}, {{ businessName }} truly delivers what its name promises. Our clients frequently highlight our exceptionally well-trained and experienced staff, premium product selection, and tranquil atmosphere.
              </p>
              <p class="text-stone-600 leading-relaxed text-pretty">
                From soothing full-body massages, precise waxing, and refreshing manicures and pedicures to advanced Thalgo facials and detailed hair styling, every visit is tailored to provide a calming, rejuvenating experience.
              </p>

              <div v-if="enabledAttributes.length > 0" class="pt-2">
                <h3 class="text-xs font-semibold uppercase tracking-wider text-stone-400 mb-3">Facility Amenities</h3>
                <div class="flex flex-wrap gap-2">
                  <span v-for="attr in enabledAttributes" :key="attr" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-stone-200 text-xs font-medium text-stone-700 shadow-xs">
                    <UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" />
                    {{ attr }}
                  </span>
                </div>
              </div>

              <div class="pt-4">
                <UButton 
                  as="a"
                  href="#contact"
                  class="bg-stone-900 hover:bg-stone-800 text-white font-medium px-6 py-3 rounded-full transition-colors"
                >
                  Schedule Your Visit
                </UButton>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <img 
                  v-if="reviewPhotos[0]" 
                  :src="reviewPhotos[0]" 
                  alt="Salon interior ambiance" 
                  class="w-full h-64 object-cover rounded-2xl shadow-md"
                  loading="lazy"
                />
                <div class="bg-(--brand-soft) p-6 rounded-2xl border border-rose-100 space-y-2">
                  <UIcon name="i-lucide-heart" class="w-6 h-6 text-(--brand)" />
                  <p class="font-serif font-medium text-stone-900 text-lg">Client Favorite</p>
                  <p class="text-xs text-stone-600 leading-relaxed">Relaxing sessions, top-tier Thalgo products, and immaculate attention to detail.</p>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-stone-900 text-white p-6 rounded-2xl space-y-2 shadow-md">
                  <p class="text-rose-300 text-xs uppercase tracking-wider font-semibold">Environment</p>
                  <p class="font-serif text-lg font-medium">Aesthetic Appeal & Calm Music</p>
                  <p class="text-xs text-stone-300 leading-relaxed">Thoughtfully designed interiors and peaceful acoustics.</p>
                </div>
                <img 
                  v-if="reviewPhotos[1]" 
                  :src="reviewPhotos[1]" 
                  alt="Salon treatment preview" 
                  class="w-full h-64 object-cover rounded-2xl shadow-md"
                  loading="lazy"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
              Professional Beauty & Spa Services
            </h2>
            <p class="text-stone-600 text-sm sm:text-base">
              Experienced professionals dedicated to your personal care, styling, and relaxation.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:border-rose-200 transition-all hover:shadow-lg space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Spa & Body Treatments</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Indulge in long, satisfying full-body massages, soothing body scrubs, and polishing sessions designed to refresh your skin and ease tension.
              </p>
              <ul class="text-xs text-stone-500 space-y-1 pt-2">
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Full body massage</li>
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Body polish & scrub</li>
              </ul>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:border-rose-200 transition-all hover:shadow-lg space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-flower-2" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Facials & Thalgo Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Experience premium skincare treatments featuring authentic Thalgo products administered by skilled estheticians for a glowing complexion.
              </p>
              <ul class="text-xs text-stone-500 space-y-1 pt-2">
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Thalgo signature facials</li>
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Skin rejuvenation</li>
              </ul>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:border-rose-200 transition-all hover:shadow-lg space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-scissors" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Hair Care & Styling</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Detailed haircuts tailored to your facial structure, professional blow-drys, and expert styling services for any occasion.
              </p>
              <ul class="text-xs text-stone-500 space-y-1 pt-2">
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Precision haircuts</li>
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Professional blow-drys</li>
              </ul>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:border-rose-200 transition-all hover:shadow-lg space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-hand" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Manicure & Pedicure</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Meticulous nail care and grooming leaving your hands and feet feeling exceptionally fresh, clean, and soft.
              </p>
              <ul class="text-xs text-stone-500 space-y-1 pt-2">
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Thalgo manicures</li>
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Relaxing pedicures</li>
              </ul>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:border-rose-200 transition-all hover:shadow-lg space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-eye" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Eyebrow Shaping</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Neat, natural, and perfectly shaped eyebrows customized to suit your unique face shape with gentle care.
              </p>
              <ul class="text-xs text-stone-500 space-y-1 pt-2">
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Custom facial mapping</li>
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Neat & natural finish</li>
              </ul>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200/80 hover:border-rose-200 transition-all hover:shadow-lg space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-palette" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Waxing & Grooming</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Professional waxing services performed with utmost care and attention to client comfort by experienced specialists.
              </p>
              <ul class="text-xs text-stone-500 space-y-1 pt-2">
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Professional execution</li>
                <li class="flex items-center gap-1.5"><UIcon name="i-lucide-check" class="w-3.5 h-3.5 text-(--brand)" /> Comfortable experience</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="reviewPhotos.length >= 3" id="gallery" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Visual Showcase</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
              Moments at Esstheva
            </h2>
            <p class="text-stone-600 text-sm sm:text-base">
              Real photos captured at our salon and shared by our valued clients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(photo, idx) in reviewPhotos" :key="idx" class="relative group overflow-hidden rounded-2xl shadow-sm aspect-4/3 bg-stone-200">
              <img 
                :src="photo" 
                :alt="`Salon and customer photo ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                @error="(e: Event) => { const target = e.target as HTMLElement; if (target) target.parentElement!.style.display = 'none'; }"
              />
              <div class="absolute inset-0 bg-stone-900/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-white text-xs font-medium bg-stone-900/60 backdrop-blur-md px-3 py-1 rounded-full">
                  Verified Client Photo
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Why Clients Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
              Exceptional Care & Professionalism
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-serif font-bold text-lg">01</div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Experienced Staff</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Reviewers consistently highlight our multi-year experienced specialists who listen carefully and deliver precise results tailored to your preferences.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-serif font-bold text-lg">02</div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Premium Products</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                We maintain a well-stocked inventory of commendable, high-grade products like Thalgo to ensure your skin and hair receive the best nourishment.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
              <div class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-serif font-bold text-lg">03</div>
              <h3 class="text-xl font-serif font-medium text-stone-900">Calming Ambiance</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                From curated acoustic music selection to refined interior aesthetics, every element is crafted to ensure you leave feeling relaxed and refreshed.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-stone-900 text-white text-center relative overflow-hidden">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 space-y-6">
          <h2 class="text-3xl sm:text-5xl font-serif font-medium text-pretty">
            Ready to make your day extraordinary?
          </h2>
          <p class="text-stone-300 max-w-xl mx-auto text-sm sm:text-base">
            Book an appointment today with our experienced beauty specialists in Islamabad.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-4">
            <UButton 
              as="a"
              href="#contact"
              class="bg-rose-700 hover:bg-rose-800 text-white font-medium px-8 py-3.5 rounded-full shadow-lg"
            >
              Book Your Appointment
            </UButton>
            <UButton 
              v-if="businessPhone"
              as="a"
              :href="`tel:${businessPhone}`"
              variant="outline"
              class="bg-white/10 hover:bg-white/20 text-white border-white/20 font-medium px-8 py-3.5 rounded-full backdrop-blur-md"
            >
              Call {{ businessPhone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
                Selected Client Reviews
              </h2>
              <p class="text-stone-600 text-sm sm:text-base">
                Read what our clients have to say about their experiences at {{ businessName }}.
              </p>
            </div>
            <div class="bg-white p-6 rounded-2xl border border-stone-200 flex items-center gap-4 shadow-xs">
              <div class="text-3xl font-serif font-medium text-stone-900">{{ businessRating }}</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <p class="text-xs text-stone-500 mt-0.5">Based on {{ businessReviewCount }} reviews</p>
              </div>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, idx) in reviews" :key="idx" class="bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-stone-400">{{ review.When || 'Recent' }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic text-pretty">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-100">
                <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-900 font-serif font-medium flex items-center justify-center overflow-hidden">
                  <img 
                    v-if="review.ProfilePicture" 
                    :src="review.ProfilePicture" 
                    :alt="review.Name || 'Client'" 
                    class="w-full h-full object-cover"
                    @error="(e: Event) => { const target = e.target as HTMLElement; if (target) target.style.display = 'none'; }"
                  />
                  <span v-else>{{ (review.Name || 'C').charAt(0) }}</span>
                </div>
                <div>
                  <p class="font-medium text-sm text-stone-900">{{ review.Name || 'Verified Client' }}</p>
                  <p class="text-xs text-stone-500">Verified Google Review</p>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-stone-500">
            No client reviews currently available to display.
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-24 bg-white border-y border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-sm sm:text-base">
              We are open to serve you throughout the week.
            </p>
          </div>

          <div class="bg-stone-50 rounded-2xl border border-stone-200 overflow-hidden divide-y divide-stone-200">
            <div 
              v-for="item in formattedHours" 
              :key="item.day"
              class="flex items-center justify-between px-6 py-4 text-sm"
              :class="{ 'bg-rose-50/50 font-medium text-(--brand)': currentWeekday === item.day }"
            >
              <span class="text-stone-800 flex items-center gap-2">
                {{ item.day }}
                <span v-if="currentWeekday === item.day" class="text-[10px] bg-rose-100 text-rose-800 px-2 py-0.5 rounded-full">Today</span>
              </span>
              <span class="text-stone-600 font-medium">{{ item.time }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Visit Us</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
                Our Location
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                Conveniently situated in Islamabad with accessible facilities and welcoming surroundings.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="font-medium text-stone-900">Address</p>
                    <p class="text-sm text-stone-600 mt-0.5">{{ businessAddress }}</p>
                  </div>
                </div>

                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="font-medium text-stone-900">Phone</p>
                    <a :href="`tel:${businessPhone}`" class="text-sm text-(--brand) hover:underline mt-0.5 inline-block">{{ businessPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton 
                  as="a"
                  :href="mapDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="bg-stone-900 hover:bg-stone-800 text-white font-medium px-6 py-3 rounded-full inline-flex items-center gap-2"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="h-96 w-full rounded-2xl overflow-hidden border border-stone-200 shadow-sm">
              <iframe 
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen="" 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Esstheva Salon and Spa Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Questions & Answers</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-sm sm:text-base">
              Everything you need to know about visiting Esstheva Salon and Spa.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center font-medium text-stone-900 cursor-pointer list-none">
                <span>What services does Esstheva Salon and Spa offer?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                We offer a wide variety of services including full-body massages, body scrubs and polish, Thalgo manicures and pedicures, advanced Thalgo facials, professional hair care and styling, eyebrow shaping, waxing, and makeup services.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center font-medium text-stone-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                We are open Monday through Friday from 10 AM to 8 PM, and on Saturdays and Sundays from 10 AM to 9 PM.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center font-medium text-stone-900 cursor-pointer list-none">
                <span>Where are you located?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                Our salon is located at {{ businessAddress }}. Wheelchair accessible restrooms are available for our guests.
              </p>
            </details>

            <details class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 open:bg-white open:shadow-sm transition-all">
              <summary class="flex justify-between items-center font-medium text-stone-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="text-stone-600 text-sm mt-4 leading-relaxed">
                You can easily book an appointment by calling us at {{ businessPhone }} or by filling out the contact form on this page to send us a direct message.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16">
            
            <div class="space-y-6">
              <span class="text-(--brand) font-semibold tracking-wider uppercase text-xs">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-medium text-stone-900">
                Contact Our Team
              </h2>
              <p class="text-stone-600 leading-relaxed text-pretty">
                Have questions or ready to book your next salon session? Reach out to us directly or send us a message through the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="businessPhone" class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Phone Number</p>
                    <a :href="`tel:${businessPhone}`" class="font-medium text-stone-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Location</p>
                    <p class="font-medium text-stone-900">{{ businessAddress }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 sm:p-10 rounded-2xl border border-stone-200 shadow-sm">
              <h3 class="text-2xl font-serif font-medium text-stone-900 mb-6">Send Us a Message</h3>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input type="text" id="website-field" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="contact-name" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-1.5">Your Name *</label>
                  <input 
                    type="text" 
                    id="contact-name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50/50"
                    placeholder="Enter your name"
                  />
                </div>

                <div>
                  <label for="contact-email" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-1.5">Your Email *</label>
                  <input 
                    type="email" 
                    id="contact-email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50/50"
                    placeholder="your.email@example.com"
                  />
                </div>

                <div>
                  <label for="contact-phone" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-1.5">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="contact-phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50/50"
                    placeholder="Your phone number"
                  />
                </div>

                <div>
                  <label for="contact-message" class="block text-xs font-semibold uppercase tracking-wider text-stone-600 mb-1.5">Your Message *</label>
                  <textarea 
                    id="contact-message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-stone-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-stone-50/50"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="contactStatus === 'error'" class="p-3 bg-red-50 text-red-700 text-xs rounded-xl" aria-live="polite">
                  {{ contactErrorMsg }}
                </div>

                <div v-if="contactStatus === 'success'" class="p-3 bg-emerald-50 text-emerald-800 text-xs rounded-xl" aria-live="polite">
                  Your email app should have opened with your message ready. If it did not, please contact us directly at <span class="font-medium">info@essthevasalon.com</span> or call <span class="font-medium">{{ businessPhone }}</span>.
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="contactStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3.5 px-6 rounded-full transition-shadow shadow-xs hover:shadow-md min-h-[44px] cursor-pointer disabled:opacity-50"
                  >
                    {{ contactStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                  <p class="text-[11px] text-stone-400 text-center mt-3">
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
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          
          <div class="space-y-4 md:col-span-2">
            <span class="text-white font-serif text-xl font-medium tracking-tight">
              <span class="text-(--brand)">✦</span> {{ businessName }}
            </span>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Professional beauty salon and spa in {{ businessCity }}, offering full-body massages, facials, hair care, and manicures in a tranquil environment.
            </p>
          </div>

          <div class="space-y-3">
            <p class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</p>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <p class="text-xs font-semibold uppercase tracking-wider text-white">Location & Hours</p>
            <p class="text-sm text-stone-400">{{ businessAddress }}</p>
            <p v-if="businessPhone" class="text-sm text-stone-400">Phone: {{ businessPhone }}</p>
            <p class="text-xs text-stone-400 pt-2">Open Daily: 10 AM–8 PM / 9 PM</p>
          </div>

        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-stone-300">Privacy Policy</a>
            <a href="#contact" class="hover:text-stone-300">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-3 shadow-lg">
      <a 
        v-if="businessPhone"
        :href="`tel:${businessPhone}`"
        class="flex-1 bg-stone-100 hover:bg-stone-200 text-stone-900 font-medium py-3 px-4 rounded-full text-center text-sm flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        Call Us
      </a>
      <a 
        href="#contact"
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 px-4 rounded-full text-center text-sm shadow-xs flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        Book Now
      </a>
    </div>

  </div>
</template>
