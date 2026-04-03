<template>
  <section class="bg-gray-50 py-16 md:py-24">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4 tracking-tight">
          La création de contenu vous fait perdre <span class="text-brand-orange">du temps et des clients</span> ?
        </h2>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div class="group bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-xl hover:shadow-brand-orange/5 transition-all duration-300 flex flex-col items-center text-center hover:-translate-y-1">
          <div class="w-16 h-16 rounded-2xl bg-brand-orange/10 flex items-center justify-center mb-6 text-brand-orange transition-transform duration-300 group-hover:scale-110">
            <Clock class="w-8 h-8" stroke-width="1.5" />
          </div>
          <h3 class="text-xl font-semibold text-gray-900 leading-snug">
            Heures perdues sur des posts qui ne convertissent pas
          </h3>
        </div>
        <div class="group bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-xl hover:shadow-brand-orange/5 transition-all duration-300 flex flex-col items-center text-center hover:-translate-y-1">
          <div class="w-16 h-16 rounded-2xl bg-brand-orange/10 flex items-center justify-center mb-6 text-brand-orange transition-transform duration-300 group-hover:scale-110">
            <ImageOff class="w-8 h-8" stroke-width="1.5" />
          </div>
          <h3 class="text-xl font-semibold text-gray-900 leading-snug">
            Visuels amateurs qui nuisent à votre crédibilité
          </h3>
        </div>
        <div class="group bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-xl hover:shadow-brand-orange/5 transition-all duration-300 flex flex-col items-center text-center hover:-translate-y-1">
          <div class="w-16 h-16 rounded-2xl bg-brand-orange/10 flex items-center justify-center mb-6 text-brand-orange transition-transform duration-300 group-hover:scale-110">
            <Smartphone class="w-8 h-8" stroke-width="1.5" />
          </div>
          <h3 class="text-xl font-semibold text-gray-900 leading-snug">
            Manque de templates adaptés au marché camerounais et aux paiements MoMo
          </h3>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Clock, ImageOff, Smartphone } from 'lucide-vue-next'
</script>

<style></style>