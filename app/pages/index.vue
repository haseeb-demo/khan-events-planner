<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Khan Events Planner",
  category: "Event planner",
  address: "G-11 Markaz G-11, Islamabad, 56000, Pakistan",
  phone: "+92 333 5512154",
  latitude: 33.6690161,
  longitude: 72.99793489999999,
  place_id: "ChIJp_Qko4KV3zgRbn4SIXVQr_c",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeXHQ68aElN262W-PrK1TInHGvei8ytRY1adDB2Ox0YukhI99c_b6hl-S0dJC-pIL2acwVN7ATH4__15TepJXAYgadcCVDN8duVygCzsiWhpquPALqSdapvao_ynn5JAfiPUKg=w1200-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  }
}

const theme = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional event planning services in G-11 Markaz, Islamabad. Contact Khan Events Planner at ${business.phone} for your event needs.`,
  ogTitle: `${business.title} | ${business.category} in Islamabad`,
  ogDescription: `Professional event planning services in G-11 Markaz, Islamabad. Contact Khan Events Planner at ${business.phone}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Contact', href: '#contact' }
]

const formatPhone = (p: string) => p.replace(/\s+/g, '')
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900" :style="theme">
    <header class="sticky top-0 z-50 border-b border-zinc-200 bg-white/95 backdrop-blur">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-6 py-4">
        <a href="#home" class="text-xl font-bold tracking-tight text-zinc-950">{{ business.title }}</a>
        
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.name }}</a>
          <a :href="`tel:${formatPhone(business.phone)}`" class="rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white hover:bg-(--brand-dark) motion-reduce:transition-none">Call Now</a>
        </div>

        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu" aria-controls="mobile-menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden border-t border-zinc-100 bg-white p-6 space-y-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" class="block text-lg font-medium" @click="isMobileMenuOpen = false">{{ link.name }}</a>
      </div>
    </header>

    <main id="home" class="scroll-mt-24">
      <section class="mx-auto max-w-7xl px-6 py-16 md:py-24">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-5xl font-extrabold tracking-tighter text-zinc-950 sm:text-6xl">{{ business.title }}</h1>
            <p class="mt-6 text-xl text-zinc-600 leading-relaxed max-w-lg">
              Professional {{ business.category.toLowerCase() }} services dedicated to making your special occasions seamless and memorable in the heart of Islamabad.
            </p>
            <div class="mt-10 flex flex-wrap gap-4">
              <a :href="`tel:${formatPhone(business.phone)}`" class="rounded-lg bg-(--brand) px-8 py-3 font-semibold text-white hover:bg-(--brand-dark) motion-reduce:transition-none">Call Now</a>
              <a href="#contact" class="rounded-lg bg-zinc-100 px-8 py-3 font-semibold hover:bg-zinc-200">View Contact</a>
            </div>
          </div>
          <div class="relative rounded-2xl overflow-hidden aspect-[4/3] bg-zinc-100">
            <img 
              :src="business.thumbnail" 
              :alt="`${business.title} - ${business.category}`" 
              class="object-cover w-full h-full"
              loading="eager"
              fetchpriority="high"
              referrerpolicy="no-referrer"
              @error="(e) => (e.target as HTMLImageElement).parentElement?.classList.add('hidden')"
            />
          </div>
        </div>
      </section>

      <section id="contact" class="mx-auto max-w-7xl px-6 py-16 scroll-mt-24">
        <div class="bg-(--brand-soft) rounded-2xl p-8 md:p-12">
          <h2 class="text-3xl font-bold tracking-tight text-zinc-950">Get in Touch</h2>
          <div class="mt-10 grid md:grid-cols-2 gap-8">
            <div class="space-y-6">
              <div class="flex items-start gap-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink) mt-1" />
                <div>
                  <h3 class="font-semibold text-zinc-950">Address</h3>
                  <p class="text-zinc-600 mt-1">{{ business.address }}</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink) mt-1" />
                <div>
                  <h3 class="font-semibold text-zinc-950">Phone</h3>
                  <a :href="`tel:${formatPhone(business.phone)}`" class="block text-zinc-600 mt-1 hover:text-(--brand-ink)">{{ business.phone }}</a>
                </div>
              </div>
            </div>
            
            <div class="rounded-xl overflow-hidden h-64 md:h-full min-h-[250px]">
              <iframe 
                width="100%" 
                height="100%" 
                style="border:0" 
                loading="lazy" 
                allowfullscreen 
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`">
              </iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-zinc-200 mt-16">
      <div class="mx-auto max-w-7xl px-6 py-8 text-center text-sm text-zinc-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>
