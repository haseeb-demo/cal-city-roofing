<script setup lang="ts">
/**
 * CAL CITY ROOFING - Professional Landing Page
 * Built with Nuxt 4, Vue 3, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- DATA FETCHING ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source with defensive computed
const b = computed(() => liveData.value)

// --- SEO & METADATA ---
const businessName = computed(() => b.value?.title || 'Cal City Roofing')
const category = computed(() => b.value?.category || 'Roofing Contractor')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const phone = computed(() => b.value?.phone || '')
const rating = computed(() => b.value?.review_rating || 0)
const reviewsCount = computed(() => b.value?.review_count || 0)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | Expert ${category.value} in ${city.value}`,
  description: `Professional roofing services in ${city.value}, CA. Specializing in roof repairs, replacements, and skylights. Highly rated local contractor known for prompt service and quality workmanship.`,
  ogTitle: `${businessName.value} - Professional Roofing Services`,
  ogDescription: `Trusted ${category.value} in ${city.value}. Expert repairs, installations, and maintenance with a focus on quality and customer satisfaction.`,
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

// --- STRUCTURED DATA ---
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
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: phone.value,
    url: b.value?.web_site || '',
    image: b.value?.thumbnail || '',
    aggregateRating: reviewsCount.value > 0 ? {
      ratingValue: rating.value,
      reviewCount: reviewsCount.value
    } : undefined
  })
])

// --- HELPERS ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

// --- STATE ---
const isMobileMenuOpen = ref(false)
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

// --- COMPUTEDS ---
const navLinks = computed(() => {
  const links = [
    { label: 'About', href: '#about' },
    { label: 'Services', href: '#services' }
  ]
  if (allImages.value.length >= 3) links.push({ label: 'Gallery', href: '#gallery' })
  if (reviews.value.length > 0) links.push({ label: 'Reviews', href: '#reviews' })
  links.push({ label: 'Contact', href: '#contact' })
  return links
})

const allImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  safeArray(b.value?.images).forEach((img: any) => { if (typeof img === 'string') imgs.push(img) })
  
  // Collect customer photos from reviews
  reviews.value.forEach(rev => {
    safeArray(rev.Images).forEach((img: any) => { if (typeof img === 'string') imgs.push(img) })
  })
  
  return [...new Set(imgs)].slice(0, 9)
})

const reviews = computed(() => {
  const base = safeArray(b.value?.user_reviews)
  const extended = safeArray(b.value?.user_reviews_extended)
  const combined = [...base, ...extended]
  
  // Deduplicate and filter
  const seenIds = new Set()
  return combined.filter(rev => {
    const id = rev.review_id || rev.Name + rev.published_at
    if (seenIds.has(id)) return false
    seenIds.add(id)
    return cleanString(rev.Description || rev.text_original || rev.text_translated) !== ''
  }).slice(0, 6)
})

const hours = computed(() => b.value?.open_hours || {})

const primaryAction = computed(() => {
  if (phone.value) return { label: 'Call Now', href: `tel:${phone.value.replace(/\D/g, '')}`, icon: 'i-lucide-phone' }
  return { label: 'Contact Us', href: '#contact', icon: 'i-lucide-mail' }
})

// --- METHODS ---
const handleContact = () => {
  if (contactForm.website) {
    // Honeypot caught a bot
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) return

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@calcityroofing.com'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 400)
}

const toggleMenu = () => { isMobileMenuOpen.value = !isMobileMenuOpen.value }
const closeMenu = () => { isMobileMenuOpen.value = false }

const handleImageError = (event: Event) => {
  const target = event.target as HTMLImageElement
  target.style.display = 'none'
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-sky-100 selection:text-sky-900"
       :style="{
         '--brand': '#075985',
         '--brand-dark': '#0c4a6e',
         '--brand-soft': '#f0f9ff',
         '--brand-ink': '#075985'
       }">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:outline-sky-600">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
          <UButton 
            :to="primaryAction.href" 
            size="md" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 rounded-full"
          >
            {{ primaryAction.label }}
          </UButton>
        </div>

        <!-- Mobile Menu Trigger -->
        <button 
          @click="toggleMenu" 
          class="inline-flex items-center justify-center rounded-md p-2 text-slate-600 md:hidden hover:bg-slate-50 focus:outline-hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
        >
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
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full bg-white border-b border-slate-100 md:hidden">
          <div class="space-y-1 px-4 py-6 sm:px-6">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="closeMenu"
              class="block rounded-md px-3 py-4 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink)"
            >
              {{ link.label }}
            </a>
            <div class="mt-6">
              <UButton 
                block 
                :to="primaryAction.href" 
                size="lg" 
                class="bg-(--brand) hover:bg-(--brand-dark) text-white"
              >
                {{ primaryAction.label }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="relative z-10 max-w-2xl">
              <UBadge variant="subtle" class="mb-6 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 text-sm rounded-full">
                Professional Roofing Contractor
              </UBadge>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                Expert Roofing Services in <span class="text-(--brand-ink)">{{ city }}</span>
              </h1>
              <p class="mt-6 text-pretty text-lg text-slate-600 sm:text-xl">
                Specializing in quality roof replacements, leak repairs, and expert maintenance. Jose and his professional crew provide prompt service and craftsmanship you can trust for your home or business.
              </p>
              
              <div v-if="rating > 0" class="mt-8 flex items-center gap-3">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.round(rating) ? 'opacity-30' : ''" />
                </div>
                <span class="text-sm font-semibold text-slate-900">{{ rating }} / 5</span>
                <span class="text-sm text-slate-500">Based on {{ reviewsCount }} verified reviews</span>
              </div>

              <div class="mt-10 flex flex-wrap gap-4">
                <UButton :to="primaryAction.href" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-lg shadow-md">
                  {{ primaryAction.label }}
                </UButton>
                <UButton to="#about" variant="outline" size="xl" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 rounded-lg">
                  Learn More
                </UButton>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-video overflow-hidden rounded-2xl bg-slate-100 shadow-2xl lg:aspect-square">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="`${businessName} project in ${city}`"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                >
                <div v-else class="flex h-full w-full items-center justify-center bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-home" class="size-24 opacity-20" />
                </div>
              </div>
              <!-- Floating Highlight -->
              <div class="absolute -bottom-6 -left-6 hidden rounded-xl bg-white p-6 shadow-xl lg:block max-w-[200px]">
                <div class="flex items-center gap-2 text-green-600 font-bold mb-2">
                  <UIcon name="i-lucide-check-circle" class="size-5" />
                  <span>Licensed</span>
                </div>
                <p class="text-xs text-slate-500 leading-relaxed">
                  Highly recommended by homeowners for skylight repairs and dry rot restoration.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="border-y border-slate-100 bg-slate-50/50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">{{ rating }} ★</p>
              <p class="text-sm text-slate-500">Customer Rating</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">Fresno</p>
              <p class="text-sm text-slate-500">Local Area Focus</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">Jose & Crew</p>
              <p class="text-sm text-slate-500">Experienced Team</p>
            </div>
            <div class="text-center">
              <p class="text-2xl font-bold text-slate-900">7 AM - 8 PM</p>
              <p class="text-sm text-slate-500">Daily Availability</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-12 lg:flex-row lg:items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Your Trusted Local Roofer</h2>
              <div class="mt-6 space-y-4 text-lg text-slate-600 leading-relaxed">
                <p>
                  {{ b?.description || `Cal City Roofing is a dedicated roofing contractor serving the ${city} area. We pride ourselves on our responsiveness—Jose personally answers the phone to ensure you get the answers you need when you need them.` }}
                </p>
                <p>
                  Our customers frequently highlight our speed and professionalism, often receiving estimates and project completion within 24-48 hours. From minor leak repairs to full residential roof replacements, we treat every home as if it were our own.
                </p>
              </div>
              <ul class="mt-8 grid gap-4 sm:grid-cols-2">
                <li v-for="attr in safeArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500 shrink-0" />
                  <span class="text-sm font-medium">{{ attr.name }}</span>
                </li>
              </ul>
            </div>
            <div class="lg:w-1/2">
              <div class="grid grid-cols-2 gap-4">
                <div class="aspect-square overflow-hidden rounded-2xl bg-slate-100">
                   <img v-if="allImages[1]" :src="allImages[1]" alt="Roofing detail" class="h-full w-full object-cover" loading="lazy" referrerpolicy="no-referrer" @error="handleImageError">
                </div>
                <div class="mt-8 aspect-square overflow-hidden rounded-2xl bg-slate-100">
                   <img v-if="allImages[2]" :src="allImages[2]" alt="Workmanship quality" class="h-full w-full object-cover" loading="lazy" referrerpolicy="no-referrer" @error="handleImageError">
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold sm:text-4xl">Our Specializations</h2>
            <p class="mx-auto mt-4 max-w-2xl text-slate-400">
              Comprehensive roofing solutions tailored to the Central Valley climate.
            </p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div class="group rounded-2xl border border-slate-800 bg-slate-800/50 p-8 transition-all hover:border-sky-500/50 hover:bg-slate-800">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-sky-500/10 text-sky-400">
                <UIcon name="i-lucide-hammer" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">Full Replacement</h3>
              <p class="mt-4 text-sm text-slate-400 leading-relaxed">
                Complete tear-offs and installations of asphalt shingle and tile roofs using premium materials.
              </p>
            </div>

            <div class="group rounded-2xl border border-slate-800 bg-slate-800/50 p-8 transition-all hover:border-sky-500/50 hover:bg-slate-800">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-sky-500/10 text-sky-400">
                <UIcon name="i-lucide-droplets" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">Leak Repairs</h3>
              <p class="mt-4 text-sm text-slate-400 leading-relaxed">
                Urgent leak detection and repair to prevent structural damage. Prompt storm response available.
              </p>
            </div>

            <div class="group rounded-2xl border border-slate-800 bg-slate-800/50 p-8 transition-all hover:border-sky-500/50 hover:bg-slate-800">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-sky-500/10 text-sky-400">
                <UIcon name="i-lucide-sun" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">Skylight Service</h3>
              <p class="mt-4 text-sm text-slate-400 leading-relaxed">
                Specialized in repairing and sealing leaky skylights to restore comfort to your living spaces.
              </p>
            </div>

            <div class="group rounded-2xl border border-slate-800 bg-slate-800/50 p-8 transition-all hover:border-sky-500/50 hover:bg-slate-800">
              <div class="mb-6 inline-flex size-12 items-center justify-center rounded-xl bg-sky-500/10 text-sky-400">
                <UIcon name="i-lucide-layers" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">Dry Rot & Fascia</h3>
              <p class="mt-4 text-sm text-slate-400 leading-relaxed">
                Restoring old sheathing, replacing fascia, and addressing woodwork issues during the roofing process.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY -->
      <section v-if="allImages.length >= 3" id="gallery" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 flex items-end justify-between">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Recent Projects</h2>
              <p class="mt-2 text-slate-500">Real photos from our work sites and satisfied customers.</p>
            </div>
          </div>
          <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="(img, idx) in allImages" :key="img" class="group relative aspect-square overflow-hidden rounded-2xl bg-slate-100">
              <img 
                :src="img" 
                :alt="`Roofing work example ${idx + 1}`" 
                class="h-full w-full object-cover transition duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="handleImageError"
              >
              <div v-if="idx > 0" class="absolute inset-0 bg-black/20 opacity-0 transition-opacity group-hover:opacity-100"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section v-if="reviews.length > 0" id="reviews" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold text-slate-900">What Homeowners Say</h2>
            <div class="mt-4 flex items-center justify-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-lg font-bold text-slate-900">{{ rating }} out of 5</span>
            </div>
          </div>

          <div class="mt-16 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="rev in reviews" :key="rev.review_id" class="flex flex-col rounded-2xl bg-white p-8 shadow-sm">
              <div class="mb-6 flex items-center gap-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-500">{{ rev.When }}</p>
                </div>
              </div>
              <div class="mb-4 flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" :class="i > (rev.Rating || 5) ? 'opacity-20' : ''" />
              </div>
              <p class="text-sm leading-relaxed text-slate-600 italic">
                "{{ rev.Description || rev.text_original }}"
              </p>
              <div v-if="rev.reply_text_original" class="mt-6 rounded-lg bg-slate-50 p-4 border-l-2 border-(--brand)">
                <p class="text-xs font-bold text-slate-900 mb-1">Response from Owner</p>
                <p class="text-xs text-slate-500 leading-relaxed">{{ rev.reply_text_original }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-center text-3xl font-bold mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion
              variant="soft"
              color="gray"
              :items="[
                { label: 'How quickly can I get an estimate?', content: 'Most customers report that Jose answers promptly and can provide a site inspection and estimate within the same day or within 24 hours.' },
                { label: 'Do you handle skylight leaks?', content: 'Yes! We have extensive experience sealing and repairing leaky skylights, often resolving issues that other contractors overlook.' },
                { label: 'Are you available for emergency storm repairs?', content: 'We prioritize urgent repairs, especially before incoming storms, to ensure your roof is weatherproof and your home is protected.' },
                { label: 'Where are you located?', content: `We are based at ${b?.address || 'Fresno, CA'} and serve the entire surrounding Roosevelt and Central Valley area.` },
                { label: 'Do you clean up after the job?', content: 'Our crews are known for working fast and cleanly, ensuring your property is free of debris once the work is completed.' }
              ]"
            />
          </div>
        </div>
      </section>

      <!-- CONTACT & LOCATION -->
      <section id="contact" class="scroll-mt-24 border-t border-slate-100 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <!-- Info & Form -->
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get Your Free Estimate</h2>
              <p class="mt-4 text-slate-600">
                Contact Jose today to discuss your roofing needs. We'll get back to you promptly with a professional quote.
              </p>

              <div class="mt-12 space-y-8">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Phone</p>
                    <a :href="`tel:${phone.replace(/\D/g, '')}`" class="text-lg text-slate-600 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Location</p>
                    <p class="text-slate-600">{{ b?.address || 'Fresno, CA' }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="w-full">
                    <p class="text-sm font-bold text-slate-900 mb-2">Opening Hours</p>
                    <div class="grid grid-cols-2 gap-x-8 gap-y-1 text-sm text-slate-600">
                      <template v-for="(range, day) in hours" :key="day">
                        <span :class="{ 'font-bold text-(--brand-ink)': today === day }">{{ day }}</span>
                        <span :class="{ 'font-bold text-(--brand-ink)': today === day }">{{ range[0] }}</span>
                      </template>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Form -->
              <form @submit.prevent="handleContact" class="mt-16 space-y-6 rounded-2xl bg-slate-50 p-8">
                <div class="grid gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-medium text-slate-900">Name</label>
                    <input v-model="contactForm.name" type="text" id="name" required class="w-full rounded-lg border border-slate-200 bg-white px-4 py-2.5 outline-hidden focus:ring-2 focus:ring-sky-500/20 focus:border-sky-500">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-medium text-slate-900">Email</label>
                    <input v-model="contactForm.email" type="email" id="email" required class="w-full rounded-lg border border-slate-200 bg-white px-4 py-2.5 outline-hidden focus:ring-2 focus:ring-sky-500/20 focus:border-sky-500">
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="tel" class="text-sm font-medium text-slate-900">Phone (Optional)</label>
                  <input v-model="contactForm.phone" type="tel" id="tel" class="w-full rounded-lg border border-slate-200 bg-white px-4 py-2.5 outline-hidden focus:ring-2 focus:ring-sky-500/20 focus:border-sky-500">
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-medium text-slate-900">Your Inquiry</label>
                  <textarea v-model="contactForm.message" id="message" rows="4" required class="w-full rounded-lg border border-slate-200 bg-white px-4 py-2.5 outline-hidden focus:ring-2 focus:ring-sky-500/20 focus:border-sky-500"></textarea>
                </div>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off">
                </div>
                
                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full rounded-lg bg-(--brand) py-3 font-bold text-white shadow-md transition-all hover:bg-(--brand-dark) focus:ring-4 focus:ring-sky-500/30 disabled:opacity-50"
                  >
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                  <p class="mt-3 text-center text-xs text-slate-500">
                    This form will open your default email application.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="rounded-lg bg-green-50 p-4 text-center text-sm font-medium text-green-700" aria-live="polite">
                  Thank you! Your email application should have opened. If not, please call us directly.
                </div>
              </form>
            </div>

            <!-- Map -->
            <div class="relative min-h-[400px] overflow-hidden rounded-2xl bg-slate-100 shadow-sm lg:h-full">
              <iframe
                v-if="b?.latitude && (b?.longtitude || b?.longitude)"
                class="absolute inset-0 h-full w-full border-0"
                :src="`https://www.google.com/maps?q=${b.latitude},${b.longtitude || b.longitude}&z=15&output=embed`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="flex h-full w-full items-center justify-center p-12 text-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-12 opacity-20 mb-4 block mx-auto" />
                <p>{{ b?.address || 'Contact us for location details.' }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 py-12 text-white">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 lg:grid-cols-3">
          <div>
            <h3 class="text-xl font-bold">{{ businessName }}</h3>
            <p class="mt-4 text-sm leading-relaxed text-slate-400">
              Professional roofing contractor based in {{ city }}, CA. Licensed team dedicated to protecting your home with quality craftsmanship and prompt service.
            </p>
          </div>
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-slate-500">Quick Links</h4>
            <ul class="mt-4 space-y-2">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-sm text-slate-400 hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-sm font-bold uppercase tracking-wider text-slate-500">Business Info</h4>
            <p class="mt-4 text-sm text-slate-400">{{ b?.address }}</p>
            <p class="mt-1 text-sm text-slate-400">{{ phone }}</p>
            <div class="mt-6 flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-white" aria-label="Google Maps">
                <UIcon name="i-lucide-map" class="size-6" />
              </a>
            </div>
          </div>
        </div>
        <div class="mt-12 border-t border-slate-800 pt-8 text-center text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="fixed bottom-0 left-0 right-0 z-50 border-t border-slate-100 bg-white p-4 pb-[env(safe-area-inset-bottom,16px)] md:hidden">
      <div class="flex gap-3">
        <UButton 
          v-if="phone"
          :to="`tel:${phone.replace(/\D/g, '')}`" 
          block 
          size="lg" 
          class="bg-(--brand) hover:bg-(--brand-dark) text-white"
        >
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call Jose
        </UButton>
        <UButton 
          v-if="b?.link"
          :to="b.link" 
          variant="outline"
          block 
          size="lg"
          target="_blank"
          class="border-slate-200 text-slate-700"
        >
          <template #leading>
            <UIcon name="i-lucide-navigation" />
          </template>
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #075985;
  --brand-dark: #0c4a6e;
  --brand-soft: #f0f9ff;
  --brand-ink: #075985;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}

.text-pretty {
  text-wrap: pretty;
}

.text-balance {
  text-wrap: balance;
}
</style>
</template>
