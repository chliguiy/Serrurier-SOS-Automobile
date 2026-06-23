<template>
  <div id="app">
    <NavBar />
    <main>
      <HeroSection />
      <AboutSection />
      <ServicesSection />
      <MaisonSection />
      <AdvantagesSection />
      <ZonesSection />
      <FaqSection />
      <ContactSection />
    </main>
    <FooterSection />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import MaisonSection from './components/MaisonSection.vue'
import AdvantagesSection from './components/AdvantagesSection.vue'
import ZonesSection from './components/ZonesSection.vue'
import FaqSection from './components/FaqSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style>
#app {
  min-height: 100vh;
}
</style>
