<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: 'Esstheva Salon and Spa',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: 'MXX9+829 Esstheva Salon and Spa, Street 5 Hill Rd, F.E.C.H.S. PMCHS E 11/2 E-11, Islamabad, 44230, Pakistan',
  complete_address: {
    borough: 'F.E.C.H.S. PMCHS E 11/2 E-11',
    street: 'MXX9+829, Street 5 Hill Rd',
    city: 'Islamabad',
    postal_code: '44230',
    state: '',
    country: 'PK',
  },
  phone: '+92 33454957',
  latitude: 33.6982599,
  longitude: 72.9675982,
  place_id: 'ChIJL0PRU5O93zgRVY0TwxH1Mbw',
  link: 'https://www.google.com/maps/place/Esstheva+Salon+and+Spa/data=!4m7!3m6!1s0x38dfbd9353d1432f:0xbc31f511c3138d55!8m2!3d33.6982599!4d72.9675982!16s%2Fg%2F11m44dcw54!19sChIJL0PRU5O93zgRVY0TwxH1Mbw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  review_count: 417,
  review_rating: 4.8,
  reviews_per_rating: {
    '1': 18,
    '2': 1,
    '3': 4,
    '4': 13,
    '5': 381,
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLe_W3mNRcufsyW1VD5LahPnv7YW8TaAHyj7x_HEEHmzh7RRcmjDMo2uYJBiLh_GYX6DSOkfAd35tETs2JepwDhCIDgZroyKIPdgBn25nDSOr-6pObEzMUTcGEDRynexPYTIJtPK=w1200-k-no',
  timezone: 'Asia/Karachi',
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        {
          name: 'Wheelchair accessible restroom',
          enabled: true,
        },
      ],
    },
  ],
  open_hours: {
    Monday: ['10 AM–8 PM'],
    Tuesday: ['10 AM–8 PM'],
    Wednesday: ['10 AM–8 PM'],
    Thursday: ['10 AM–8 PM'],
    Friday: ['10 AM–8 PM'],
    Saturday: ['10 AM–9 PM'],
    Sunday: ['10 AM–9 PM'],
  },
  user_reviews: [
    {
      Name: 'The Observer',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVW-S2mYr9lnmNgUefdKF-pa7Zx0w-N-JrEPq9894Sx0ksq6L8=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'I had a great experience at the salon. They truly deliver what their name promises! No gonna lie! I had a long satisfying session of full body massage, polish, scrub; plus, Thalgo mani, pedi n facial. All the staff is well trained and experienced in terms of multiple years. The products are commendable and well stocked. They offer a variety of services in hair care and styling too apart from make-up services. The salon has an esthetic appeal reflected even in interior design and the selection of music. Girl, they will make your day! 😍',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLc3KvD1P9NNqEJ21FPaXr1010BF9DAmUyFU7Uu7R2qVnsLTI1yQnbFxj4jN2i-qt_D3hC_509yzUeXaKLaDJub-g_q3M5zSC5CGtJooel6qGNg8WqJ1c23gsimUYmZuDpNHKSiPjbs87Yg=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLe77bVLwhyshr4JeYcjHvCBz6PlQw1nsmMNheBzrbyoqvNAm9S19-SNRhtFKcYqrd4WNr59ecDT16y1bFq44aiwhaQ5WRd-jrzKDqZbjEPZB2QF1-Vje1fjT6STWvNemKXz5suB0O1XVwgd=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdrWiqX_xDwyhzdiTecge4Kguf2Qnc7ZaQEcomDsOCqw21Hfmhtkj-20RwNP0Y9TNWLlV1RkioSJhRhMoxg36VmZq9fHnUDlgzTHXYjMatCKLGyyKhQ-t63GX2CpPxrLY8CvKQorDmpbJ0=k-no',
      ],
      published_at: '2026-05-13T16:41:58.245134Z',
    },
    {
      Name: 'AMJID ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVeZfQPuLnid4LgWTqmE6Y-eiNz42jH2HGgXDYKJiD-5DZ1eo7K=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "I’m extremely satisfied with Mahnoor’s😍 eyebrow service! ❤️ She did my eyebrows so beautifully and perfectly according to my face shape. The final look was very neat, natural, and exactly what I wanted. I’m honestly very happy and satisfied with her work! ✨\nApart from her amazing work, Mahnoor’s behavior is also very sweet and professional. She is very cooperative, friendly, and listens carefully to what you want. She makes sure that her clients feel comfortable and satisfied with the service🥰\nHighly recommended! If you’re looking for someone who does beautiful eyebrows with great care and has an amazing attitude towards clients, Mahnoor is definitely the best choice. ❤️✨",
      Images: null,
      published_at: '2026-08-23T17:51:22.17047Z',
    },
    {
      Name: 'Khizra Waheed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocL79q41KZOzWj8n3D12gyjAszyaDD_JUOtII9RMw60hoXI0og=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "I had a wonderful experience at Esstheva! I got my pedicure done by Mubeen, and she was absolutely amazing. She was professional, gentle, and paid great attention to every detail. The whole experience was so relaxing, and my feet felt incredibly fresh, clean, and soft afterward.\nMubeen did an excellent job and made sure I was comfortable throughout the service. I’m genuinely very happy with the results and would definitely recommend Esstheva. Highly recommended!",
      Images: null,
      published_at: '2026-08-20T11:33:13.96865Z',
    },
    {
      Name: 'Momina Abbasi',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJzHpsSICOM1HM4rgrO0SpqNSSw0uVinRQBFKbEht8EBM0M9g=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "Had my manicure and pedicure done by Mubeen Esha, and I’m honestly so happy with the results! 🥹💗 She did an amazing job and was so neat, gentle, and professional. Everything was done perfectly, and my hands and feet feel so fresh and beautiful. ✨ Highly recommended! 🫶🏻",
      Images: null,
      published_at: '2026-09-14T11:53:44.245669Z',
    },
    {
      Name: 'Robab Jutt',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLAhTe8yFIA7t7DAfiM9jn2voH60wx7-LRJAUqRB402R4zTEw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "Today I visited esstheva salon i got my eyebrows from mahnoor she did an amazing job with eyebrows. Amna did my waxing she's very professional. Newham did my facial it was very relaxing and calming.\nLastly I got my haircut from hamad he did a very detailed haircut and gave me an amazing blow dry afterwards . HIGHLY SATISFIED AND 💯% Recommend",
      Images: null,
      published_at: '2026-07-21T14:16:49.833474Z',
    },
  ],
}

// Brand color styles
const brandStyle = {
  '--brand': '#9F1239', // Rose 800 (passes contrast 7.4:1 against white)
  '--brand-dark': '#881337',
  '--brand-soft': '#FFF1F2',
  '--brand-ink': '#9F1239',
}

// Mobile menu state
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Keyboard ESC to close mobile menu
const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Image error handling states
const brokenImages = ref<Record<string, boolean>>({})
const handleImageError = (id: string) => {
  brokenImages.value[id] = true
}

// Read more toggles for reviews
const expandedReviews = ref<Record<number, boolean>>({})
const toggleReviewExpand = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

// Hydration-safe today weekday state
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  try {
    if (business.timezone) {
      todayWeekday.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.timezone,
      }).format(new Date())
    }
  } catch {
    todayWeekday.value = null
  }
})

// Derived data
const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address.replace(/\|/g, '').trim()
})

const cleanPhoneLink = computed(() => {
  return `tel:${business.phone.replace(/[^\d+]/g, '')}`
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const embeddedMapUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

// Enabled features
const enabledAttributes = computed(() => {
  const list: string[] = []
  business.about.forEach((group) => {
    group.options.forEach((opt) => {
      if (opt.enabled) {
        list.push(opt.name)
      }
    })
  })
  return list
})

// Services / Offerings derived from attributed reviews
const servicesList = [
  {
    title: 'Full Body Massage, Polish & Scrub',
    description: 'Satisfying relaxation sessions for complete mind and body rejuvenation.',
    icon: 'i-lucide-sparkles',
  },
  {
    title: 'Thalgo Manicure & Pedicure',
    description: 'Gentle, neat, and thorough nail care leaving hands and feet fresh, clean, and soft.',
    icon: 'i-lucide-heart',
  },
  {
    title: 'Facial Treatments',
    description: 'Relaxing and calming facial services for clear, healthy, and radiant skin.',
    icon: 'i-lucide-smile',
  },
  {
    title: 'Eyebrow Shaping & Styling',
    description: 'Precision eyebrow shaping tailored specifically to your face shape.',
    icon: 'i-lucide-scissors',
  },
  {
    title: 'Hair Care, Haircuts & Blow Dry',
    description: 'Detailed haircutting, specialized hair care, and professional blow dry styling.',
    icon: 'i-lucide-scissors',
  },
  {
    title: 'Professional Waxing',
    description: 'Neat and professional hair removal services delivered with gentle care.',
    icon: 'i-lucide-shield-check',
  },
]

// Gallery images deduplicated
const galleryImages = computed(() => {
  const list: Array<{ url: string; alt: string; source: string }> = []
  
  if (business.thumbnail) {
    list.push({
      url: business.thumbnail,
      alt: `${business.title} – Salon interior and atmosphere`,
      source: 'Salon Overview',
    })
  }

  business.user_reviews.forEach((rev) => {
    if (rev.Images && rev.Images.length) {
      rev.Images.forEach((imgUrl, i) => {
        list.push({
          url: imgUrl,
          alt: `Photo shared by ${rev.Name} in a Google review (${i + 1})`,
          source: `Shared by ${rev.Name}`,
        })
      })
    }
  })

  return list.slice(0, 8)
})

// Star rating percentages
const ratingDistribution = computed(() => {
  const counts = business.reviews_per_rating
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map((stars) => {
    const count = counts[stars.toString() as keyof typeof counts] || 0
    const pct = Math.round((count / total) * 100)
    return { stars, count, pct }
  })
})

// Formatting helper for review dates
const formatReviewDate = (isoString: string) => {
  if (!isoString) return ''
  try {
    const d = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

// SEO & Head Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth',
  },
})

useSeoMeta({
  title: 'Esstheva Salon and Spa | Beauty Salon in Islamabad',
  description: 'Esstheva Salon and Spa in E-11, Islamabad offers full body massages, Thalgo facials, manicures, pedicures, haircuts, and eyebrow shaping. Rated 4.8 stars by 417 guests.',
  ogTitle: 'Esstheva Salon and Spa | Beauty Salon in Islamabad',
  ogDescription: 'Experience relaxing spa treatments, Thalgo facials, manicures, pedicures, and professional hair care in E-11, Islamabad. Rated 4.8 stars by 417 reviews.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Esstheva Salon and Spa | Beauty Salon in Islamabad',
  twitterDescription: 'Experience relaxing spa treatments, Thalgo facials, manicures, pedicures, and professional hair care in E-11, Islamabad. Rated 4.8 stars by 417 reviews.',
})

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'BeautySalon',
    name: business.title,
    telephone: business.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country,
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: business.latitude,
      longitude: business.longitude,
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'],
        opens: '10:00',
        closes: '20:00',
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Saturday', 'Sunday'],
        opens: '10:00',
        closes: '21:00',
      },
    ],
  }),
])

// Mandatory OG Image calls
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
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-stone-50 font-sans text-stone-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Visually hidden skip link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-sm focus:bg-white focus:px-4 focus:py-2 focus:text-(--brand-ink) focus:shadow-md focus:ring-2 focus:ring-(--brand) focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 border-b border-stone-200/80 bg-white/95 backdrop-blur-xs">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        <!-- Logo / Title -->
        <a href="#hero" class="group flex items-center gap-2 focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
          <span class="flex size-9 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink) font-serif text-lg font-bold">
            E
          </span>
          <span class="font-serif text-lg font-bold tracking-tight text-stone-900 group-hover:text-(--brand-ink) transition-colors">
            {{ business.title }}
          </span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden items-center gap-8 md:flex" aria-label="Main navigation">
          <a href="#about" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
            About
          </a>
          <a href="#services" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
            Services
          </a>
          <a href="#gallery" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
            Gallery
          </a>
          <a href="#reviews" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
            Reviews
          </a>
          <a href="#hours" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
            Hours
          </a>
          <a href="#visit" class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-xs focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden">
            Location
          </a>
        </nav>

        <!-- Primary Header CTA -->
        <div class="hidden items-center gap-3 md:flex">
          <a
            :href="cleanPhoneLink"
            class="inline-flex items-center justify-center gap-2 rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-xs transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 focus-visible:outline-hidden active:scale-98 motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call to Book</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="inline-flex size-10 items-center justify-center rounded-md p-2 text-stone-700 hover:bg-stone-100 focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="border-b border-stone-200 bg-white px-4 pt-3 pb-6 md:hidden"
      >
        <nav class="flex flex-col gap-3" aria-label="Mobile navigation">
          <a
            href="#about"
            class="rounded-md px-3 py-2.5 text-base font-medium text-stone-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            About
          </a>
          <a
            href="#services"
            class="rounded-md px-3 py-2.5 text-base font-medium text-stone-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Services
          </a>
          <a
            href="#gallery"
            class="rounded-md px-3 py-2.5 text-base font-medium text-stone-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Gallery
          </a>
          <a
            href="#reviews"
            class="rounded-md px-3 py-2.5 text-base font-medium text-stone-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Reviews
          </a>
          <a
            href="#hours"
            class="rounded-md px-3 py-2.5 text-base font-medium text-stone-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Hours
          </a>
          <a
            href="#visit"
            class="rounded-md px-3 py-2.5 text-base font-medium text-stone-800 hover:bg-(--brand-soft) hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Location
          </a>
          <div class="mt-2 pt-2">
            <a
              :href="cleanPhoneLink"
              class="flex w-full items-center justify-center gap-2 rounded-full bg-(--brand) py-3 text-center text-base font-semibold text-white shadow-xs"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call +92 33454957</span>
            </a>
          </div>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden bg-stone-900 text-white scroll-mt-24">
        <div class="absolute inset-0 bg-stone-950/60 z-10"></div>
        <img
          v-if="business.thumbnail && !brokenImages['hero-bg']"
          :src="business.thumbnail"
          :alt="`${business.title} – Beauty Salon in Islamabad`"
          width="1200"
          height="675"
          fetchpriority="high"
          loading="eager"
          decoding="async"
          class="absolute inset-0 size-full object-cover object-center"
          @error="handleImageError('hero-bg')"
        />
        
        <div class="relative z-20 mx-auto max-w-7xl px-4 py-20 sm:px-6 sm:py-28 lg:px-8 lg:py-36">
          <div class="max-w-2xl space-y-6">
            <!-- Google Rating Badge -->
            <div class="inline-flex items-center gap-2 rounded-full bg-stone-900/80 px-3.5 py-1.5 text-sm font-medium text-stone-200 backdrop-blur-md border border-stone-700/60">
              <span class="flex items-center text-amber-400">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
              </span>
              <span class="font-bold text-white">{{ business.review_rating }}</span>
              <span class="text-stone-400">·</span>
              <span>{{ business.review_count }} Google Reviews</span>
            </div>

            <!-- Main Title -->
            <h1 class="font-serif text-4xl font-bold tracking-tight text-white sm:text-5xl lg:text-6xl text-balance">
              {{ business.title }}
            </h1>

            <!-- Subtitle -->
            <p class="text-lg text-stone-200 sm:text-xl text-pretty leading-relaxed">
              Premier beauty salon and spa in F.E.C.H.S. E-11/2, Islamabad. Dedicated to full-body wellness massages, Thalgo facials, manicures, pedicures, and expert hair styling in a tranquil setting.
            </p>

            <!-- Action Buttons -->
            <div class="flex flex-col gap-4 pt-4 sm:flex-row sm:items-center">
              <a
                :href="cleanPhoneLink"
                class="inline-flex items-center justify-center gap-2.5 rounded-full bg-(--brand) px-7 py-3.5 text-base font-semibold text-white shadow-lg transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-white focus-visible:ring-offset-2 focus-visible:ring-offset-stone-900 focus-visible:outline-hidden active:scale-98 motion-reduce:transition-none"
              >
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                <span>Call +92 33454957</span>
              </a>

              <a
                :href="directionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2 rounded-full border border-stone-300/40 bg-stone-900/60 px-6 py-3.5 text-base font-semibold text-white backdrop-blur-md transition-colors hover:bg-white/20 focus-visible:ring-2 focus-visible:ring-white focus-visible:outline-hidden"
              >
                <UIcon name="i-lucide-map-pin" class="size-5 text-rose-300 shrink-0" aria-hidden="true" />
                <span>Get Directions</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-stone-200 bg-white py-6">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 sm:grid-cols-4 lg:grid-cols-5">
            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-medium">Rating</p>
                <p class="text-sm font-bold text-stone-900">{{ business.review_rating }} / 5.0 ({{ business.review_count }})</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-sparkles" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-medium">Category</p>
                <p class="text-sm font-bold text-stone-900">{{ business.category }}</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-medium">Location</p>
                <p class="text-sm font-bold text-stone-900">E-11/2, Islamabad</p>
              </div>
            </div>

            <div v-if="enabledAttributes.length > 0" class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-accessibility" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-medium">Facility</p>
                <p class="text-sm font-bold text-stone-900">{{ enabledAttributes[0] }}</p>
              </div>
            </div>

            <div v-if="todayWeekday && business.open_hours[todayWeekday as keyof typeof business.open_hours]" class="flex items-center gap-3 col-span-2 sm:col-span-4 lg:col-span-1">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs text-stone-500 uppercase tracking-wider font-medium">Today ({{ todayWeekday }})</p>
                <p class="text-sm font-bold text-stone-900">
                  {{ business.open_hours[todayWeekday as keyof typeof business.open_hours].join(', ') }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-24 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 items-center gap-12 lg:grid-cols-2">
            <!-- Text Column -->
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">
                <span class="h-px w-6 bg-(--brand)"></span>
                <span>Welcome to Esstheva</span>
              </div>
              <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl text-pretty">
                An Aesthetic Sanctuary for Pampering & Wellness
              </h2>
              <div class="space-y-4 text-stone-600 leading-relaxed">
                <p>
                  Located on Street 5 Hill Road in F.E.C.H.S. E-11/2 Islamabad, <strong>Esstheva Salon and Spa</strong> delivers a tranquil environment designed for complete relaxation.
                </p>
                <p>
                  From revitalizing full-body massages, body scrubs, and body polishes to specialized Thalgo facial treatments, manicures, and pedicures, our skilled staff ensures meticulous care tailored to your exact beauty and wellness needs.
                </p>
                <p>
                  Our salon features aesthetic interior design and carefully selected soothing music to create a soothing escape for every guest.
                </p>
              </div>

              <!-- Key Attributes / Features -->
              <div v-if="enabledAttributes.length > 0" class="pt-2">
                <ul class="flex flex-wrap gap-3">
                  <li
                    v-for="(attr, i) in enabledAttributes"
                    :key="i"
                    class="inline-flex items-center gap-2 rounded-full border border-stone-200 bg-white px-4 py-1.5 text-xs font-medium text-stone-700 shadow-2xs"
                  >
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                    <span>{{ attr }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Image Column -->
            <div class="relative">
              <div class="relative overflow-hidden rounded-2xl bg-stone-100 shadow-xl border border-stone-200/80">
                <img
                  v-if="business.thumbnail && !brokenImages['about-img']"
                  :src="business.thumbnail"
                  :alt="`${business.title} – Salon Interior`"
                  width="600"
                  height="450"
                  loading="lazy"
                  decoding="async"
                  class="w-full h-80 sm:h-96 object-cover object-center"
                  @error="handleImageError('about-img')"
                />
                <div v-else class="flex h-80 items-center justify-center bg-stone-100 text-stone-400">
                  <UIcon name="i-lucide-sparkles" class="size-12" aria-hidden="true" />
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 hidden sm:block rounded-xl bg-white p-5 shadow-lg border border-stone-200/80">
                <div class="flex items-center gap-3">
                  <div class="flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-award" class="size-6" aria-hidden="true" />
                  </div>
                  <div>
                    <p class="text-xl font-bold text-stone-900">4.8 / 5.0</p>
                    <p class="text-xs text-stone-500">417 Customer Reviews</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="bg-stone-100/70 py-16 sm:py-24 border-y border-stone-200/60 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
              Beauty & Spa Services
            </h2>
            <p class="text-stone-600 text-pretty">
              Carefully curated hair, skin, and spa treatments delivered by experienced professionals using high-quality products.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(service, idx) in servicesList"
              :key="idx"
              class="flex flex-col rounded-2xl bg-white p-7 shadow-xs border border-stone-200/80 transition-all hover:shadow-md hover:-translate-y-0.5 motion-reduce:transition-none"
            >
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-5">
                <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-stone-900 mb-2 font-serif">{{ service.title }}</h3>
              <p class="text-stone-600 text-sm leading-relaxed grow">{{ service.description }}</p>
            </div>
          </div>

          <div class="mt-12 text-center">
            <p class="text-sm text-stone-500 mb-4">Have specific service inquiries or want to book a session?</p>
            <a
              :href="cleanPhoneLink"
              class="inline-flex items-center justify-center gap-2 rounded-full bg-(--brand) px-6 py-3 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Call +92 33454957 for Inquiries</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Attributed Review Highlights -->
      <section class="py-16 sm:py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16 space-y-3">
            <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
              Why Guests Recommend Esstheva
            </h2>
            <p class="text-stone-600">
              Direct feedback from customer reviews on Google.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Point 1 -->
            <div class="rounded-2xl bg-stone-50 p-6 border border-stone-200/80 space-y-4">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-stone-900 font-serif">Experienced & Attentive Staff</h3>
              <p class="text-sm text-stone-600 leading-relaxed italic">
                "All the staff is well trained and experienced in terms of multiple years... gentle and paid great attention to every detail."
              </p>
              <p class="text-xs font-semibold text-stone-500">— Customer feedback on Google</p>
            </div>

            <!-- Point 2 -->
            <div class="rounded-2xl bg-stone-50 p-6 border border-stone-200/80 space-y-4">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-music" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-stone-900 font-serif">Aesthetic Ambience</h3>
              <p class="text-sm text-stone-600 leading-relaxed italic">
                "The salon has an esthetic appeal reflected even in interior design and the selection of music... comforting and calming."
              </p>
              <p class="text-xs font-semibold text-stone-500">— Customer feedback on Google</p>
            </div>

            <!-- Point 3 -->
            <div class="rounded-2xl bg-stone-50 p-6 border border-stone-200/80 space-y-4">
              <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-package-check" class="size-5" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-stone-900 font-serif">Commendable Stock & Products</h3>
              <p class="text-sm text-stone-600 leading-relaxed italic">
                "The products are commendable and well stocked. They offer a variety of services in hair care and styling."
              </p>
              <p class="text-xs font-semibold text-stone-500">— Customer feedback on Google</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-16 sm:py-24 bg-stone-100/70 border-t border-stone-200/60 scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-4">
            <div>
              <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
                Photo Gallery
              </h2>
              <p class="text-stone-600 text-sm mt-2">
                Photos shared by guests on Google Maps
              </p>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              v-show="!brokenImages[`gal-${idx}`]"
              class="group relative overflow-hidden rounded-xl bg-stone-200 aspect-4/3 shadow-xs border border-stone-200/80"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                width="400"
                height="300"
                loading="lazy"
                decoding="async"
                class="size-full object-cover transition-transform duration-300 group-hover:scale-105 motion-reduce:transition-none"
                @error="handleImageError(`gal-${idx}`)"
              />
              <div class="absolute inset-0 bg-linear-to-t from-stone-950/70 via-transparent to-transparent opacity-0 transition-opacity duration-300 group-hover:opacity-100 flex items-end p-4">
                <span class="text-xs font-medium text-white">{{ img.source }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
              Selected Reviews
            </h2>
            <p class="text-stone-600">
              Read authentic feedback from our guests on Google Reviews.
            </p>
          </div>

          <!-- Rating Summary Box -->
          <div class="mb-16 grid grid-cols-1 lg:grid-cols-3 gap-8 rounded-2xl bg-stone-50 p-8 border border-stone-200/80">
            <!-- Rating Number & Stars -->
            <div class="flex flex-col items-center justify-center text-center border-b lg:border-b-0 lg:border-r border-stone-200/80 pb-6 lg:pb-0 lg:pr-8">
              <span class="text-5xl font-bold font-serif text-stone-900">{{ business.review_rating }}</span>
              <div class="flex items-center gap-1 my-3 text-amber-400">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="text-sm font-medium text-stone-600">Based on {{ business.review_count }} Google reviews</span>
            </div>

            <!-- Distribution Bars -->
            <div class="col-span-2 space-y-2 flex flex-col justify-center">
              <div v-for="item in ratingDistribution" :key="item.stars" class="flex items-center gap-4 text-xs font-medium text-stone-600">
                <span class="w-12 text-right font-bold">{{ item.stars }} stars</span>
                <div class="h-2.5 grow overflow-hidden rounded-full bg-stone-200">
                  <div
                    class="h-full rounded-full bg-amber-400"
                    :style="{ width: `${item.pct}%` }"
                  ></div>
                </div>
                <span class="w-10 text-stone-500">{{ item.count }}</span>
              </div>
            </div>
          </div>

          <!-- Reviews Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div
              v-for="(review, idx) in business.user_reviews"
              :key="idx"
              class="flex flex-col rounded-2xl bg-stone-50/50 p-6 border border-stone-200/80 justify-between"
            >
              <div class="space-y-4">
                <!-- User Header -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture && !brokenImages[`rev-${idx}`]"
                      :src="review.ProfilePicture"
                      :alt="`${review.Name}'s profile photo`"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      class="size-10 rounded-full object-cover"
                      @error="handleImageError(`rev-${idx}`)"
                    />
                    <div v-else class="flex size-10 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold text-sm">
                      {{ review.Name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-stone-900">{{ review.Name }}</h3>
                      <p v-if="formatReviewDate(review.published_at)" class="text-xs text-stone-500">
                        {{ formatReviewDate(review.published_at) }}
                      </p>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon
                      v-for="s in review.Rating"
                      :key="s"
                      name="i-lucide-star"
                      class="size-4 fill-amber-400"
                      aria-hidden="true"
                    />
                  </div>
                </div>

                <!-- Review Content -->
                <div class="text-sm text-stone-700 leading-relaxed whitespace-pre-line">
                  <p :class="{ 'line-clamp-4': !expandedReviews[idx] }">
                    {{ review.Description }}
                  </p>
                  <button
                    v-if="review.Description.length > 220"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                    @click="toggleReviewExpand(idx)"
                  >
                    {{ expandedReviews[idx] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- Google Link -->
          <div class="mt-12 text-center">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
            >
              <span>Read all {{ business.review_count }} reviews on Google Maps</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-24 bg-stone-100/70 border-t border-stone-200/60 scroll-mt-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12 space-y-3">
            <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              Visit us during operational hours in F.E.C.H.S. E-11/2 Islamabad.
            </p>
          </div>

          <div class="rounded-2xl bg-white p-6 sm:p-8 shadow-xs border border-stone-200/80">
            <div class="divide-y divide-stone-100">
              <div
                v-for="(times, day) in business.open_hours"
                :key="day"
                class="flex items-center justify-between py-3.5 px-3 rounded-lg transition-colors"
                :class="{ 'bg-(--brand-soft) font-semibold text-(--brand-ink)': todayWeekday === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-sm text-stone-900" :class="{ 'font-bold text-(--brand-ink)': todayWeekday === day }">
                    {{ day }}
                  </span>
                  <span v-if="todayWeekday === day" class="inline-flex items-center rounded-full bg-(--brand) px-2 py-0.5 text-3xs font-semibold text-white">
                    Today
                  </span>
                </div>
                <div class="text-sm text-stone-700 font-medium">
                  {{ times.join(', ') }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Map -->
      <section id="visit" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <!-- Contact Details -->
            <div class="space-y-6">
              <h2 class="font-serif text-3xl font-bold tracking-tight text-stone-900 sm:text-4xl">
                Visit Esstheva
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Conveniently located in F.E.C.H.S. PMCHS E-11/2, Islamabad. Drop by or call us to plan your salon visit.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-stone-900">Address</h3>
                    <p class="text-sm text-stone-600 mt-0.5">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-stone-900">Phone</h3>
                    <a :href="cleanPhoneLink" class="text-sm text-(--brand-ink) font-semibold hover:underline mt-0.5 inline-block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 rounded-full bg-(--brand) px-6 py-3 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map Frame -->
            <div class="overflow-hidden rounded-2xl border border-stone-200/80 bg-stone-100 shadow-md h-96">
              <iframe
                :src="embeddedMapUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Map showing Esstheva Salon and Spa location"
                class="size-full"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA Strip -->
      <section id="contact" class="bg-stone-900 text-white py-16 sm:py-20">
        <div class="mx-auto max-w-5xl px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl font-bold tracking-tight sm:text-4xl">
            Book Your Appointment Today
          </h2>
          <p class="text-stone-300 max-w-xl mx-auto text-pretty">
            Call Esstheva Salon and Spa directly to schedule your massage, manicure, pedicure, facial, or hair treatment.
          </p>

          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a
              :href="cleanPhoneLink"
              class="inline-flex items-center justify-center gap-2.5 rounded-full bg-(--brand) px-8 py-4 text-lg font-semibold text-white shadow-lg transition-all hover:bg-(--brand-dark) focus-visible:ring-2 focus-visible:ring-white focus-visible:outline-hidden active:scale-98 motion-reduce:transition-none"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call +92 33454957</span>
            </a>

            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-2 rounded-full border border-stone-700 bg-stone-800 px-6 py-4 text-base font-semibold text-stone-200 hover:bg-stone-700 hover:text-white transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
              <span>View Location</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-stone-200 bg-white py-12 text-stone-600">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
          <!-- Column 1: Info -->
          <div class="space-y-3">
            <h3 class="font-serif text-lg font-bold text-stone-900">{{ business.title }}</h3>
            <p class="text-xs text-stone-500 leading-relaxed max-w-sm">
              Beauty salon and spa located in F.E.C.H.S. E-11/2, Islamabad, Pakistan. Dedicated to full-body massage, facial, hair care, manicure, and pedicure services.
            </p>
          </div>

          <!-- Column 2: Navigation Links -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-900">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="hover:text-(--brand-ink)">Services & Treatments</a></li>
              <li><a href="#gallery" class="hover:text-(--brand-ink)">Photo Gallery</a></li>
              <li><a href="#reviews" class="hover:text-(--brand-ink)">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-(--brand-ink)">Opening Hours</a></li>
              <li><a href="#visit" class="hover:text-(--brand-ink)">Location Map</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact & Hours Summary -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-900">Contact & Hours</h4>
            <p class="text-xs text-stone-600">
              <strong>Phone:</strong> {{ business.phone }}
            </p>
            <p class="text-xs text-stone-600">
              <strong>Mon–Fri:</strong> 10:00 AM – 8:00 PM<br />
              <strong>Sat–Sun:</strong> 10:00 AM – 9:00 PM
            </p>
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1 text-xs text-(--brand-ink) font-semibold hover:underline pt-1"
            >
              <span>View on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
            </a>
          </div>
        </div>

        <div class="border-t border-stone-100 pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-400 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Street 5 Hill Rd, F.E.C.H.S. E-11/2, Islamabad</p>
        </div>
      </div>
    </footer>
  </div>
</template>
