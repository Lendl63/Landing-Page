<template>
  <section class="py-16 md:py-24 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="mb-20 lg:mb-32">
        <div class="text-center max-w-3xl mx-auto mb-12 lg:mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-gray-900 tracking-tight">
            Ce que contient votre <span class="text-brand-green">Pack Ultime</span>
          </h2>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 lg:gap-8">
          <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100 hover:border-brand-green/30 transition-colors flex flex-col items-center text-center">
            <div class="w-14 h-14 rounded-2xl bg-white shadow-sm flex items-center justify-center mb-6 text-brand-green">
              <Instagram class="w-7 h-7" stroke-width="1.5" />
            </div>
            <h3 class="text-4xl font-extrabold text-gray-900 mb-2">80</h3>
            <p class="text-gray-600 font-medium">Templates Instagram & Stories</p>
          </div>
          <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100 hover:border-brand-green/30 transition-colors flex flex-col items-center text-center">
            <div class="w-14 h-14 rounded-2xl bg-white shadow-sm flex items-center justify-center mb-6 text-brand-green">
              <MessageCircle class="w-7 h-7" stroke-width="1.5" />
            </div>
            <h3 class="text-4xl font-extrabold text-gray-900 mb-2">40</h3>
            <p class="text-gray-600 font-medium">Templates WhatsApp Business</p>
          </div>
          <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100 hover:border-brand-orange/30 transition-colors flex flex-col items-center text-center">
            <div class="w-14 h-14 rounded-2xl bg-white shadow-sm flex items-center justify-center mb-6 text-brand-orange">
              <Megaphone class="w-7 h-7" stroke-width="1.5" />
            </div>
            <h3 class="text-4xl font-extrabold text-gray-900 mb-2">20</h3>
            <p class="text-gray-600 font-medium">Templates Publicités & Flyers</p>
          </div>
          <div class="relative bg-brand-yellow/10 rounded-3xl p-8 border-2 border-brand-yellow/40 flex flex-col items-center text-center transform lg:-translate-y-2">
            <span class="absolute -top-4 bg-brand-yellow text-yellow-900 text-xs font-bold px-4 py-1.5 rounded-full uppercase tracking-wider shadow-sm">Inclus</span>
            <div class="w-14 h-14 rounded-2xl bg-white shadow-sm flex items-center justify-center mb-6 text-brand-yellow">
              <Gift class="w-7 h-7 text-yellow-500" stroke-width="1.5" />
            </div>
            <h3 class="text-2xl font-extrabold text-gray-900 mb-2">Bonus</h3>
            <p class="text-gray-800 font-medium">Guide PDF +<br>30 prompts IA</p>
          </div>
        </div>
      </div>
      <div class="bg-brand-green rounded-[2.5rem] p-8 md:p-12 lg:p-16 text-white shadow-2xl shadow-brand-green/20 relative overflow-hidden">
        <div class="absolute top-0 right-0 w-64 h-64 bg-white/5 rounded-full blur-3xl transform translate-x-1/2 -translate-y-1/2"></div>
        <div class="text-center mb-12 lg:mb-16 relative z-10">
          <h2 class="text-3xl md:text-4xl font-bold tracking-tight">Comment ça marche ?</h2>
          <p class="mt-4 text-brand-green-100 text-lg opacity-90">4 étapes simples vers une communication pro</p>
        </div>
        <div class="relative z-10">
          <div class="hidden lg:block absolute top-8 left-[10%] right-[10%] h-0.5 bg-white/20"></div>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-10 lg:gap-6 relative">
            <div class="relative flex flex-col items-center text-center">
              <div class="w-16 h-16 rounded-full bg-brand-orange text-white flex items-center justify-center shadow-lg shadow-brand-orange/30 mb-6 z-10 border-4 border-brand-green">
                <ShoppingCart class="w-6 h-6" stroke-width="2" />
              </div>
              <span class="text-brand-yellow font-bold text-sm mb-2">Étape 1</span>
              <h4 class="text-xl font-semibold">Achetez</h4>
            </div>
            <div class="relative flex flex-col items-center text-center">
              <div class="w-16 h-16 rounded-full bg-brand-orange text-white flex items-center justify-center shadow-lg shadow-brand-orange/30 mb-6 z-10 border-4 border-brand-green">
                <Download class="w-6 h-6" stroke-width="2" />
              </div>
              <span class="text-brand-yellow font-bold text-sm mb-2">Étape 2</span>
              <h4 class="text-xl font-semibold">Recevez</h4>
            </div>
            <div class="relative flex flex-col items-center text-center">
              <div class="w-16 h-16 rounded-full bg-brand-orange text-white flex items-center justify-center shadow-lg shadow-brand-orange/30 mb-6 z-10 border-4 border-brand-green">
                <Palette class="w-6 h-6" stroke-width="2" />
              </div>
              <span class="text-brand-yellow font-bold text-sm mb-2">Étape 3</span>
              <h4 class="text-xl font-semibold">Personnalisez</h4>
            </div>
            <div class="relative flex flex-col items-center text-center">
              <div class="w-16 h-16 rounded-full bg-brand-orange text-white flex items-center justify-center shadow-lg shadow-brand-orange/30 mb-6 z-10 border-4 border-brand-green">
                <TrendingUp class="w-6 h-6" stroke-width="2" />
              </div>
              <span class="text-brand-yellow font-bold text-sm mb-2">Étape 4</span>
              <h4 class="text-xl font-semibold">Vendez</h4>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { Instagram, MessageCircle, Megaphone, Gift, ShoppingCart, Download, Palette, TrendingUp } from 'lucide-vue-next'
</script>

<style></style>