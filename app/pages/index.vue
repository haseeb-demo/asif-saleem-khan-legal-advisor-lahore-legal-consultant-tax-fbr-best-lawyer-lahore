<script setup lang="ts">
/**
 * Asif Saleem Khan - Legal Advisor Lahore | Professional Landing Page
 * Nuxt 4 + Tailwind CSS v4 + Nuxt UI
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Normalization Helpers
const clean = (val: unknown): string => typeof val === 'string' ? val.trim() : ''
const isVal = (val: unknown): boolean => !!clean(val) && clean(val).toLowerCase() !== 'n/a'

const b = computed(() => {
  const d = live.value || {}
  return {
    title: clean(d.title) || 'Asif Saleem Khan',
    category: clean(d.category) || 'Legal Services',
    phone: clean(d.phone),
    email: Array.isArray(d.emails) && d.emails[0] ? clean(d.emails[0]) : '',
    address: d.complete_address || {},
    fullAddress: clean(d.address),
    hours: d.open_hours || {},
    lat: Number.isFinite(Number(d.latitude)) ? Number(d.latitude) : null,
    lng: Number.isFinite(Number(d.longtitude || d.longitude)) ? Number(d.longtitude || d.longitude) : null,
    website: clean(d.web_site),
    images: Array.isArray(d.images) ? d.images : [],
    thumbnail: clean(d.thumbnail),
    reviews: Array.isArray(d.user_reviews_extended || d.user_reviews) ? (d.user_reviews_extended || d.user_reviews) : []
  }
})

// 3. Layout & UI State
definePageMeta({ colorMode: 'light' })
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]

  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && isMenuOpen.value) isMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Expertise', href: '#expertise' },
  { name: 'Location', href: '#location' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Contact', href: '#contact' }
]

// 4. Branding & SEO
const brandColor = {
  primary: '#0f172a', // Midnight Navy
  dark: '#020617',
  soft: '#f8fafc',
  ink: '#1e293b'
}

const seoTitle = computed(() => {
  const city = b.value.address.city || 'Lahore'
  return `${b.value.title} | Legal Advisor & Tax Consultant in ${city}`
})

const seoDesc = `Professional legal advisor and tax consultant in Lahore. Specializing in FBR matters, civil litigation, and corporate legal consultancy. Open 24/7 for expert advocacy.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address.street,
      addressLocality: b.value.address.city,
      postalCode: b.value.address.postal_code,
      addressCountry: b.value.address.country || 'PK'
    },
    telephone: b.value.phone,
    openingHoursSpecification: [{ dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }]
  })
])

// 5. Actions
const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) return

  const subject = encodeURIComponent(`Legal Inquiry from ${form.name}`)
  const body = encodeURIComponent(
    `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'N/A'}\n\nMessage:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.email || 'asifsaleemkhan@example.com'}?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.fullAddress)}`
})

// Expertise Items (Tier 1 & 2 Logic)
const expertise = [
  {
    title: 'FBR & Tax Consultancy',
    desc: 'Expert guidance on Federal Board of Revenue compliance, income tax filing, and sales tax registrations for individuals and corporate entities.',
    icon: 'i-lucide-calculator'
  },
  {
    title: 'Civil Litigation',
    desc: 'Comprehensive legal representation in civil courts, focusing on property disputes, contractual disagreements, and family law matters.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Legal Advisory',
    desc: 'Strategic legal counsel for businesses and high-net-worth individuals, ensuring all operations remain within the legal framework of Pakistan.',
    icon: 'i-lucide-briefcase'
  },
  {
    title: 'Corporate Services',
    desc: 'Handling business registrations, partnership deeds, and legal documentation to safeguard your professional interests in Lahore.',
    icon: 'i-lucide-building-2'
  }
]
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-slate-200"
    :style="{ 
      '--brand': brandColor.primary, 
      '--brand-dark': brandColor.dark, 
      '--brand-soft': brandColor.soft, 
      '--brand-ink': brandColor.ink 
    }"
  >
    <!-- Skip to content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 shadow-md rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-20">
        <div class="flex items-center">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
            Asif Saleem <span class="font-light text-slate-500">Khan</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center space-x-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone}`" 
            icon="i-lucide-phone"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-lg shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <div class="md:hidden">
          <UButton 
            variant="ghost" 
            color="neutral" 
            :icon="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
            @click="isMenuOpen = !isMenuOpen"
            aria-label="Toggle Menu"
            :aria-expanded="isMenuOpen"
          />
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
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-2">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-lg">
              {{ link.name }}
            </a>
            <div class="pt-4 px-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" block class="bg-(--brand) text-white h-12">
                Call: {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 text-pretty">
            <UBadge variant="subtle" color="primary" class="mb-4 bg-blue-50 text-blue-700 px-3 py-1 text-xs uppercase tracking-widest font-semibold border-none">
              {{ b.category }}
            </UBadge>
            <h1 class="text-4xl md:text-5xl lg:text-6xl font-extrabold text-slate-900 leading-tight mb-6">
              Expert Legal Advocacy & <span class="text-blue-600">Tax Consultancy</span> in Lahore
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed max-w-xl">
              Dedicated to providing 24/7 legal solutions and FBR tax advisory for individuals and businesses in Gulberg II. Navigating Pakistan's legal landscape with integrity and precision.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 px-8 rounded-xl font-bold shadow-lg">
                Book a Consultation
              </UButton>
              <UButton :to="directionsUrl" variant="outline" size="xl" class="border-slate-200 text-slate-700 h-14 px-8 rounded-xl font-bold hover:bg-slate-50">
                Get Directions
              </UButton>
            </div>
            
            <div class="mt-12 flex items-center gap-6">
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900">24/7</span>
                <span class="text-xs text-slate-500 uppercase tracking-tighter">Availability</span>
              </div>
              <div class="w-px h-8 bg-slate-200"></div>
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-slate-900">FBR</span>
                <span class="text-xs text-slate-500 uppercase tracking-tighter">Certified Tax Advisory</span>
              </div>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-slate-100/50 rounded-[2rem] -rotate-1 group-hover:rotate-0 transition-transform duration-500"></div>
            <img 
              src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200" 
              alt="Professional legal advisory environment"
              width="600"
              height="800"
              loading="eager"
              fetchpriority="high"
              referrerpolicy="no-referrer"
              class="relative rounded-3xl shadow-2xl w-full h-[500px] object-cover"
            />
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden md:block">
              <div class="flex items-center gap-4">
                <div class="bg-green-100 p-2 rounded-full">
                  <UIcon name="i-lucide-check-circle-2" class="w-6 h-6 text-green-600" />
                </div>
                <div>
                  <p class="font-bold text-slate-900">Always Accessible</p>
                  <p class="text-sm text-slate-500">Gulberg II, Lahore</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Expertise / Services -->
      <section id="expertise" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Comprehensive Legal Expertise</h2>
            <p class="text-lg text-slate-600">From complex tax filings to civil disputes, we provide actionable legal strategies tailored to the unique regulatory environment of Pakistan.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="item in expertise" :key="item.title" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 bg-blue-50 rounded-xl flex items-center justify-center mb-6">
                <UIcon :name="item.icon" class="w-6 h-6 text-blue-600" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">{{ item.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ item.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Values -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <img 
                src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=1000" 
                alt="Expert legal consultation Lahore"
                width="800"
                height="600"
                class="rounded-3xl shadow-xl aspect-video object-cover"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Professional Counsel You Can Depend On</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  Based in the heart of Gulberg II, Asif Saleem Khan offers premium legal consultancy services across Lahore. We understand that legal issues can be daunting, which is why we maintain a high standard of accessibility and clear communication.
                </p>
                <p>
                  Our practice is built on trust, confidentiality, and professional integrity. We specialize in helping clients navigate the complexities of FBR registrations, ensuring that your tax matters are handled efficiently and in full compliance with local laws.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-2 gap-6">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-shield-check" class="w-6 h-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-800">Reliable Representation</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="w-6 h-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-800">24/7 Legal Support</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-800">Lahore Central Office</span>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-landmark" class="w-6 h-6 text-blue-600 shrink-0" />
                  <span class="font-semibold text-slate-800">FBR & Tax Expert</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl md:text-4xl font-bold mb-6">Need Immediate Legal Advice?</h2>
          <p class="text-xl text-blue-100 mb-10">Our legal experts are available around the clock to address your urgent tax and legal concerns.</p>
          <div class="flex flex-wrap justify-center gap-4">
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" class="bg-white text-(--brand) hover:bg-blue-50 h-14 px-10 rounded-xl font-bold">
              Call Now: {{ b.phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Office</h2>
              <p class="text-lg text-slate-600 mb-10">Conveniently located in Canal Park, Gulberg II, our office is easily accessible for in-person consultations throughout Lahore.</p>
              
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="shrink-0 w-12 h-12 bg-slate-100 rounded-xl flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-slate-600" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 mb-1">Address</h3>
                    <p class="text-slate-600 leading-relaxed">{{ b.fullAddress || '35-C Canal Park, Sharif Colony, Gulberg II, Lahore' }}</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="shrink-0 w-12 h-12 bg-slate-100 rounded-xl flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="w-6 h-6 text-slate-600" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-slate-900 mb-2">Consultation Hours</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm">
                      <div v-for="(range, day) in b.hours" :key="day" class="flex justify-between py-1 border-b border-slate-50" :class="{'text-blue-600 font-bold': today === day}">
                        <span>{{ day }}</span>
                        <span class="text-slate-500">{{ range[0] || 'Closed' }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              
              <div class="mt-10">
                <UButton :to="directionsUrl" size="lg" icon="i-lucide-navigation" class="bg-slate-900 text-white rounded-xl px-6">
                  Get Precise Directions
                </UButton>
              </div>
            </div>

            <div class="h-[400px] lg:h-auto min-h-[400px] bg-slate-100 rounded-3xl overflow-hidden shadow-inner border border-slate-200">
              <iframe 
                v-if="b.lat && b.lng"
                width="100%" 
                height="100%" 
                style="border:0" 
                loading="lazy" 
                allowfullscreen 
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.lat},${b.lng}&zoom=16`"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map" class="w-12 h-12 text-slate-300 mb-4" />
                <p class="text-slate-500">Map view available via external link</p>
                <UButton :to="directionsUrl" variant="ghost" class="mt-2">View on Google Maps</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Legal & Tax FAQ</h2>
          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100" open>
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>What tax services do you provide for FBR?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We handle the complete tax lifecycle, including new NTN registrations, active tax payer list (ATL) inclusion, monthly and annual tax filing, and responding to FBR notices.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>Are you available for urgent legal matters at night?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, our office is registered as open 24 hours to accommodate urgent legal inquiries, document preparation, and immediate consultancy needs in Lahore.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>Where is your legal consultancy office located?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We are located at 35-C Canal Park, Sharif Colony, in Gulberg II, Lahore. This central location allows us to serve clients across the city effectively.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl shadow-sm border border-slate-100">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none">
                <span>Do you handle corporate legal documentation?</span>
                <UIcon name="i-lucide-chevron-down" class="w-5 h-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, we assist with partnership deeds, company incorporation, legal contracts, and general corporate advisory to ensure your business interests are legally protected.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Contact Our Office</h2>
              <p class="text-lg text-slate-600 mb-10">Whether you require tax consultancy or legal representation, our team is ready to assist. Use the form below or contact us directly via phone.</p>
              
              <div class="space-y-6">
                <div v-if="b.phone" class="flex items-center gap-4 text-lg">
                  <div class="w-10 h-10 rounded-full bg-blue-50 flex items-center justify-center text-blue-600">
                    <UIcon name="i-lucide-phone" />
                  </div>
                  <a :href="`tel:${b.phone}`" class="font-bold hover:text-blue-600">{{ b.phone }}</a>
                </div>
                <div class="flex items-center gap-4 text-lg">
                  <div class="w-10 h-10 rounded-full bg-blue-50 flex items-center justify-center text-blue-600">
                    <UIcon name="i-lucide-mail" />
                  </div>
                  <span class="text-slate-600">{{ b.email || 'asifsaleemkhan@example.pk' }}</span>
                </div>
              </div>
            </div>

            <div class="bg-white border border-slate-200 rounded-3xl p-8 shadow-xl">
              <form v-if="formStatus !== 'success'" @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-1">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required placeholder="John Doe" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none transition-all" />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-1">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required placeholder="john@example.com" class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none transition-all" />
                  </div>
                </div>

                <div>
                  <label for="phone_input" class="block text-sm font-bold text-slate-700 mb-1">Phone Number (Optional)</label>
                  <input id="phone_input" v-model="form.phone" type="tel" placeholder="+92 ..." class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none transition-all" />
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-1">Legal Inquiry *</label>
                  <textarea id="message" v-model="form.message" rows="4" required placeholder="Briefly describe your legal or tax situation..." class="w-full p-4 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none transition-all"></textarea>
                </div>

                <div class="bg-slate-50 p-4 rounded-xl border border-slate-100">
                  <p class="text-xs text-slate-500 leading-relaxed">
                    <strong>Note:</strong> This form will prepare an email in your default application. You must click "Send" in your email client to complete the inquiry.
                  </p>
                </div>

                <UButton 
                  type="submit" 
                  block 
                  size="xl" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl font-bold shadow-lg"
                >
                  Prepare Enquiry
                </UButton>
              </form>

              <div v-else class="text-center py-12">
                <div class="w-20 h-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="w-10 h-10" />
                </div>
                <h3 class="text-2xl font-bold text-slate-900 mb-4">Enquiry Prepared</h3>
                <p class="text-slate-600 mb-8">Your email application should have opened with your message. If it did not, please send your enquiry directly to <strong>{{ b.email || 'asifsaleemkhan@example.pk' }}</strong>.</p>
                <UButton variant="outline" @click="formStatus = 'idle'">Back to Form</UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-2">
            <h2 class="text-2xl font-bold mb-6">Asif Saleem <span class="font-light text-slate-400">Khan</span></h2>
            <p class="text-slate-400 max-w-sm mb-6">
              Expert Legal Advisory and Tax Consultancy services in Gulberg II, Lahore. Specializing in FBR compliance, civil litigation, and corporate counsel.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" color="neutral" variant="ghost" class="text-white border-white/10" />
              <UButton :to="directionsUrl" icon="i-lucide-map-pin" color="neutral" variant="ghost" class="text-white border-white/10" />
            </div>
          </div>

          <div>
            <h3 class="font-bold text-white mb-6 uppercase tracking-wider text-xs">Quick Links</h3>
            <ul class="space-y-4 text-slate-400">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-white mb-6 uppercase tracking-wider text-xs">Primary Contact</h3>
            <div class="space-y-4 text-slate-400">
              <p>{{ b.fullAddress || 'Gulberg II, Lahore' }}</p>
              <p class="font-bold text-white">{{ b.phone }}</p>
              <p>{{ b.email || 'asifsaleemkhan@example.pk' }}</p>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/10 text-center text-slate-500 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. Licensed under Legal Practitioner Standards of Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] flex gap-3">
      <UButton v-if="b.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" block class="bg-(--brand) text-white h-12 text-sm font-bold">
        Call Now
      </UButton>
      <UButton :to="directionsUrl" icon="i-lucide-navigation" block variant="outline" class="border-slate-200 text-slate-700 h-12 text-sm font-bold">
        Map
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0f172a;
  --brand-dark: #020617;
  --brand-soft: #f8fafc;
  --brand-ink: #1e293b;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom scrollbar for premium feel */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
</template>
