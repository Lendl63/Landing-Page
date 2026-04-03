<template>
  <button @click="isOpen = true" class="w-full sm:w-auto relative group inline-flex items-center justify-center px-8 py-4 lg:py-5 text-lg font-bold text-white transition-all duration-300 bg-brand-orange rounded-2xl hover:bg-orange-600 hover:shadow-2xl hover:shadow-brand-orange/40 hover:-translate-y-1">
    Acheter maintenant à 15 000 FCFA
    <svg class="w-5 h-5 ml-2 transition-transform group-hover:translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3" />
    </svg>
  </button>

  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen" class="fixed inset-0 z-100 flex items-center justify-center p-4 sm:p-6">
        <div class="absolute inset-0 bg-gray-900/60 backdrop-blur-sm transition-opacity" @click="isOpen = false"></div>
        <div class="relative bg-white rounded-4xl w-full max-w-md shadow-2xl overflow-hidden transform transition-all flex flex-col">
          <button @click="isOpen = false" class="absolute top-4 right-4 z-10 w-8 h-8 flex items-center justify-center rounded-full bg-black/10 text-gray-800 hover:bg-black/20 transition-colors">
            <X class="w-5 h-5" stroke-width="2" />
          </button>
          <div class="bg-brand-orange text-white text-center py-4 px-6 relative overflow-hidden">
            <div class="absolute -right-4 -top-4 w-16 h-16 bg-white/20 rounded-full blur-xl"></div>
            <p class="text-sm font-medium text-orange-100 mb-1 uppercase tracking-wider">Offre limitée</p>
            <p class="text-xl md:text-2xl font-extrabold flex items-center justify-center gap-3">15 000 FCFA<span class="text-base font-medium line-through text-orange-200 decoration-orange-300">85 000 FCFA</span></p>
          </div>
          <div class="p-6 md:p-8 grow flex flex-col items-center">
            <h3 class="text-2xl font-bold text-gray-900 text-center mb-2">Finalisez votre commande</h3>
            <p class="text-gray-500 text-center text-sm mb-8">Vous y êtes presque ! Choisissez votre méthode de paiement.</p>
            <button class="w-full relative group flex items-center justify-center gap-3 bg-brand-green text-white font-bold py-4 px-6 rounded-2xl hover:bg-green-700 hover:shadow-lg hover:shadow-brand-green/30 transition-all duration-300 transform hover:-translate-y-0.5 mb-4">
              <Smartphone class="w-6 h-6" stroke-width="2" />
              <span class="text-lg">Payer via Orange Money / MTN</span>
              <ArrowRight class="w-5 h-5 absolute right-6 opacity-0 group-hover:opacity-100 group-hover:translate-x-1 transition-all" stroke-width="2" />
            </button>
            <div class="flex flex-wrap items-center justify-center gap-2 mb-8 w-full">
              <div class="px-3 py-1.5 rounded-lg bg-[#FFCC00] text-[#000000] text-xs font-bold border border-yellow-400/50">MTN MoMo</div>
              <div class="px-3 py-1.5 rounded-lg bg-[#FF6600] text-white text-xs font-bold">Orange Money</div>
              <div class="px-3 py-1.5 rounded-lg bg-[#1CBEFF] text-white text-xs font-bold">Wave</div>
            </div>
            <div class="w-full relative flex items-center justify-center mb-6">
              <div class="absolute inset-0 flex items-center"><div class="w-full border-t border-gray-200"></div></div>
              <div class="relative px-4 bg-white text-sm text-gray-400">Ou</div>
            </div>
            <button class="w-full flex items-center justify-center gap-2 bg-[#25D366]/10 text-[#25D366] font-semibold py-3 px-6 rounded-xl hover:bg-[#25D366]/20 transition-colors border border-[#25D366]/20">
              <MessageCircle class="w-5 h-5" stroke-width="2" /> Aide via WhatsApp
            </button>
          </div>
          <div class="bg-gray-50 py-4 px-6 border-t border-gray-100 flex items-center justify-center text-gray-500 gap-2">
            <ShieldCheck class="w-4 h-4 text-brand-green" stroke-width="2" />
            <span class="text-xs font-medium uppercase tracking-wide">Satisfait ou remboursé 7 jours</span>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref } from 'vue'
import { X, ShieldCheck, Smartphone, MessageCircle, ArrowRight } from 'lucide-vue-next'

const isOpen = ref(false)
</script>

<style>
.modal-enter-active, .modal-leave-active { transition: all 0.3s ease; }
.modal-enter-from, .modal-leave-to { opacity: 0; }
.modal-enter-from .transform { transform: scale(0.95) translateY(20px); }
.modal-leave-to .transform { transform: scale(0.95) translateY(20px); }
</style>