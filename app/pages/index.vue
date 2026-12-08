<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

useSeoMeta({
  title: 'Smile Savers | Dental clinic in Karachi',
  description: 'Professional dental clinic located at 36 Khayaban-e-Nishat, D.H.A Phase 6, Karachi. Experienced dental care with a 4.9 rating from 64 reviews.',
  ogTitle: 'Smile Savers | Dental clinic in Karachi',
  ogDescription: 'Professional dental clinic located at 36 Khayaban-e-Nishat, D.H.A Phase 6, Karachi. Experienced dental care with a 4.9 rating from 64 reviews.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Smile Savers | Dental clinic in Karachi',
  twitterDescription: 'Professional dental clinic located at 36 Khayaban-e-Nishat, D.H.A Phase 6, Karachi. Experienced dental care with a 4.9 rating from 64 reviews.'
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

useSchemaOrg([
  defineWebPage({
    name: 'Smile Savers'
  }),
  defineWebSite({
    name: 'Smile Savers'
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: 'Smile Savers',
    image: 'https://lh3.googleusercontent.com/grass-cs/AABkmLd26Zk_Rt42MkTud13mXkB70DO7K4pU2LB8qqbog00ouFoJWoSJQ94A812URU7l5BSNP1GsCvgNhstkY8xgkXXefaToPmzr6Ho9lGN1Uf6h5ck1pMpoLURoQE7_-8QexhFMw5g=w690-h240-k-no',
    telephone: '+92 321 9293914',
    address: {
      '@type': 'PostalAddress',
      streetAddress: '36 Khayaban-e-Nishat, D.H.A Phase 6',
      addressLocality: 'Karachi',
      postalCode: '75500',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: 24.8011483,
      longitude: 67.0757432
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: 4.9,
      reviewCount: 64
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday'],
        opens: '16:00',
        closes: '20:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Saturday'],
        opens: '10:00',
        closes: '17:00'
      }
    ]
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = days[new Date().getDay()]
  } catch {
    todayDayName.value = ''
  }
})

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function submitForm() {
  if (form.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened. If it did not, contact us directly at +92 321 9293914.'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()
  const phone = form.value.phone.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@smilesavers.example' // fallback since no raw email is in JSON
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  try {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened with your message ready to send. If it did not, please call us directly at +92 321 9293914.'
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Unable to open email client. Please call us directly at +92 321 9293914.'
  }
}

const reviewsList = computed(() => {
  const list = b.value?.user_reviews || []
  return Array.isArray(list) ? list.filter(r => r && (r.Description || r.text_original)) : []
})

const hoursMap = computed(() => {
  return b.value?.open_hours || {
    Monday: ['4–8 PM'],
    Tuesday: ['4–8 PM'],
    Wednesday: ['4–8 PM'],
    Thursday: ['4–8 PM'],
    Friday: ['4–8 PM'],
    Saturday: ['10 AM–5 PM'],
    Sunday: ['Closed']
  }
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand) font-bold text-xl group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="text-xl font-bold tracking-tight text-stone-900 block">{{ b?.title || 'Smile Savers' }}</span>
            <span class="text-xs text-stone-500 font-medium block">{{ b?.category || 'Dental clinic' }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-stone-700 font-semibold text-sm hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" color="neutral" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-show="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-stone-700 font-medium hover:text-(--brand)">FAQ</a>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 py-2.5 bg-stone-100 rounded-xl text-stone-800 font-semibold">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton @click="mobileMenuOpen = false" to="#contact" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-linear-to-b from-(--brand-soft) to-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 bg-white px-3.5 py-1.5 rounded-full shadow-xs border border-stone-200 text-xs font-semibold text-(--brand)">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                <span>{{ b?.review_rating || '4.9' }} Rating ({{ b?.review_count || 64 }} verified reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-stone-900 tracking-tight text-balance">
                Exceptional dental care with a gentle touch.
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl text-pretty leading-relaxed">
                Welcome to {{ b?.title || 'Smile Savers' }}, your trusted {{ b?.category || 'dental clinic' }} located in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}. Providing professional, patient-first dental care in a hygienic, comfortable environment.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all justify-center">
                  Book an Appointment
                </UButton>
                <UButton to="#services" variant="outline" size="xl" class="border-stone-300 text-stone-700 hover:bg-stone-100 font-semibold px-8 py-4 rounded-xl transition-all justify-center">
                  Explore Treatments
                </UButton>
              </div>

              <div class="pt-6 border-t border-stone-200/80 grid grid-cols-2 sm:grid-cols-3 gap-6 text-stone-600">
                <div class="flex items-center gap-3">
                  <div class="size-9 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-shield-check" class="size-5" />
                  </div>
                  <div class="text-xs font-medium">
                    <span class="block text-stone-900 font-semibold">Hygienic</span>
                    <span>Safe Environment</span>
                  </div>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-9 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-heart-handshake" class="size-5" />
                  </div>
                  <div class="text-xs font-medium">
                    <span class="block text-stone-900 font-semibold">Patient-First</span>
                    <span>Gentle Care</span>
                  </div>
                </div>
                <div class="flex items-center gap-3 col-span-2 sm:col-span-1">
                  <div class="size-9 rounded-lg bg-white shadow-xs flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-accessibility" class="size-5" />
                  </div>
                  <div class="text-xs font-medium">
                    <span class="block text-stone-900 font-semibold">Accessible</span>
                    <span>Wheelchair Friendly</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand)/10 rounded-3xl blur-xl transform -rotate-1"></div>
                <div class="relative bg-white p-3 rounded-2xl shadow-xl border border-stone-200">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="Smile Savers Clinic" 
                    class="w-full h-80 sm:h-96 object-cover rounded-xl"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-80 sm:h-96 rounded-xl bg-stone-100 flex items-center justify-center text-stone-400">
                    <UIcon name="i-lucide-image" class="size-16" />
                  </div>
                  
                  <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-lg border border-stone-100 hidden sm:flex items-center gap-3">
                    <div class="size-12 rounded-full bg-amber-50 flex items-center justify-center text-amber-500 font-bold">
                      4.9
                    </div>
                    <div>
                      <div class="flex items-center text-amber-500">
                        <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-500" />
                      </div>
                      <p class="text-xs text-stone-500 mt-0.5 font-medium">Based on 64 reviews</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white border-y border-stone-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-stone-50 border border-stone-100">
              <span class="block text-2xl sm:text-3xl font-bold text-stone-900">{{ b?.review_rating || '4.9' }} / 5</span>
              <span class="text-xs sm:text-sm text-stone-500 font-medium mt-1 block">Google Rating</span>
            </div>
            <div class="p-4 rounded-xl bg-stone-50 border border-stone-100">
              <span class="block text-2xl sm:text-3xl font-bold text-stone-900">{{ b?.review_count || '64' }}+</span>
              <span class="text-xs sm:text-sm text-stone-500 font-medium mt-1 block">Patient Reviews</span>
            </div>
            <div class="p-4 rounded-xl bg-stone-50 border border-stone-100">
              <span class="block text-2xl sm:text-3xl font-bold text-stone-900">10+</span>
              <span class="text-xs sm:text-sm text-stone-500 font-medium mt-1 block">Years of Trust</span>
            </div>
            <div class="p-4 rounded-xl bg-stone-50 border border-stone-100">
              <span class="block text-2xl sm:text-3xl font-bold text-stone-900">1-Sitting</span>
              <span class="text-xs sm:text-sm text-stone-500 font-medium mt-1 block">Root Canals Available</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                Dedicated to your oral health and comfortable smiles.
              </h2>
              <p class="text-stone-600 leading-relaxed text-base sm:text-lg">
                At Smile Savers, patients consistently experience expert, compassionate dental care. Led by experienced practitioners like Dr. Farhan, our clinic provides comprehensive dental treatments ranging from routine scaling and fillings to painless root canals.
              </p>
              <p class="text-stone-600 leading-relaxed">
                Located conveniently at {{ b?.complete_address?.street || '36 Khayaban-e-Nishat' }}, {{ b?.complete_address?.borough || 'D.H.A Phase 6' }}, we maintain a pristine, highly hygienic environment where adults and children alike feel relaxed and confident under our care.
              </p>

              <div class="space-y-3 pt-2">
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-stone-700 font-medium text-sm">Wheelchair accessible entrance and restroom facilities</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-stone-700 font-medium text-sm">Patient-friendly approach, excellent with children</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-stone-700 font-medium text-sm">Painless and efficient single-sitting procedures</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="bg-white p-4 rounded-2xl shadow-sm border border-stone-200">
                    <div class="text-(--brand) font-bold text-3xl mb-1">4.9★</div>
                    <div class="text-stone-600 text-xs font-medium">Rated by 64+ satisfied patients on Google</div>
                  </div>
                  <div class="bg-teal-900 text-white p-6 rounded-2xl shadow-sm">
                    <UIcon name="i-lucide-clock" class="size-8 text-teal-300 mb-3" />
                    <h3 class="font-bold text-lg mb-1">Evening Hours</h3>
                    <p class="text-teal-100 text-xs leading-relaxed">Open Monday through Saturday with convenient afternoon and evening slots.</p>
                  </div>
                </div>
                <div class="space-y-4 pt-6">
                  <div class="bg-white p-6 rounded-2xl shadow-sm border border-stone-200">
                    <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-stone-900 text-lg mb-1">Prime Location</h3>
                    <p class="text-stone-600 text-xs leading-relaxed">Easily accessible in D.H.A Phase 6 Ittehad Commercial Area, Karachi.</p>
                  </div>
                  <div class="bg-stone-200 p-4 rounded-2xl flex items-center justify-center text-stone-500 font-medium text-sm text-center">
                    Trusted Family Dentistry
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
              Our Dental Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Comprehensive dental care for the whole family.
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Reviewers and patients frequently highlight our expertise in preventative, restorative, and family dental procedures.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200 hover:border-teal-500 transition-all group">
              <div class="size-12 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900 mb-3">Root Canal Treatments</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Expert root canal procedures performed with precision. Patients frequently note our efficient single-sitting approach designed for comfort and minimal pain.
              </p>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200 hover:border-teal-500 transition-all group">
              <div class="size-12 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900 mb-3">Fillings & Dental Restorations</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Durable tooth-colored fillings and restorative treatments to repair cavities, relieve sudden tooth pain, and restore natural function.
              </p>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-200 hover:border-teal-500 transition-all group">
              <div class="size-12 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900 mb-3">Family & Pediatric Dentistry</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Patient, friendly care for patients of all ages, including young children. We specialize in making routine checkups, scaling, and cleanings comfortable and anxiety-free.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
                Why Patients Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                Trusted care built on years of consistency.
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Our patients highlight our commitment to genuine advice, transparent communication, and consistently painless procedures over decades of practice.
              </p>
              <div>
                <UButton to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-xl">
                  Schedule Consultation
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs space-y-3">
                <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-heart" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Painless Experience</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Multiple reviewers emphasize our gentle technique and comfortable sessions, even for complex treatments.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs space-y-3">
                <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-shield" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Hygienic Environment</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Strict adherence to cleanliness and sterilization standards ensures complete peace of mind for every patient.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs space-y-3">
                <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Genuine Advice</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Honest, trustworthy recommendations tailored precisely to your dental health needs without unnecessary procedures.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs space-y-3">
                <div class="size-10 rounded-lg bg-teal-50 text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-5" />
                </div>
                <h3 class="font-bold text-stone-900 text-lg">Kid-Friendly</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Extremely patient and friendly with children, making pediatric dental visits smooth and stress-free for families.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready for a healthier, brighter smile?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-base sm:text-lg">
            Book your appointment with Dr. Farhan at Smile Savers today. Experience professional, gentle care in Karachi.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <UButton to="#contact" size="xl" class="bg-white text-teal-900 hover:bg-teal-50 font-bold px-8 py-4 rounded-xl shadow-md transition-all">
              Book Appointment Now
            </UButton>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 px-8 py-4 bg-teal-800 hover:bg-teal-900 text-white font-semibold rounded-xl transition-all border border-teal-600">
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ b.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-3">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
                Patient Feedback
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                Selected reviews from our patients.
              </h2>
            </div>
            <div class="flex items-center gap-4 bg-stone-50 p-4 rounded-2xl border border-stone-200">
              <div class="text-3xl font-black text-stone-900">{{ b?.review_rating || '4.9' }}</div>
              <div>
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <p class="text-xs text-stone-500 mt-0.5 font-medium">Based on {{ b?.review_count || 64 }} Google reviews</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in reviewsList" :key="review.review_id || index" class="bg-stone-50 p-6 rounded-2xl border border-stone-200 flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-stone-400 font-medium">{{ review.When || 'Recently' }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200/60">
                <img 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name || 'Patient'" 
                  class="size-10 rounded-full object-cover"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="size-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm">
                  {{ (review.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <h4 class="font-bold text-stone-900 text-sm">{{ review.Name || 'Verified Patient' }}</h4>
                  <span class="text-xs text-stone-500 block">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
              Clinic Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              Visit us during our operational hours or book your appointment in advance.
            </p>
          </div>

          <div class="bg-white rounded-2xl shadow-sm border border-stone-200 overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div 
                v-for="day in daysOrder" 
                :key="day"
                class="flex items-center justify-between p-4 sm:px-6 transition-colors"
                :class="{ 'bg-teal-50/60 font-semibold': todayDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-stone-900">{{ day }}</span>
                  <span v-if="todayDayName === day" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full">Today</span>
                </div>
                <div class="text-stone-600 text-sm">
                  <span v-if="hoursMap[day] && hoursMap[day].length">
                    {{ hoursMap[day].join(', ') }}
                  </span>
                  <span v-else class="text-stone-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Clinic Location & Directions
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              {{ b?.address || '36 Khayaban-e-Nishat, D.H.A Phase 6 Ittehad Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 items-start">
            <div class="lg:col-span-1 bg-stone-50 p-6 rounded-2xl border border-stone-200 space-y-6">
              <div class="space-y-2">
                <h3 class="font-bold text-stone-900 text-lg">Smile Savers</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  {{ b?.complete_address?.street || '36 Khayaban-e-Nishat' }}<br>
                  {{ b?.complete_address?.borough || 'D.H.A Phase 6' }}<br>
                  {{ b?.complete_address?.city || 'Karachi' }}, {{ b?.complete_address?.postal_code || '75500' }}
                </p>
              </div>

              <div class="space-y-3 pt-4 border-t border-stone-200">
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-3 text-stone-700 hover:text-(--brand) font-medium text-sm">
                  <div class="size-8 rounded-lg bg-teal-100 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <span>{{ b.phone }}</span>
                </a>
                <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 text-stone-700 hover:text-(--brand) font-medium text-sm">
                  <div class="size-8 rounded-lg bg-teal-100 text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-map" class="size-4" />
                  </div>
                  <span>Open in Google Maps</span>
                </a>
              </div>

              <div class="pt-4">
                <UButton :to="b?.link || 'https://www.google.com/maps'" target="_blank" rel="noopener noreferrer" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl">
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-2 h-96 rounded-2xl overflow-hidden border border-stone-200 shadow-sm bg-stone-100">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=16&output=embed`"
                title="Smile Savers Location Map"
              ></iframe>
              <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                <div class="text-center space-y-2">
                  <UIcon name="i-lucide-map-pin" class="size-10 mx-auto" />
                  <p class="text-sm font-medium">Map location available via Google Maps link</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600">
              Find answers to common questions about our dental clinic, opening hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs group">
              <summary class="font-bold text-stone-900 cursor-pointer flex items-center justify-between">
                <span>Where is Smile Savers located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at 36 Khayaban-e-Nishat, D.H.A Phase 6 Ittehad Commercial Area Phase 6 Defence Housing Authority, Karachi, 75500, Pakistan.
              </p>
            </details>

            <details class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs group">
              <summary class="font-bold text-stone-900 cursor-pointer flex items-center justify-between">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open Monday through Friday from 4 PM to 8 PM, and Saturdays from 10 AM to 5 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs group">
              <summary class="font-bold text-stone-900 cursor-pointer flex items-center justify-between">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at +92 321 9293914 or by filling out the contact form on this page.
              </p>
            </details>

            <details class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs group">
              <summary class="font-bold text-stone-900 cursor-pointer flex items-center justify-between">
                <span>Is the clinic wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Yes, Smile Savers features a wheelchair accessible entrance and a wheelchair accessible restroom to ensure comfort for all patients.
              </p>
            </details>

            <details class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs group">
              <summary class="font-bold text-stone-900 cursor-pointer flex items-center justify-between">
                <span>Do you treat children?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Yes! Reviewers frequently highlight our friendly and patient approach with children, ensuring comfortable pediatric dental checkups and treatments.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 bg-(--brand-soft) text-(--brand-ink) px-3 py-1 rounded-full text-xs font-semibold">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                Book your visit or send an enquiry.
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Have questions about our dental treatments or need to schedule an appointment? Reach out to us via phone or use our contact form.
              </p>

              <div class="space-y-4 pt-4">
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-4 p-4 rounded-2xl bg-stone-50 border border-stone-200 hover:border-teal-500 transition-colors">
                  <div class="size-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 font-medium block">Phone Number</span>
                    <span class="text-stone-900 font-bold text-base">{{ b.phone }}</span>
                  </div>
                </a>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-stone-50 border border-stone-200">
                  <div class="size-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-stone-500 font-medium block">Address</span>
                    <span class="text-stone-900 font-medium text-sm">36 Khayaban-e-Nishat, D.H.A Phase 6, Karachi</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-stone-50 p-8 rounded-2xl border border-stone-200 shadow-sm">
              <form @submit.prevent="submitForm" class="space-y-6">
                <div>
                  <h3 class="text-xl font-bold text-stone-900 mb-1">Send us a message</h3>
                  <p class="text-stone-600 text-sm">Fill out the form below to prepare your message.</p>
                </div>

                <!-- Hidden Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-stone-700">Full Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your name" 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden bg-white text-stone-900 text-sm"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-stone-700">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden bg-white text-stone-900 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-stone-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 1234567" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden bg-white text-stone-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-stone-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="How can we help you with your dental care?" 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden bg-white text-stone-900 text-sm"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full sm:w-auto px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-md transition-all justify-center cursor-pointer disabled:opacity-50"
                  >
                    Send Message via Email App
                  </button>
                  <p class="text-xs text-stone-500 mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="{ 'bg-teal-50 text-teal-900 border border-teal-200': formStatus === 'success', 'bg-red-50 text-red-900 border border-red-200': formStatus === 'error' }">
                  {{ formMessage }}
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-300 pt-16 pb-12 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4 md:col-span-1">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-teal-500/20 flex items-center justify-center text-teal-400 font-bold">
                <UIcon name="i-lucide-activity" class="size-5" />
              </div>
              <span class="text-lg font-bold text-white tracking-tight">Smile Savers</span>
            </div>
            <p class="text-xs text-stone-400 leading-relaxed">
              Professional dental clinic in Karachi providing expert family dental care, root canals, and restorative treatments.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Contact Info</h4>
            <ul class="space-y-2 text-xs text-stone-400">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a></li>
              <li>36 Khayaban-e-Nishat, D.H.A Phase 6, Karachi</li>
              <li v-if="b?.link"><a :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white underline">View on Google Maps</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Hours Summary</h4>
            <p class="text-xs text-stone-400 leading-relaxed">
              Mon–Fri: 4–8 PM<br>
              Sat: 10 AM–5 PM<br>
              Sun: Closed
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} Smile Savers. All rights reserved.</p>
          <div class="flex items-center gap-4 mt-4 sm:mt-0">
            <span>Dental Clinic in Karachi, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-3 shadow-lg">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 bg-stone-100 hover:bg-stone-200 text-stone-900 font-semibold rounded-xl text-sm transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton to="#contact" class="flex-1 justify-center py-3 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl text-sm">
        Book Visit
      </UButton>
    </div>

  </div>
</template>
