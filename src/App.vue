<script setup lang="ts">
import FaqSection from './components/FaqSection.vue';
import Footer from './components/Footer.vue';
import Hero from './components/Hero.vue';
import ProblemSection from './components/ProblemSection.vue';
import PackDetails from './components/PackDetails.vue';

</script>

<template>
  <div class="min-h-screen flex flex-col font-sans bg-gray-50 text-gray-900 selection:bg-brand-yellow/30">
    <main class="grow">
      <Hero />
      <ProblemSection />
      <PackDetails />
      <FaqSection />
    </main>
    <Footer />
  </div>
</template>

<style scoped>

</style>
