<template>
  <div id="app">
    <NavBar />
    <HeroSection />
    <ProductList />
    <FeaturesSection />
    <ContactSection />
    <FooterSection />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import ProductList from './components/ProductList.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<style>
#app {
  min-height: 100vh;
}
</style>
