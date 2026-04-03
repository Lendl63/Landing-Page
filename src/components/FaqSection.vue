<template>
  <section class="py-16 md:py-24 bg-white">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <div class="w-16 h-16 bg-brand-yellow/10 text-brand-yellow rounded-2xl flex items-center justify-center mx-auto mb-6">
          <MessageCircleQuestion class="w-8 h-8" stroke-width="1.5" />
        </div>
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 tracking-tight">
          Questions Fréquentes
        </h2>
      </div>
      <div class="space-y-4">
        <div v-for="(faq, index) in faqs" :key="index" class="border border-gray-100 rounded-2xl bg-gray-50 overflow-hidden transition-colors duration-300 hover:border-brand-green/30 cursor-pointer" @click="toggleFaq(index)">
          <button class="w-full px-6 py-5 flex items-center justify-between text-left focus:outline-none">
            <span class="font-semibold text-gray-900 text-lg pr-4">{{ faq.question }}</span>
            <ChevronDown class="w-5 h-5 text-brand-green shrink-0 transition-transform duration-300" :class="{ 'rotate-180': activeIndex === index }" />
          </button>
          <div class="grid transition-[grid-template-rows,opacity] duration-300 ease-in-out" :class="activeIndex === index ? 'grid-rows-[1fr] opacity-100' : 'grid-rows-[0fr] opacity-0'">
            <div class="overflow-hidden">
              <div class="px-6 pb-5 text-gray-600 leading-relaxed">
                {{ faq.answer }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import { ChevronDown, MessageCircleQuestion } from 'lucide-vue-next'

const faqs = [
  {
    question: 'Est-ce compatible avec Canva gratuit ?',
    answer: 'Oui, tous nos templates sont 100% compatibles avec la version gratuite de Canva. Vous n\'avez pas besoin de payer un abonnement Canva Pro pour les utiliser et les personnaliser.'
  },
  {
    question: 'Comment je reçois le pack ?',
    answer: 'Immédiatement par email ! Dès la validation de votre paiement (par MoMo, Orange Money ou Wave), vous recevez un accès automatique contenant les liens directs vers vos templates et vos bonus.'
  },
  {
    question: 'Puis-je revendre les templates ?',
    answer: 'Vous bénéficiez d\'un droit d\'usage personnel et commercial limité. Cela signifie que vous pouvez les utiliser pour votre propre business ou pour créer des visuels pour vos clients, mais la revente directe des templates (tels quels) est interdite.'
  }
]

const activeIndex = ref(0)

const toggleFaq = (index) => {
  activeIndex.value = activeIndex.value === index ? null : index
}
</script>

<style></style>