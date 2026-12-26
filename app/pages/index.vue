<script setup lang="ts">
/**
 * Cal City Roofing - Professional Roofing Contractor in Fresno, CA
 * Generated for Nuxt 4 / Vue 3
 */

// 1. Data Fetching & Business Logic
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback to embedded data for safety
const b = computed(() => live.value || {
  longitude: -119.7044593,
  title: "Cal City Roofing",
  category: "Roofing contractor",
  address: "5506 E Grant Ave, Fresno, CA 93727",
  phone: "(559) 800-2544",
  review_count: 18,
  review_rating: 4.7,
  timezone: "America/Los_Angeles",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8WjzLgMrvRsq5h2G3sVTp2j1LC68UZRbll41TnQXLliGHbBGOtwOvhjWcD_EbYiiHmkX4-GS3UAtKTn9i3NGW_S0jxEkCSyiSmHmOCwlGKEpYhRBPCB4nEHYArAvX0roeO26WgcwFAC51ixo=w408-h306-k-no",
  complete_address: { city: "Fresno", state: "California", postal_code: "93727", country: "US", street: "5506 E Grant Ave" },
  open_hours: {
    Monday: ["7 AM–8 PM"], Tuesday: ["7 AM–8 PM"], Wednesday: ["7 AM–8 PM"], Thursday: ["7 AM–8 PM"],
    Friday: ["7 AM–8 PM"], Saturday: ["8 AM–4 PM"], Sunday: ["8 AM–3 PM"]
  },
  user_reviews: [
    { Name: "Wolfslice", Rating: 5, Description: "Jose actually answers his phone! ... Jose was on time for the estimate and always professional...", When: "6 years ago" },
    { Name: "Michael Ginsberg", Rating: 5, Description: "I had a skylight that was leaking. ... Jose answered, and we talked. He was at my house two hours later...", When: "2 years ago" },
    { Name: "Darla Beeson", Rating: 5, Description: "Scheduled an appointment for within the hour, completed the repair as he wanted our roof ready for the upcoming storm.", When: "3 years ago" }
  ]
})

// 2. SEO & Metadata
const businessName = b.value?.title || 'Cal City Roofing'
const city = b.value?.complete_address?.city || 'Fresno'
const category = b.value?.category || 'Roofing contractor'

useSeoMeta({
  title: `${businessName} | ${category} in ${city}, CA`,
  description: `Reliable roofing services in ${city}. Specialties include roof repairs, new installations, skylights, and storm damage repair. Highly rated ${category} with over ${b.value?.review_count || 15} reviews.`,
  ogTitle: `${businessName} - Professional ${category}`,
  ogDescription: `Expert roofing solutions in ${city}. We handle leaks, skylights, and full roof replacements with professional care.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory OG Image declarations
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

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName,
    address: {
      streetAddress: b.value?.address,
      addressLocality: city,
      addressRegion: 'CA',
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    priceRange: '$$',
    aggregateRating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// 4. State Management
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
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

// 5. Utility Functions
const formatPhone = (p?: string) => p?.replace(/\D/g, '') || ''
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

const handleContact = () => {
  if (form.website) {
    contactStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:calcityroofing@gmail.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 1000)
}

// Image processing
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  
  // Extract images from reviews
  const reviewImages = (b.value?.user_reviews || [])
    .flatMap(r => r.Images || [])
    .filter(Boolean) as string[]
    
  return [...new Set([...imgs, ...reviewImages])].slice(0, 9)
})

const services = [
  { title: 'Roof Repair', desc: 'Fixing leaks, broken tiles, and shingles quickly to prevent water damage.', icon: 'i-lucide-wrench' },
  { title: 'Full Replacement', desc: 'Complete roof tear-offs and new installations using high-quality materials.', icon: 'i-lucide-home' },
  { title: 'Skylight Services', desc: 'Specialized repair and installation of skylights to bring natural light to your home.', icon: 'i-lucide-sun' },
  { title: 'Woodwork & Fascia', desc: 'Repairing dry rot, fascia boards, and structural roofing woodwork.', icon: 'i-lucide-tree-pine' },
  { title: 'Storm Prep', desc: 'Emergency inspections and repairs to ensure your roof is ready for heavy rain.', icon: 'i-lucide-cloud-rain' },
  { title: 'Commercial Roofing', desc: 'Professional roofing solutions for business premises and large-scale projects.', icon: 'i-lucide-building-2' }
]

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-screen font-sans text-slate-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#ea580c',
    '--brand-dark': '#c2410c',
    '--brand-soft': '#fff7ed',
    '--brand-ink': '#9a3412'
  }">
    
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-xl rounded-lg">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-slate-100 transition-all duration-300">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="flex items-center gap-2 group">
            <span class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-lg group-hover:scale-105 transition-transform">
              <UIcon name="i-lucide-shield-check" class="size-6" />
            </span>
            <span class="text-xl font-bold tracking-tight text-slate-900">Cal City <span class="text-(--brand)">Roofing</span></span>
          </a>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex lg:gap-x-8">
          <a v-for="item in ['Services', 'About', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">
            {{ item }}
          </a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end gap-4">
          <UButton :to="`tel:${formatPhone(b?.phone)}`" color="neutral" variant="ghost" icon="i-lucide-phone" class="font-semibold">
            {{ b?.phone }}
          </UButton>
          <UButton href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-full px-6 shadow-md transition-all hover:shadow-lg">
            Get Quote
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <div class="flex lg:hidden">
          <button type="button" class="inline-flex items-center justify-center p-2 rounded-md text-slate-700" @click="toggleMenu" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0" leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 space-y-4">
          <a v-for="item in ['Services', 'About', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="closeMenu" class="block text-lg font-medium text-slate-900 py-2 border-b border-slate-50">
            {{ item }}
          </a>
          <div class="pt-4 flex flex-col gap-3">
            <UButton :to="`tel:${formatPhone(b?.phone)}`" block size="lg" icon="i-lucide-phone" color="neutral" variant="soft">
              Call {{ b?.phone }}
            </UButton>
            <UButton href="#contact" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white" @click="closeMenu">
              Request a Free Quote
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative pt-10 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16 items-center">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-bold mb-6">
                <UIcon name="i-lucide-star" class="size-4 fill-(--brand)" />
                {{ b?.review_rating }} Rating from {{ b?.review_count }} Customers
              </div>
              <h1 class="text-5xl lg:text-7xl font-extrabold tracking-tight text-slate-900 mb-6 text-balance leading-[1.1]">
                Quality Roofing You Can <span class="text-(--brand)">Trust</span> in {{ city }}
              </h1>
              <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed max-w-2xl">
                Expert roofing services specializing in repairs, new installations, and storm damage protection. We pride ourselves on fast response times and professional craftsmanship that lasts for years.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton size="xl" href="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-xl hover:shadow-orange-200/50 transition-all font-bold text-lg">
                  Get Free Estimate
                </UButton>
                <UButton size="xl" :to="`tel:${formatPhone(b?.phone)}`" variant="outline" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 rounded-xl font-bold text-lg">
                  <template #leading>
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </template>
                  Call Now
                </UButton>
              </div>
              
              <!-- Quick Stats -->
              <div class="mt-12 grid grid-cols-2 sm:grid-cols-3 gap-6 pt-10 border-t border-slate-100">
                <div>
                  <p class="text-2xl font-bold text-slate-900">7+ Years</p>
                  <p class="text-sm text-slate-500">Local Experience</p>
                </div>
                <div>
                  <p class="text-2xl font-bold text-slate-900">100%</p>
                  <p class="text-sm text-slate-500">Service Area Ready</p>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <p class="text-2xl font-bold text-slate-900">Professional</p>
                  <p class="text-sm text-slate-500">Certified Crew</p>
                </div>
              </div>
            </div>
            
            <div class="mt-16 lg:mt-0 lg:col-span-5 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl aspect-[4/5] bg-slate-200 group">
                <img 
                  :src="b?.thumbnail || 'https://images.unsplash.com/photo-1632759145351-1d592919f522?q=80&w=1200&auto=format&fit=crop'" 
                  alt="Professional roofing work in Fresno"
                  class="absolute inset-0 w-full h-full object-cover group-hover:scale-105 transition-transform duration-700"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="(e) => (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1628744276229-c810c9ef83a9?q=80&w=1200&auto=format&fit=crop'"
                />
                <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 via-transparent to-transparent"></div>
                <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/90 backdrop-blur-sm rounded-2xl border border-white/20">
                  <div class="flex items-center gap-4 mb-3">
                    <div class="size-12 bg-(--brand) rounded-full flex items-center justify-center text-white">
                      <UIcon name="i-lucide-quote" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900">"Jose actually answers his phone!"</p>
                      <p class="text-xs text-slate-500">Wolfslice, Google Reviewer</p>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- Decorative elements -->
              <div class="absolute -z-10 top-1/2 -right-20 w-64 h-64 bg-orange-100 rounded-full blur-3xl opacity-50"></div>
              <div class="absolute -z-10 bottom-0 -left-20 w-48 h-48 bg-blue-100 rounded-full blur-3xl opacity-50"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-base font-bold text-(--brand) tracking-widest uppercase mb-3">What We Do</h2>
            <p class="text-4xl font-bold text-slate-900 mb-6">Expert Solutions for Your Roof</p>
            <p class="text-lg text-slate-600">From minor leak repairs to complete roof overhauls, our team delivers quality results tailored to the Central Valley climate.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md hover:-translate-y-1 transition-all group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24 items-center">
            <div class="relative order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <img src="https://images.unsplash.com/photo-1632759145351-1d592919f522?q=80&w=600&auto=format&fit=crop" class="rounded-2xl aspect-square object-cover shadow-lg" alt="Roofing work" loading="lazy" referrerpolicy="no-referrer" />
                <img src="https://images.unsplash.com/photo-1628744276229-c810c9ef83a9?q=80&w=600&auto=format&fit=crop" class="rounded-2xl aspect-[3/4] object-cover shadow-lg mt-8" alt="Roof construction" loading="lazy" referrerpolicy="no-referrer" />
              </div>
              <div class="absolute -bottom-6 -right-6 bg-white p-8 rounded-2xl shadow-2xl border border-slate-100 max-w-xs">
                <div class="flex items-center gap-1 mb-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-orange-400 fill-orange-400" />
                </div>
                <p class="font-bold text-slate-900 text-lg">Top Rated Contractor</p>
                <p class="text-sm text-slate-500">Proudly serving the Fresno community with 4.7 star rating.</p>
              </div>
            </div>

            <div class="mt-16 lg:mt-0 order-1 lg:order-2">
              <h2 class="text-base font-bold text-(--brand) tracking-widest uppercase mb-3">About Us</h2>
              <h3 class="text-4xl font-bold text-slate-900 mb-8 leading-tight">Your Local Roofing Experts Led by Professional Care</h3>
              <div class="space-y-6 text-lg text-slate-600">
                <p>Cal City Roofing has established itself as a cornerstone of the Fresno construction scene. Founded on the principles of accessibility and responsiveness, we understand that a leaking roof can't wait.</p>
                <p>Owner Jose is known throughout the region for his hands-on approach. When you call, he answers. When you need a quote, he shows up personally. Our crew works cleanly, communicates clearly, and treats every home as if it were their own.</p>
              </div>
              
              <ul class="mt-10 space-y-4">
                <li v-for="attr in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-500 shrink-0" />
                  <span class="font-medium text-slate-900">{{ attr.name }}</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-500 shrink-0" />
                  <span class="font-medium text-slate-900">Owner-Operated Excellence</span>
                </li>
              </ul>
              
              <div class="mt-12 flex gap-6 items-center">
                <img src="https://images.unsplash.com/photo-1560518883-ce09059eeffa?q=80&w=100&auto=format&fit=crop" class="size-16 rounded-full border-4 border-white shadow-md bg-slate-100 object-cover" alt="Cal City Roofing Team" />
                <div>
                  <p class="font-bold text-slate-900">Personal Service</p>
                  <p class="text-sm text-slate-500">Quotes typically delivered within hours</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-slate-900 text-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-12">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold text-(--brand) tracking-widest uppercase mb-3">Our Work</h2>
              <h3 class="text-4xl font-bold mb-4">Project Gallery</h3>
              <p class="text-slate-400">See the quality of our craftsmanship across various residential projects in the Fresno area.</p>
            </div>
            <UButton :to="`tel:${formatPhone(b?.phone)}`" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-8">
              Start Your Project
            </UButton>
          </div>

          <div class="grid grid-cols-2 lg:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group overflow-hidden rounded-2xl aspect-video bg-slate-800" :class="idx === 0 ? 'col-span-2 lg:row-span-2 lg:aspect-square' : ''">
              <img 
                :src="img" 
                :alt="`Roofing project ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-700 opacity-80 group-hover:opacity-100" 
                loading="lazy" 
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/80 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
          <p class="mt-8 text-center text-sm text-slate-500 italic">* Gallery includes real project photos and illustrative examples of our work quality.</p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-base font-bold text-(--brand) tracking-widest uppercase mb-3">Testimonials</h2>
            <h3 class="text-4xl font-bold text-slate-900">What Our Clients Say</h3>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b?.user_reviews?.slice(0, 6)" :key="review.review_id || review.Name" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-sm flex flex-col">
              <div class="flex items-center gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.Rating || 5) ? 'text-orange-400 fill-orange-400' : 'text-slate-200'" />
              </div>
              <p class="text-slate-600 mb-8 italic flex-grow">"{{ review.Description || review.text_original }}"</p>
              <div class="flex items-center gap-4 pt-6 border-t border-slate-50">
                <div v-if="review.ProfilePicture" class="size-10 rounded-full overflow-hidden shrink-0">
                  <img :src="review.ProfilePicture" :alt="review.Name" class="w-full h-full object-cover" loading="lazy" referrerpolicy="no-referrer" />
                </div>
                <div v-else class="size-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-400 font-bold shrink-0">
                  {{ review.Name?.charAt(0) || 'C' }}
                </div>
                <div>
                  <p class="font-bold text-slate-900 text-sm">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When || 'Verified Customer' }}</p>
                </div>
              </div>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <div class="inline-flex flex-col items-center p-8 bg-slate-50 rounded-3xl">
              <p class="text-lg font-bold text-slate-900 mb-2">Overall Rating: {{ b?.review_rating }}/5</p>
              <div class="flex items-center gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-orange-400 fill-orange-400" />
              </div>
              <p class="text-slate-500 text-sm">Based on {{ b?.review_count }} verified reviews from around the web.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Info -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Opening Hours -->
            <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100">
              <div class="flex items-center gap-4 mb-8">
                <div class="size-12 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-clock" class="size-6" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900">Business Hours</h3>
              </div>
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0" :class="{ 'font-bold text-slate-900 bg-(--brand-soft) px-3 -mx-3 rounded-lg': day === todayDay }">
                  <span class="text-slate-600">{{ day }}</span>
                  <span class="text-slate-900">
                    <template v-if="Array.isArray(hours) && hours.length">
                      {{ hours.join(', ') }}
                    </template>
                    <template v-else-if="hours">
                      {{ hours }}
                    </template>
                    <span v-else class="text-slate-400">Closed</span>
                  </span>
                </div>
              </div>
              <div class="mt-8 p-4 rounded-xl bg-blue-50 text-blue-700 text-sm flex items-start gap-3">
                <UIcon name="i-lucide-info" class="size-5 shrink-0" />
                <p>Hours may vary during holidays or extreme weather events. Please call to confirm availability for emergency repairs.</p>
              </div>
            </div>

            <!-- FAQ -->
            <div>
              <h2 class="text-base font-bold text-(--brand) tracking-widest uppercase mb-3">Common Questions</h2>
              <h3 class="text-3xl font-bold text-slate-900 mb-8">Frequently Asked Questions</h3>
              <div class="space-y-4">
                <UAccordion :items="[
                  { label: 'How quickly can I get an estimate?', content: 'Jose typically responds to calls and provides initial estimates within 24 hours. For emergency leaks, we prioritize same-day inspections.', defaultOpen: true },
                  { label: 'Do you handle skylight leaks?', content: 'Yes! Skylights are a specialty of ours. We fix existing leaks and install new units with professional sealing to ensure they stay watertight.' },
                  { label: 'What roofing materials do you use?', content: 'We work with a variety of materials including composite shingles, tile, and specialized flat roof membranes, sourcing only from reputable suppliers.' },
                  { label: 'Do you offer emergency storm repairs?', content: 'Absolutely. We track upcoming storms and offer priority services to homeowners whose roofs need urgent attention to prevent interior damage.' }
                ]" class="w-full" variant="ghost" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-900 rounded-[2.5rem] overflow-hidden shadow-2xl relative">
            <!-- Background Decoration -->
            <div class="absolute top-0 right-0 w-96 h-96 bg-(--brand) opacity-10 blur-3xl -translate-y-1/2 translate-x-1/2"></div>
            
            <div class="grid lg:grid-cols-2">
              <div class="p-12 lg:p-20">
                <h2 class="text-base font-bold text-(--brand) tracking-widest uppercase mb-3">Get In Touch</h2>
                <h3 class="text-4xl font-bold text-white mb-8">Ready to secure your roof?</h3>
                <p class="text-lg text-slate-300 mb-12 text-pretty leading-relaxed">
                  Fill out the form below or contact us directly. We'll get back to you as soon as possible with a free, no-obligation quote.
                </p>

                <div class="space-y-8">
                  <div class="flex items-start gap-6 group">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center text-white group-hover:bg-(--brand) transition-colors shrink-0">
                      <UIcon name="i-lucide-phone" class="size-7" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-400 font-medium mb-1">Call for Direct Quote</p>
                      <a :href="`tel:${formatPhone(b?.phone)}`" class="text-2xl font-bold text-white hover:text-(--brand) transition-colors">{{ b?.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-6 group">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center text-white group-hover:bg-(--brand) transition-colors shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-7" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-400 font-medium mb-1">Service Location</p>
                      <p class="text-lg font-bold text-white">{{ b?.address }}</p>
                      <p class="text-slate-400">Fresno, CA Area</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="bg-white p-12 lg:p-20">
                <div v-if="contactStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center animate-in fade-in zoom-in duration-500">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h4 class="text-2xl font-bold text-slate-900 mb-4">Redirecting to Email...</h4>
                  <p class="text-slate-600 mb-6 max-w-sm">Your email application should have opened. If it did not, please email us directly at <span class="font-bold">calcityroofing@gmail.com</span>.</p>
                  <UButton size="lg" color="neutral" variant="soft" @click="contactStatus = 'idle'">Back to Form</UButton>
                </div>

                <form v-else @submit.prevent="handleContact" class="space-y-6">
                  <!-- Honeypot -->
                  <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  
                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input id="name" v-model="form.name" type="text" required maxlength="100" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" placeholder="John Doe" />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input id="email" v-model="form.email" type="email" required maxlength="254" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" placeholder="john@example.com" />
                    </div>
                  </div>
                  
                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" maxlength="30" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all" placeholder="(555) 000-0000" />
                  </div>
                  
                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                    <textarea id="message" v-model="form.message" required rows="4" maxlength="2000" class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) outline-hidden transition-all resize-none" placeholder="Describe your roofing issue..."></textarea>
                  </div>
                  
                  <div class="pt-4">
                    <UButton type="submit" size="xl" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed" :disabled="contactStatus === 'sending'">
                      <template v-if="contactStatus === 'sending'">
                        <UIcon name="i-lucide-loader-2" class="size-5 animate-spin mr-2" />
                        Preparing Email...
                      </template>
                      <template v-else>
                        Open Email Messenger
                      </template>
                    </UButton>
                    <p class="mt-4 text-xs text-slate-500 text-center">
                      <UIcon name="i-lucide-shield-info" class="size-3 mr-1 inline" />
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-3 gap-12 items-center">
            <div class="lg:col-span-1">
              <h2 class="text-base font-bold text-(--brand) tracking-widest uppercase mb-3">Our Location</h2>
              <h3 class="text-3xl font-bold text-slate-900 mb-6">Serving the Central Valley</h3>
              <p class="text-slate-600 mb-8 leading-relaxed">
                Based in Fresno, we provide professional roofing services to residential and commercial clients throughout the area.
              </p>
              <div class="p-6 bg-white rounded-2xl shadow-sm border border-slate-100">
                <p class="font-bold text-slate-900 mb-2">Address</p>
                <p class="text-slate-600">{{ b?.address }}</p>
                <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" target="_blank" variant="link" class="mt-4 p-0 text-(--brand) font-bold" icon="i-lucide-navigation">
                  Get Directions
                </UButton>
              </div>
            </div>
            
            <div class="lg:col-span-2 rounded-[2rem] overflow-hidden shadow-xl border-8 border-white aspect-video relative bg-slate-200">
              <iframe 
                v-if="b?.latitude && b?.longitude"
                class="absolute inset-0 w-full h-full border-0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_REAL_KEY&q=${b.latitude},${b.longitude}`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                style="filter: grayscale(0.2) contrast(1.1);"
              ></iframe>
              <!-- Fallback static link for safety -->
              <a v-else :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'Fresno, CA')}`" target="_blank" class="absolute inset-0 flex flex-col items-center justify-center bg-slate-100 group">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300 group-hover:text-(--brand) transition-colors mb-4" />
                <span class="font-bold text-slate-900">View Map of {{ b?.address }}</span>
              </a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <a href="#" class="flex items-center gap-2 mb-6">
              <span class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </span>
              <span class="text-xl font-bold">Cal City <span class="text-(--brand)">Roofing</span></span>
            </a>
            <p class="text-slate-400 text-pretty leading-relaxed mb-6">
              Fresno's choice for reliable, professional roofing repairs and installations. Led by owner Jose with a focus on fast response and lasting quality.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b?.link" :to="b.link" target="_blank" color="neutral" variant="soft" icon="i-lucide-map-pin" class="rounded-full size-10 flex items-center justify-center" aria-label="Find us on Maps" />
            </div>
          </div>

          <div>
            <h4 class="font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in ['Services', 'About', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="text-slate-400 hover:text-white transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Our Expertise</h4>
            <ul class="space-y-4">
              <li v-for="s in ['Roof Repair', 'Skylight Repair', 'Woodwork', 'New Shingles']" :key="s" class="text-slate-400">{{ s }}</li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Direct Contact</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                <a :href="`tel:${formatPhone(b?.phone)}`" class="text-slate-400 hover:text-white">{{ b?.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-(--brand) shrink-0" />
                <span class="text-slate-400">calcityroofing@gmail.com</span>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0" />
                <span class="text-slate-400">{{ b?.address }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6 text-sm text-slate-500">
            <span class="flex items-center gap-2">
              <UIcon name="i-lucide-shield-check" class="size-4" />
              Licensed & Insured
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-6 right-6 z-50 transition-transform duration-300" :class="isMenuOpen ? 'translate-y-24' : 'translate-y-0'">
      <div class="bg-slate-900/90 backdrop-blur-xl rounded-2xl shadow-2xl p-4 flex gap-4 border border-white/10">
        <UButton :to="`tel:${formatPhone(b?.phone)}`" block size="xl" class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl h-14">
          <template #leading>
            <UIcon name="i-lucide-phone-call" class="size-6 animate-pulse" />
          </template>
          Call Now
        </UButton>
        <UButton :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address || '')}`" target="_blank" variant="soft" color="neutral" size="xl" class="rounded-xl h-14 px-5">
          <UIcon name="i-lucide-navigation" class="size-6" />
        </UButton>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]"></div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #ea580c;
  --brand-dark: #c2410c;
  --brand-soft: #fff7ed;
  --brand-ink: #9a3412;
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

.animate-fade-in-up {
  animation: fade-in-up 0.6s ease-out forwards;
}

/* Smooth hide scrollbar for horizontal lists */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
