
<template>
  <div class="bg-gray-100 w-[100vw] h-[100vh]">
    <Navbar/>
    <router-view/>
    <Footer/>
  </div>
</template>

<script setup>
import Footer from './components/Footer.vue';
import Navbar from './components/Navbar.vue';

</script>

<style scoped></style>
