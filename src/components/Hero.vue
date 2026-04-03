<template>
  <section class="relative bg-white overflow-hidden py-16 md:py-24 lg:py-32">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
        <div class="animate-fade-in-up flex flex-col justify-center text-center lg:text-left">
          <div class="mb-6 flex justify-center lg:justify-start">
            <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-brand-green/10 text-brand-green text-sm font-semibold">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
              Méthode Express
            </span>
          </div>
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 leading-[1.15] tracking-tight mb-6">
            Créez des visuels professionnels en 
            <span class="text-brand-orange">5 minutes</span> et boostez vos ventes sur 
            <span class="text-brand-green">Instagram & WhatsApp</span>
          </h1>
          <p class="text-lg sm:text-xl text-gray-600 mb-10 max-w-2xl mx-auto lg:mx-0 font-light">
            Plus de <strong class="font-semibold text-gray-900">2 000 entrepreneurs camerounais</strong> ont déjà transformé leur communication.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 sm:gap-6">
            <PaymentModal />
            <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-brand-yellow/15 border border-brand-yellow/30 text-gray-800 text-sm font-semibold whitespace-nowrap">
              <svg class="w-5 h-5 text-brand-yellow drop-shadow-sm" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M5 9V7a5 5 0 0110 0v2a2 2 0 012 2v5a2 2 0 01-2 2H5a2 2 0 01-2-2v-5a2 2 0 012-2zm8-2v2H7V7a3 3 0 016 0z" clip-rule="evenodd" />
              </svg>
              Accès instantané
            </div>
          </div>
        </div>
        <div class="animate-fade-in-up animation-delay-200 relative lg:ml-8 mt-8 lg:mt-0">
          <div class="relative w-full aspect-4/3 sm:aspect-video lg:aspect-4/5 rounded-4xl bg-linear-to-tr from-brand-orange to-brand-yellow shadow-2xl shadow-brand-orange/20 flex items-center justify-center overflow-hidden transform transition-transform duration-500 hover:scale-[1.02] group">
            <div class="absolute inset-4 sm:inset-6 md:inset-8 bg-white/20 backdrop-blur-md rounded-2xl border border-white/50 flex flex-col items-center justify-center text-white transition-all duration-300 group-hover:bg-white/30">
              <svg class="w-20 h-20 mb-4 opacity-90 drop-shadow-md" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
              <span class="text-3xl font-extrabold tracking-wider drop-shadow-md">VISUEL</span>
              <span class="text-lg font-medium opacity-90 mt-2">Votre mockup ici</span>
            </div>
          </div>
          <div class="absolute -top-12 -right-12 w-40 h-40 bg-brand-orange/20 rounded-full blur-3xl -z-10"></div>
          <div class="absolute -bottom-10 -left-10 w-48 h-48 bg-brand-green/15 rounded-full blur-3xl -z-10"></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import PaymentModal from './PaymentModal.vue';

</script>

<style>
@keyframes fadeInUp { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: translateY(0); } }
.animate-fade-in-up { opacity: 0; animation: fadeInUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
.animation-delay-200 { animation-delay: 0.2s; }
</style>