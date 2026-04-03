<template>
  <footer class="bg-gray-900 py-12 border-t border-gray-800">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col items-center">
      <a href="https://wa.me/237XXXXXXXX" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-[#25D366]/10 text-[#25D366] hover:bg-[#25D366]/20 transition-colors border border-[#25D366]/20 mb-10 font-medium">
        <MessageCircle class="w-5 h-5" stroke-width="2" />
        Une question ? Contactez-nous sur WhatsApp
      </a>
      <div class="flex flex-wrap justify-center gap-6 mb-8 text-sm text-gray-400">
        <a href="#" class="hover:text-white transition-colors">Mentions légales</a>
        <span class="text-gray-700 hidden sm:inline">•</span>
        <a href="#" class="hover:text-white transition-colors">Conditions Générales de Vente (CGV)</a>
        <span class="text-gray-700 hidden sm:inline">•</span>
        <a href="#" class="hover:text-white transition-colors">Politique de confidentialité</a>
      </div>
      <div class="text-center text-gray-500 text-sm">
        <p>&copy; {{ new Date().getFullYear() }} VotreMarque. Tous droits réservés.</p>
        <p class="mt-2 text-xs opacity-60">Design propulsé par des entrepreneurs pour des entrepreneurs.</p>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { MessageCircle } from 'lucide-vue-next'
</script>

<style></style>