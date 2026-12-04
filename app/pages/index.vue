<script setup lang="ts">
/**
 * Business Data JSON - Source of Truth
 */
const business = {
  "longitude": 72.9675982,
  "latitude": 33.6982599,
  "title": "Esstheva Salon and Spa",
  "category": "Beauty salon",
  "categories": ["Beauty salon"],
  "address": "MXX9+829 Esstheva Salon and Spa, Street 5 Hill Rd, F.E.C.H.S. PMCHS E 11/2 E-11, Islamabad, 44230, Pakistan",
  "complete_address": {
    "borough": "F.E.C.H.S. PMCHS E 11/2 E-11",
    "street": "MXX9+829, Street 5 Hill Rd",
    "city": "Islamabad",
    "postal_code": "44230",
    "state": "",
    "country": "PK"
  },
  "phone": "+92 33454957",
  "review_count": 417,
  "review_rating": 4.8,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLe_W3mNRcufsyW1VD5LahPnv7YW8TaAHyj7x_HEEHmzh7RRcmjDMo2uYJBiLh_GYX6DSOkfAd35tETs2JepwDhCIDgZroyKIPdgBn25nDSOr-6pObEzMUTcGEDRynexPYTIJtPK=w427-h240-k-no",
  "open_hours": {
    "Monday": ["10 AM–8 PM"],
    "Tuesday": ["10 AM–8 PM"],
    "Wednesday": ["10 AM–8 PM"],
    "Thursday": ["10 AM–8 PM"],
    "Friday": ["10 AM–8 PM"],
    "Saturday": ["10 AM–9 PM"],
    "Sunday": ["10 AM–9 PM"]
  },
  "user_reviews": [
    {
      "Name": "The Observer",
      "Rating": 5,
      "Description": "I had a great experience at the salon. They truly deliver what their name promises! I had a long satisfying session of full body massage, polish, scrub; plus, Thalgo mani, pedi n facial. All the staff is well trained and experienced. The products are commendable and well stocked.",
      "When": "6 months ago",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc3KvD1P9NNqEJ21FPaXr1010BF9DAmUyFU7Uu7R2qVnsLTI1yQnbFxj4jN2i-qt_D3hC_509yzUeXaKLaDJub-g_q3M5zSC5CGtJooel6qGNg8WqJ1c23gsimUYmZuDpNHKSiPjbs87Yg=k-no"
      ]
    },
    {
      "Name": "AMJID ali",
      "Rating": 5,
      "Description": "I’m extremely satisfied with Mahnoor’s eyebrow service! She did my eyebrows so beautifully and perfectly according to my face shape. The final look was very neat and natural.",
      "When": "3 months ago"
    },
    {
      "Name": "Khizra Waheed",
      "Rating": 5,
      "Description": "I had a wonderful experience at Esstheva! I got my pedicure done by Mubeen, and she was absolutely amazing. She was professional, gentle, and paid great attention to every detail.",
      "When": "3 months ago"
    },
    {
      "Name": "Momina Abbasi",
      "Rating": 5,
      "Description": "Had my manicure and pedicure done by Mubeen Esha, and I’m honestly so happy with the results! She did an amazing job and was so neat, gentle, and professional.",
      "When": "2 months ago"
    },
    {
      "Name": "Robab Jutt",
      "Rating": 5,
      "Description": "I visited esstheva salon i got my eyebrows from mahnoor she did an amazing job. Amna did my waxing she's very professional. Hamad he did a very detailed haircut and gave me an amazing blow dry.",
      "When": "4 months ago"
    }
  ],
  "about": [
    {
      "name": "Accessibility",
      "options": [{ "name": "Wheelchair accessible restroom", "enabled": true }]
    }
  ],
  "link": "https://www.google.com/maps/place/Esstheva+Salon+and+Spa/data=!4m7!3m6!1s0x38dfbd9353d1432f:0xbc31f511c3138d55!8m2!3d33.6982599!4d72.9675982"
}

/**
 * SEO & Social Metadata
 */
useSeoMeta({
  title: `${business.title} | Premium Beauty Salon in Islamabad`,
  description: `Discover premium beauty care at ${business.title}. Specializing in hair styling, manicures, pedicures, facials, and relaxing spa treatments in Islamabad. Rated ${business.review_rating}/5 by ${business.review_count} clients.`,
  ogTitle: business.title,
  ogDescription: `The premier destination for beauty and wellness in Islamabad. High-quality services and professional care.`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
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
 * Derived Data & Logic
 */
const services = [
  { name: 'Hair Care & Styling', icon: 'i-lucide-scissors', description: 'Expert haircuts, blow dries, and creative styling for any occasion.' },
  { name: 'Massage & Spa', icon: 'i-lucide-sparkles', description: 'Satisfying full body massages, body polishes, and revitalizing scrubs.' },
  { name: 'Mani & Pedi', icon: 'i-lucide-flower-2', description: 'Professional manicure and pedicure services featuring premium Thalgo products.' },
  { name: 'Facial Treatments', icon: 'i-lucide-user', description: 'Relaxing and calming facials tailored to your specific skin needs.' },
  { name: 'Eyebrow Shaping', icon: 'i-lucide-eye', description: 'Perfectly shaped eyebrows that neat, natural, and suit your face shape.' },
  { name: 'Waxing Services', icon: 'i-lucide-zap', description: 'Professional and gentle waxing services provided by experienced staff.' }
]

const galleryImages = computed(() => {
  const imgs = []
  if (business.thumbnail) imgs.push(business.thumbnail)
  business.user_reviews.forEach(review => {
    if (review.Images && review.Images.length > 0) {
      imgs.push(...review.Images)
    }
  })
  return imgs.slice(0, 6)
})

const isMobileMenuOpen = ref(false)

const formatDay = (day: string) => {
  const today = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  return {
    name: day,
    isToday: day === today
  }
}

const mapUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-20 items-center">
          <!-- Logo -->
          <div class="flex-shrink-0 flex items-center gap-2">
            <div class="w-10 h-10 bg-rose-600 rounded-full flex items-center justify-center text-white">
              <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
          </div>

          <!-- Desktop Nav -->
          <div class="hidden md:flex space-x-8 items-center">
            <a href="#about" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#location" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">Location</a>
            <UButton
              :to="'tel:' + business.phone"
              color="rose"
              size="lg"
              class="rounded-full shadow-sm"
            >
              Call to Book
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <UButton
              icon="i-lucide-menu"
              color="gray"
              variant="ghost"
              @click="isMobileMenuOpen = !isMobileMenuOpen"
            />
          </div>
        </div>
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
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-2">
          <a href="#about" @click="isMobileMenuOpen = false" class="block px-3 py-2 text-base font-medium text-gray-600">About</a>
          <a href="#services" @click="isMobileMenuOpen = false" class="block px-3 py-2 text-base font-medium text-gray-600">Services</a>
          <a href="#reviews" @click="isMobileMenuOpen = false" class="block px-3 py-2 text-base font-medium text-gray-600">Reviews</a>
          <a href="#location" @click="isMobileMenuOpen = false" class="block px-3 py-2 text-base font-medium text-gray-600">Location</a>
          <div class="pt-4">
            <UButton
              block
              :to="'tel:' + business.phone"
              color="rose"
              size="lg"
              class="rounded-xl"
            >
              Call to Book
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-sm font-medium mb-6">
                <UIcon name="i-lucide-award" class="w-4 h-4" />
                <span>{{ business.category }} in {{ business.complete_address.city }}</span>
              </div>
              <h1 class="text-5xl lg:text-7xl font-extrabold text-gray-900 tracking-tight leading-[1.1] mb-6">
                Redefining Beauty <br />
                <span class="text-rose-600">& Wellness.</span>
              </h1>
              <p class="text-lg lg:text-xl text-gray-600 max-w-2xl mb-10 leading-relaxed">
                Experience world-class beauty services at {{ business.title }}. From precision haircuts to rejuvenating spa therapies, our expert team in Islamabad is dedicated to making your day extraordinary.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 mb-12">
                <UButton
                  :to="'tel:' + business.phone"
                  size="xl"
                  color="rose"
                  class="rounded-full px-8 py-4 shadow-lg shadow-rose-200"
                >
                  Book Appointment
                </UButton>
                <UButton
                  to="#services"
                  size="xl"
                  color="gray"
                  variant="ghost"
                  class="rounded-full px-8 py-4 group"
                >
                  Explore Services
                  <UIcon name="i-lucide-arrow-right" class="ml-2 w-5 h-5 group-hover:translate-x-1 transition-transform" />
                </UButton>
              </div>

              <!-- Ratings Highlight -->
              <div class="flex items-center gap-6 border-t border-gray-100 pt-8">
                <div class="flex flex-col">
                  <div class="flex items-center gap-1 text-rose-600 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                  </div>
                  <span class="text-sm font-semibold text-gray-900">{{ business.review_rating }} / 5 Rating</span>
                </div>
                <div class="h-10 w-px bg-gray-200"></div>
                <div class="flex flex-col">
                  <span class="text-2xl font-bold text-gray-900">{{ business.review_count }}+</span>
                  <span class="text-sm text-gray-500">Happy Clients</span>
                </div>
              </div>
            </div>

            <div class="hidden lg:block lg:col-span-5 relative">
              <div class="relative z-10 rounded-3xl overflow-hidden shadow-2xl rotate-2 hover:rotate-0 transition-transform duration-700">
                <img
                  :src="business.thumbnail"
                  :alt="business.title"
                  class="w-full h-[600px] object-cover"
                />
              </div>
              <!-- Decorative elements -->
              <div class="absolute -top-10 -right-10 w-64 h-64 bg-rose-100 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-pulse"></div>
              <div class="absolute -bottom-10 -left-10 w-64 h-64 bg-pink-100 rounded-full mix-blend-multiply filter blur-3xl opacity-70 animate-pulse delay-1000"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust Badges -->
      <section class="bg-gray-50 py-12 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 text-center">
          <p class="text-xs font-bold uppercase tracking-widest text-gray-400 mb-8">Professional Excellence</p>
          <div class="flex flex-wrap justify-center gap-8 md:gap-16 opacity-60">
            <div class="flex items-center gap-2 font-semibold grayscale">
              <UIcon name="i-lucide-shield-check" class="w-6 h-6" />
              <span>Safety First</span>
            </div>
            <div class="flex items-center gap-2 font-semibold grayscale">
              <UIcon name="i-lucide-gem" class="w-6 h-6" />
              <span>Premium Products</span>
            </div>
            <div class="flex items-center gap-2 font-semibold grayscale">
              <UIcon name="i-lucide-users" class="w-6 h-6" />
              <span>Expert Staff</span>
            </div>
            <div class="flex items-center gap-2 font-semibold grayscale">
              <UIcon name="i-lucide-clock" class="w-6 h-6" />
              <span>Client Focused</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-20 items-center">
            <div class="relative mb-12 lg:mb-0">
              <div class="grid grid-cols-2 gap-4">
                <img
                  v-if="galleryImages[1]"
                  :src="galleryImages[1]"
                  class="rounded-2xl h-64 w-full object-cover shadow-lg mt-8"
                  alt="Service Detail"
                />
                <img
                  v-if="galleryImages[0]"
                  :src="galleryImages[0]"
                  class="rounded-2xl h-80 w-full object-cover shadow-xl"
                  alt="Salon Ambiance"
                />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-2xl shadow-xl border border-gray-100 hidden sm:block">
                <div class="text-rose-600 font-bold text-lg mb-1 italic">"They truly deliver what their name promises"</div>
                <div class="text-sm text-gray-500">— Satisfied Client</div>
              </div>
            </div>
            <div>
              <h2 class="text-3xl lg:text-4xl font-bold text-gray-900 mb-6 leading-tight">
                A Sanctuary of Sophistication in the Heart of Islamabad
              </h2>
              <p class="text-gray-600 text-lg mb-6 leading-relaxed">
                At {{ business.title }}, we believe that beauty is an experience, not just a service. Our salon offers an aesthetic appeal reflected in every detail—from our modern interior design to our carefully curated relaxation music.
              </p>
              <p class="text-gray-600 text-lg mb-8 leading-relaxed">
                Our team consists of highly trained professionals with years of experience in hair care, styling, and advanced skincare. We exclusively use commendable, well-stocked premium products to ensure your satisfaction.
              </p>
              
              <ul class="space-y-4 mb-10">
                <li v-for="opt in business.about[0].options" :key="opt.name" class="flex items-center gap-3 text-gray-700">
                  <div class="w-6 h-6 bg-rose-100 rounded-full flex items-center justify-center text-rose-600">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span>{{ opt.name }}</span>
                </li>
                <li class="flex items-center gap-3 text-gray-700">
                  <div class="w-6 h-6 bg-rose-100 rounded-full flex items-center justify-center text-rose-600">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span>Experienced & Professional Staff</span>
                </li>
              </ul>

              <UButton
                :to="'tel:' + business.phone"
                size="lg"
                color="gray"
                variant="outline"
                class="rounded-full px-8"
              >
                Learn More
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center mb-16">
          <h2 class="text-3xl lg:text-5xl font-bold text-gray-900 mb-4 tracking-tight">Our Services</h2>
          <div class="w-20 h-1.5 bg-rose-600 mx-auto rounded-full mb-8"></div>
          <p class="text-gray-600 max-w-2xl mx-auto text-lg leading-relaxed">
            From essential grooming to luxurious spa escapes, discover our comprehensive range of professional beauty services.
          </p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="service in services"
              :key="service.name"
              class="group bg-white p-8 rounded-3xl border border-gray-100 shadow-sm hover:shadow-xl hover:border-rose-100 transition-all duration-300"
            >
              <div class="w-14 h-14 bg-rose-50 text-rose-600 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
                <UIcon :name="service.icon" class="w-7 h-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">{{ service.name }}</h3>
              <p class="text-gray-500 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Review Section -->
      <section id="reviews" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-16">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl lg:text-4xl font-bold text-gray-900 mb-4">Client Testimonials</h2>
              <p class="text-gray-600 text-lg">Join hundreds of satisfied clients who trust us for their beauty and relaxation needs.</p>
            </div>
            <div class="flex items-center gap-4 bg-gray-50 p-4 rounded-2xl border border-gray-100">
              <div class="text-center">
                <div class="text-2xl font-bold text-gray-900">{{ business.review_rating }}</div>
                <div class="flex text-rose-600 text-xs">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-3 h-3 fill-current" />
                </div>
              </div>
              <div class="h-8 w-px bg-gray-200"></div>
              <div class="text-sm font-medium text-gray-500">Based on <br /> {{ business.review_count }} Reviews</div>
            </div>
          </div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="review in business.user_reviews"
              :key="review.Name"
              class="bg-gray-50 p-8 rounded-3xl flex flex-col h-full border border-gray-100"
            >
              <div class="flex items-center gap-1 text-rose-500 mb-4">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
              </div>
              <p class="text-gray-700 italic mb-8 flex-grow leading-relaxed">
                "{{ review.Description }}"
              </p>
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 bg-white rounded-full flex items-center justify-center font-bold text-rose-600 border border-rose-100">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <div class="font-bold text-gray-900 text-sm">{{ review.Name }}</div>
                  <div class="text-xs text-gray-400 font-medium">{{ review.When }}</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-24">
            <!-- Opening Hours -->
            <div>
              <div class="flex items-center gap-3 mb-8">
                <UIcon name="i-lucide-clock" class="w-6 h-6 text-rose-600" />
                <h2 class="text-3xl font-bold text-gray-900">Opening Hours</h2>
              </div>
              <div class="space-y-4">
                <div
                  v-for="(hours, day) in business.open_hours"
                  :key="day"
                  class="flex justify-between items-center p-4 rounded-xl transition-colors"
                  :class="formatDay(day).isToday ? 'bg-rose-600 text-white shadow-lg' : 'bg-white text-gray-600 border border-gray-100'"
                >
                  <span class="font-bold uppercase tracking-wider text-xs">{{ day }}</span>
                  <span class="font-medium text-sm">{{ hours[0] }}</span>
                </div>
              </div>
              
              <div class="mt-12 p-8 bg-rose-50 rounded-3xl border border-rose-100">
                <h3 class="text-rose-900 font-bold mb-2">Book Your Session</h3>
                <p class="text-rose-700 text-sm mb-6">Appointments are recommended to ensure you get your preferred time slot.</p>
                <UButton
                  :to="'tel:' + business.phone"
                  color="rose"
                  size="lg"
                  class="rounded-full w-full justify-center"
                >
                  Call {{ business.phone }}
                </UButton>
              </div>
            </div>

            <!-- Location -->
            <div>
              <div class="flex items-center gap-3 mb-8">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-rose-600" />
                <h2 class="text-3xl font-bold text-gray-900">Find Us</h2>
              </div>
              <div class="bg-white p-2 rounded-3xl shadow-xl border border-gray-100 mb-8 overflow-hidden group">
                <div class="aspect-video relative rounded-2xl overflow-hidden bg-gray-200">
                  <!-- Simulated Map UI -->
                  <div class="absolute inset-0 bg-gray-100 flex items-center justify-center">
                    <img :src="business.thumbnail" class="absolute inset-0 w-full h-full object-cover opacity-20 filter grayscale" alt="Location Map" />
                    <div class="relative z-10 text-center px-4">
                      <UIcon name="i-lucide-map" class="w-12 h-12 text-rose-600 mx-auto mb-4" />
                      <p class="text-gray-900 font-bold text-lg mb-4">{{ business.complete_address.street }}</p>
                      <UButton
                        :to="mapUrl"
                        target="_blank"
                        color="rose"
                        variant="solid"
                        class="rounded-full shadow-lg"
                      >
                        Open in Google Maps
                      </UButton>
                    </div>
                  </div>
                </div>
              </div>
              <div class="space-y-6">
                <div>
                  <h4 class="text-sm font-bold uppercase tracking-widest text-gray-400 mb-2">Address</h4>
                  <p class="text-gray-900 font-medium leading-relaxed">
                    {{ business.address }}
                  </p>
                </div>
                <div>
                  <h4 class="text-sm font-bold uppercase tracking-widest text-gray-400 mb-2">Contact</h4>
                  <a :href="'tel:' + business.phone" class="text-2xl font-bold text-rose-600 hover:underline">
                    {{ business.phone }}
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Section -->
      <section class="py-20 px-4">
        <div class="max-w-5xl mx-auto bg-rose-600 rounded-[3rem] p-12 lg:p-20 text-center text-white relative overflow-hidden shadow-2xl">
          <div class="relative z-10">
            <h2 class="text-3xl lg:text-5xl font-bold mb-8">Ready to Glow?</h2>
            <p class="text-xl text-rose-50 opacity-90 mb-12 max-w-2xl mx-auto">
              Visit the finest salon and spa in Islamabad. Let our expert team take care of your beauty and relaxation needs today.
            </p>
            <div class="flex flex-col sm:flex-row justify-center gap-4">
              <UButton
                :to="'tel:' + business.phone"
                size="xl"
                color="white"
                class="rounded-full text-rose-600 px-10 py-5 font-bold shadow-lg"
              >
                Call to Book
              </UButton>
              <UButton
                :to="mapUrl"
                target="_blank"
                size="xl"
                variant="outline"
                class="rounded-full text-white border-white/30 hover:bg-white/10 px-10 py-5 font-bold"
              >
                Get Directions
              </UButton>
            </div>
          </div>
          <!-- Abstract Background shapes -->
          <div class="absolute top-0 right-0 w-64 h-64 bg-white/10 rounded-full translate-x-1/2 -translate-y-1/2"></div>
          <div class="absolute bottom-0 left-0 w-48 h-48 bg-rose-500 rounded-full -translate-x-1/2 translate-y-1/2"></div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white pt-24 pb-12 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="w-8 h-8 bg-rose-600 rounded-full flex items-center justify-center text-white">
                <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
              </div>
              <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
            </div>
            <p class="text-gray-500 leading-relaxed">
              Islamabad's premier beauty salon and spa offering a sanctuary of relaxation and professional care.
            </p>
          </div>
          
          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest text-gray-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-gray-500 hover:text-rose-600 transition-colors">Our Story</a></li>
              <li><a href="#services" class="text-gray-500 hover:text-rose-600 transition-colors">Services</a></li>
              <li><a href="#reviews" class="text-gray-500 hover:text-rose-600 transition-colors">Testimonials</a></li>
              <li><a href="#location" class="text-gray-500 hover:text-rose-600 transition-colors">Find Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest text-gray-900 mb-6">Services</h4>
            <ul class="space-y-4">
              <li v-for="service in services.slice(0, 4)" :key="service.name" class="text-gray-500">
                {{ service.name }}
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold uppercase tracking-widest text-gray-900 mb-6">Find Us</h4>
            <div class="space-y-4">
              <p class="text-gray-500 text-sm leading-relaxed">
                {{ business.complete_address.street }}<br />
                {{ business.complete_address.city }}, {{ business.complete_address.postal_code }}<br />
                {{ business.complete_address.country }}
              </p>
              <a :href="'tel:' + business.phone" class="block font-bold text-rose-600">
                {{ business.phone }}
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-100 flex flex-col md:flex-row justify-between items-center gap-4 text-xs font-medium text-gray-400 uppercase tracking-widest">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-rose-600">Privacy Policy</a>
            <a href="#" class="hover:text-rose-600">Terms of Service</a>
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

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-in {
  animation: fade-in-up 0.8s ease-out forwards;
}
</style>
</template>
