<script setup lang="ts">
import { computed, ref } from 'vue'

/**
 * Business Data Source
 */
const business = {
  title: "Esstheva Salon and Spa",
  category: "Beauty salon",
  description: "Esstheva Salon and Spa is Islamabad's premier destination for luxury beauty and wellness. Offering a curated selection of hair styling, advanced skincare, and therapeutic spa treatments, we combine professional expertise with an aesthetic sanctuary designed for your ultimate relaxation.",
  address: "Street 5 Hill Rd, F.E.C.H.S. E-11/2, Islamabad, Pakistan",
  phone: "+92 33454957",
  review_rating: 4.8,
  review_count: 417,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe_W3mNRcufsyW1VD5LahPnv7YW8TaAHyj7x_HEEHmzh7RRcmjDMo2uYJBiLh_GYX6DSOkfAd35tETs2JepwDhCIDgZroyKIPdgBn25nDSOr-6pObEzMUTcGEDRynexPYTIJtPK=w1200-h800-k-no",
  open_hours: {
    "Monday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"],
    "Thursday": ["10 AM–8 PM"],
    "Friday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["10 AM–9 PM"]
  },
  location: {
    lat: 33.6982599,
    lng: 72.9675982
  },
  reviews: [
    {
      name: "The Observer",
      rating: 5,
      text: "I had a great experience at the salon. They truly deliver what their name promises! I had a long satisfying session of full body massage, polish, scrub; plus, Thalgo mani, pedi n facial. All the staff is well trained and experienced. The products are commendable and well stocked.",
      when: "6 months ago"
    },
    {
      name: "AMJID ali",
      rating: 5,
      text: "I’m extremely satisfied with Mahnoor’s eyebrow service! She did my eyebrows so beautifully and perfectly according to my face shape. Natural and exactly what I wanted. Cooperative, friendly, and professional.",
      when: "3 months ago"
    },
    {
      name: "Khizra Waheed",
      rating: 5,
      text: "Wonderful experience! I got my pedicure done by Mubeen, and she was absolutely amazing. Professional, gentle, and paid great attention to every detail. The feet felt incredibly fresh, clean, and soft afterward.",
      when: "3 months ago"
    }
  ],
  services: [
    { name: "Hair Styling", description: "Professional haircuts, coloring, and expert blow-dry services.", icon: "i-lucide-scissors" },
    { name: "Spa & Wellness", description: "Therapeutic body massages, scrubs, and relaxing body polishes.", icon: "i-lucide-sparkles" },
    { name: "Skincare", description: "Advanced facials including Thalgo treatments for radiant skin.", icon: "i-lucide-flower-2" },
    { name: "Nail Care", description: "Luxury Manicures and Pedicures for healthy, beautiful nails.", icon: "i-lucide-hand" },
    { name: "Grooming", description: "Expert eyebrow shaping, waxing, and makeup for any occasion.", icon: "i-lucide-user" }
  ],
  images: [
    "https://lh3.googleusercontent.com/grass-cs/AABkmLc3KvD1P9NNqEJ21FPaXr1010BF9DAmUyFU7Uu7R2qVnsLTI1yQnbFxj4jN2i-qt_D3hC_509yzUeXaKLaDJub-g_q3M5zSC5CGtJooel6qGNg8WqJ1c23gsimUYmZuDpNHKSiPjbs87Yg=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLe77bVLwhyshr4JeYcjHvCBz6PlQw1nsmMNheBzrbyoqvNAm9S19-SNRhtFKcYqrd4WNr59ecDT16y1bFq44aiwhaQ5WRd-jrzKDqZbjEPZB2QF1-Vje1fjT6STWvNemKXz5suB0O1XVwgd=k-no",
    "https://lh3.googleusercontent.com/grass-cs/AABkmLdrWiqX_xDwyhzdiTecge4Kguf2Qnc7ZaQEcomDsOCqw21Hfmhtkj-20RwNP0Y9TNWLlV1RkioSJhRhMoxg36VmZq9fHnUDlgzTHXYjMatCKLGyyKhQ-t63GX2CpPxrLY8CvKQorDmpbJ0=k-no"
  ]
}

/**
 * SEO Implementation
 */
useSeoMeta({
  title: `${business.title} | Luxury Beauty & Spa in Islamabad`,
  description: business.description,
  ogTitle: `${business.title} - Beauty Salon & Spa`,
  ogDescription: business.description,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image'
})

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

/**
 * Mobile Navigation State
 */
const isMenuOpen = ref(false)

/**
 * Computed Formatting
 */
const mapUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.location.lat},${business.location.lng}`)

const today = new Date().toLocaleDateString('en-US', { weekday: 'long' })
const sortedHours = computed(() => {
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return days.map(day => ({
    day,
    hours: business.open_hours[day as keyof typeof business.open_hours] || ['Closed'],
    isToday: day === today
  }))
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900 selection:bg-rose-100 selection:text-rose-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/80 backdrop-blur-md">
      <nav class="mx-auto flex h-20 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-gray-900 sm:text-2xl">
            <span class="text-rose-600">Esstheva</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex md:items-center md:gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 transition-colors hover:text-rose-600">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 transition-colors hover:text-rose-600">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 transition-colors hover:text-rose-600">Reviews</a>
          <a href="#location" class="text-sm font-medium text-gray-600 transition-colors hover:text-rose-600">Contact</a>
          <UButton
            :to="`tel:${business.phone}`"
            color="rose"
            size="lg"
            class="rounded-full shadow-md transition-transform active:scale-95"
          >
            Call to Book
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="flex md:hidden">
          <UButton
            color="gray"
            variant="ghost"
            icon="i-lucide-menu"
            @click="isMenuOpen = !isMenuOpen"
          />
        </div>
      </nav>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="absolute inset-x-0 top-20 border-b border-gray-100 bg-white p-6 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a href="#about" @click="isMenuOpen = false" class="text-lg font-medium text-gray-900">About</a>
            <a href="#services" @click="isMenuOpen = false" class="text-lg font-medium text-gray-900">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="text-lg font-medium text-gray-900">Reviews</a>
            <a href="#location" @click="isMenuOpen = false" class="text-lg font-medium text-gray-900">Contact</a>
            <UButton
              :to="`tel:${business.phone}`"
              color="rose"
              size="xl"
              block
              class="rounded-full"
            >
              Book Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 space-y-8">
              <div class="inline-flex items-center gap-2 rounded-full bg-rose-50 px-3 py-1 text-sm font-medium text-rose-600">
                <UIcon name="i-lucide-star" class="h-4 w-4" />
                <span>{{ business.review_rating }} Rating ({{ business.review_count }} Reviews)</span>
              </div>
              
              <h1 class="text-5xl font-extrabold tracking-tight text-gray-900 sm:text-6xl xl:text-7xl">
                Elevate Your <br />
                <span class="text-rose-600">Natural Beauty</span>
              </h1>
              
              <p class="max-w-xl text-lg leading-relaxed text-gray-600 sm:text-xl">
                {{ business.description }}
              </p>

              <div class="flex flex-col gap-4 sm:flex-row">
                <UButton
                  :to="`tel:${business.phone}`"
                  color="rose"
                  size="xl"
                  class="rounded-full px-8 py-4 text-lg font-semibold shadow-lg shadow-rose-200"
                >
                  Book Appointment
                </UButton>
                <UButton
                  to="#services"
                  color="gray"
                  variant="ghost"
                  size="xl"
                  class="rounded-full px-8 py-4 text-lg font-semibold"
                >
                  View Services
                </UButton>
              </div>
            </div>

            <div class="relative lg:h-[600px]">
              <div class="absolute -top-12 -right-12 h-64 w-64 rounded-full bg-rose-50 mix-blend-multiply blur-3xl lg:h-96 lg:w-96"></div>
              <div class="relative h-full overflow-hidden rounded-[2rem] bg-gray-100 shadow-2xl">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="h-full w-full object-cover transition-transform duration-700 hover:scale-105"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust Highlights -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">4.8</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">400+</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Happy Clients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">100%</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Authentic Products</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">Islamabad</p>
              <p class="text-sm font-medium text-gray-500 uppercase tracking-wider">Premier Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-16 lg:grid-cols-2">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <img :src="business.images[0]" alt="Salon Interior" class="h-64 w-full rounded-2xl object-cover shadow-lg" />
                <img :src="business.images[1]" alt="Spa Service" class="mt-8 h-64 w-full rounded-2xl object-cover shadow-lg" />
              </div>
            </div>
            <div class="order-1 space-y-6 lg:order-2">
              <h2 class="text-3xl font-bold text-gray-900 sm:text-4xl">Aesthetic Appeal Meets Professional Excellence</h2>
              <p class="text-lg text-gray-600">
                At {{ business.title }}, we believe that beauty is a reflection of your inner wellbeing. Our salon is more than just a place for services—it's an aesthetic sanctuary. From the moment you walk in, the curated interior design and calming atmosphere prepare you for a transformative experience.
              </p>
              <ul class="space-y-4">
                <li class="flex items-start gap-3">
                  <div class="flex h-6 w-6 shrink-0 items-center justify-center rounded-full bg-rose-100 text-rose-600">
                    <UIcon name="i-lucide-check" class="h-4 w-4" />
                  </div>
                  <span class="text-gray-700">Highly trained staff with years of international experience.</span>
                </li>
                <li class="flex items-start gap-3">
                  <div class="flex h-6 w-6 shrink-0 items-center justify-center rounded-full bg-rose-100 text-rose-600">
                    <UIcon name="i-lucide-check" class="h-4 w-4" />
                  </div>
                  <span class="text-gray-700">Premium skincare products including Thalgo and luxury hair care.</span>
                </li>
                <li class="flex items-start gap-3">
                  <div class="flex h-6 w-6 shrink-0 items-center justify-center rounded-full bg-rose-100 text-rose-600">
                    <UIcon name="i-lucide-check" class="h-4 w-4" />
                  </div>
                  <span class="text-gray-700">Impeccable hygiene standards and relaxing ambience.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="bg-gray-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="text-3xl font-bold text-gray-900 sm:text-4xl">Our Signature Offerings</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-gray-600">
              Meticulously crafted services to rejuvenate your body and soul.
            </p>
          </div>
          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in business.services" :key="service.name" class="group relative rounded-3xl bg-white p-8 shadow-sm transition-all hover:-translate-y-1 hover:shadow-xl">
              <div class="mb-6 inline-flex h-12 w-12 items-center justify-center rounded-2xl bg-rose-50 text-rose-600 transition-colors group-hover:bg-rose-600 group-hover:text-white">
                <UIcon :name="service.icon" class="h-6 w-6" />
              </div>
              <h3 class="mb-3 text-xl font-bold text-gray-900">{{ service.name }}</h3>
              <p class="text-gray-600">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 flex flex-col items-end justify-between gap-4 sm:flex-row sm:items-center">
            <h2 class="text-3xl font-bold text-gray-900">Salon Experience</h2>
            <UButton variant="ghost" color="gray" icon="i-lucide-arrow-right" class="font-semibold">Follow us on Instagram</UButton>
          </div>
          <div class="grid grid-cols-2 gap-4 md:grid-cols-3">
            <div class="col-span-2 row-span-2 overflow-hidden rounded-[2rem]">
              <img :src="business.thumbnail" class="h-full w-full object-cover transition-transform duration-500 hover:scale-105" alt="Main Salon" />
            </div>
            <div v-for="(img, idx) in business.images" :key="idx" class="overflow-hidden rounded-3xl">
              <img :src="img" class="h-64 w-full object-cover transition-transform duration-500 hover:scale-105" :alt="`Gallery Image ${idx + 1}`" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="bg-gray-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 flex flex-col items-center justify-between gap-8 md:flex-row">
            <div class="text-center md:text-left">
              <h2 class="text-3xl font-bold sm:text-4xl">Voices of Satisfaction</h2>
              <p class="mt-4 text-lg text-gray-400">Read what our clients have to say about their experience.</p>
            </div>
            <div class="flex items-center gap-4 rounded-2xl bg-white/5 p-6 backdrop-blur">
              <div class="text-center">
                <p class="text-4xl font-bold text-rose-500">4.8</p>
                <div class="flex justify-center gap-1 text-yellow-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="h-4 w-4 fill-current" />
                </div>
              </div>
              <div class="h-12 w-px bg-white/10"></div>
              <div>
                <p class="text-sm font-medium text-gray-400 uppercase tracking-widest">Global Reviews</p>
                <p class="text-xl font-bold">{{ business.review_count }} Verified</p>
              </div>
            </div>
          </div>

          <div class="grid gap-8 md:grid-cols-3">
            <div v-for="review in business.reviews" :key="review.name" class="flex flex-col rounded-[2rem] bg-white/5 p-8 backdrop-blur-sm transition-colors hover:bg-white/10">
              <div class="mb-6 flex items-center gap-3">
                <div class="flex h-10 w-10 items-center justify-center rounded-full bg-rose-500 text-sm font-bold">
                  {{ review.name.charAt(0) }}
                </div>
                <div>
                  <p class="font-bold">{{ review.name }}</p>
                  <p class="text-xs text-gray-400">{{ review.when }}</p>
                </div>
              </div>
              <div class="mb-4 flex text-yellow-400">
                <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="h-4 w-4 fill-current" />
              </div>
              <p class="flex-grow text-gray-300 italic leading-relaxed">"{{ review.text }}"</p>
              <div class="mt-6 flex items-center gap-2 text-xs font-bold text-gray-500 uppercase tracking-tighter">
                <UIcon name="i-lucide-check-circle" class="h-4 w-4 text-green-500" />
                Verified Customer
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <!-- Details -->
            <div class="space-y-12">
              <div>
                <h2 class="text-3xl font-bold text-gray-900 sm:text-4xl">Visit Our Sanctuary</h2>
                <p class="mt-4 text-lg text-gray-600">We are conveniently located in the heart of Islamabad's E-11 sector.</p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-gray-50 text-rose-600">
                    <UIcon name="i-lucide-map-pin" class="h-6 w-6" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900 uppercase tracking-widest text-xs mb-1">Address</p>
                    <p class="text-lg text-gray-600">{{ business.address }}</p>
                    <UButton
                      :to="mapUrl"
                      target="_blank"
                      variant="link"
                      color="rose"
                      class="px-0 py-2 font-bold"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-gray-50 text-rose-600">
                    <UIcon name="i-lucide-phone" class="h-6 w-6" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900 uppercase tracking-widest text-xs mb-1">Contact</p>
                    <a :href="`tel:${business.phone}`" class="text-2xl font-bold text-gray-900 hover:text-rose-600 transition-colors">
                      {{ business.phone }}
                    </a>
                    <p class="text-sm text-gray-500 mt-1">Book via phone or WhatsApp</p>
                  </div>
                </div>
              </div>

              <div class="rounded-3xl bg-gray-50 p-8">
                <h3 class="mb-6 flex items-center gap-2 text-xl font-bold text-gray-900">
                  <UIcon name="i-lucide-clock" class="text-rose-600" />
                  Opening Hours
                </h3>
                <div class="space-y-3">
                  <div v-for="item in sortedHours" :key="item.day" class="flex justify-between text-sm sm:text-base" :class="item.isToday ? 'font-bold text-rose-600' : 'text-gray-600'">
                    <span>{{ item.day }}</span>
                    <span>{{ item.hours[0] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Placeholder/Image -->
            <div class="relative overflow-hidden rounded-[2.5rem] bg-gray-100 shadow-inner group min-h-[400px]">
              <div class="absolute inset-0 flex items-center justify-center bg-rose-50/30">
                <div class="text-center p-8">
                  <div class="mx-auto mb-4 flex h-16 w-16 items-center justify-center rounded-full bg-white shadow-lg text-rose-600">
                    <UIcon name="i-lucide-map" class="h-8 w-8" />
                  </div>
                  <p class="text-gray-900 font-bold mb-4">View on Google Maps</p>
                  <UButton :to="mapUrl" target="_blank" color="rose" size="lg" class="rounded-full px-8">Open Map</UButton>
                </div>
              </div>
              <!-- In a real app, an <iframe> would go here -->
              <div class="absolute bottom-0 left-0 right-0 p-6 bg-gradient-to-t from-gray-900/60 to-transparent">
                <p class="text-white font-medium">Located in F.E.C.H.S. E-11/2</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="mx-auto max-w-7xl px-4 pb-24 sm:px-6 lg:px-8">
        <div class="relative overflow-hidden rounded-[3rem] bg-rose-600 px-6 py-20 text-center text-white sm:px-12">
          <div class="absolute -top-24 -left-24 h-64 w-64 rounded-full bg-rose-500/30 blur-3xl"></div>
          <div class="absolute -bottom-24 -right-24 h-64 w-64 rounded-full bg-rose-400/30 blur-3xl"></div>
          
          <div class="relative z-10 max-w-3xl mx-auto space-y-8">
            <h2 class="text-4xl font-bold sm:text-5xl">Ready for Your Transformation?</h2>
            <p class="text-xl text-rose-100">Book your appointment today and discover why we are Islamabad's most trusted sanctuary.</p>
            <div class="flex flex-col items-center justify-center gap-4 sm:flex-row">
              <UButton
                :to="`tel:${business.phone}`"
                size="xl"
                color="white"
                class="rounded-full px-12 py-4 text-lg font-bold text-rose-600 hover:bg-rose-50"
              >
                Call to Book Now
              </UButton>
              <a :href="mapUrl" target="_blank" class="text-lg font-semibold text-white underline underline-offset-8 transition-opacity hover:opacity-80">
                Get Directions
              </a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-gray-100 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 sm:grid-cols-2 lg:grid-cols-4">
          <div class="space-y-4">
            <p class="text-2xl font-bold text-gray-900">Esstheva</p>
            <p class="text-sm text-gray-500 leading-relaxed">
              Experience the pinnacle of beauty and wellness in Islamabad. Our professional team is dedicated to providing you with world-class services in an aesthetic and serene environment.
            </p>
          </div>
          <div>
            <p class="mb-4 text-sm font-bold uppercase tracking-widest text-gray-900">Quick Links</p>
            <ul class="space-y-2 text-sm text-gray-500">
              <li><a href="#about" class="hover:text-rose-600 transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-rose-600 transition-colors">Our Services</a></li>
              <li><a href="#reviews" class="hover:text-rose-600 transition-colors">Client Reviews</a></li>
              <li><a href="#location" class="hover:text-rose-600 transition-colors">Contact Us</a></li>
            </ul>
          </div>
          <div>
            <p class="mb-4 text-sm font-bold uppercase tracking-widest text-gray-900">Services</p>
            <ul class="space-y-2 text-sm text-gray-500">
              <li>Hair Styling & Cuts</li>
              <li>Body Massage & Polish</li>
              <li>Advanced Facials</li>
              <li>Manicure & Pedicure</li>
              <li>Grooming & Makeup</li>
            </ul>
          </div>
          <div>
            <p class="mb-4 text-sm font-bold uppercase tracking-widest text-gray-900">Newsletter</p>
            <p class="mb-4 text-xs text-gray-500">Get updates on our monthly specials and new treatments.</p>
            <div class="flex gap-2">
              <input type="email" placeholder="Email" class="w-full rounded-full border border-gray-200 bg-gray-50 px-4 py-2 text-sm focus:border-rose-600 focus:outline-none" />
              <UButton color="rose" size="sm" class="rounded-full">Join</UButton>
            </div>
          </div>
        </div>
        <div class="mt-12 flex flex-col items-center justify-between gap-4 border-t border-gray-100 pt-8 sm:flex-row">
          <p class="text-xs text-gray-400">© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <UIcon name="i-lucide-instagram" class="h-5 w-5 text-gray-400 hover:text-rose-600 cursor-pointer transition-colors" />
            <UIcon name="i-lucide-facebook" class="h-5 w-5 text-gray-400 hover:text-rose-600 cursor-pointer transition-colors" />
            <UIcon name="i-lucide-twitter" class="h-5 w-5 text-gray-400 hover:text-rose-600 cursor-pointer transition-colors" />
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #e2e8f0;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #cbd5e1;
}
</style>
