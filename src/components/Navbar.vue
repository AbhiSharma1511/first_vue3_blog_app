<template>
  <nav class="bg-blue-600 text-white shadow-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-16 items-center">
        <!-- Logo -->
        <div class="flex-shrink-0 text-2xl font-bold">
          MyBlog
        </div>

        <!-- Links -->
        <div class="hidden md:flex space-x-6">
          <router-link to="/" class="hover:text-gray-200">Home</router-link>
          <router-link to="/about" class="hover:text-gray-200">About</router-link>
          <router-link to="/blog" class="hover:text-gray-200">Blog</router-link>
          <router-link to="/contact" class="hover:text-gray-200">Contact</router-link>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <button @click="toggleMenu" class="focus:outline-none">
            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Menu -->
    <div v-if="isOpen" class="md:hidden bg-blue-700">
      <router-link to="/" class="block px-4 py-2 hover:bg-blue-500">Home</router-link>
      <router-link to="/about" class="block px-4 py-2 hover:bg-blue-500">About</router-link>
      <router-link to="/blog" class="block px-4 py-2 hover:bg-blue-500">Blog</router-link>
      <router-link to="/contact" class="block px-4 py-2 hover:bg-blue-500">Contact</router-link>
    </div>
  </nav>
</template>

<script>
export default {
  name: "Navbar",
  data() {
    return {
      isOpen: false
    }
  },
  methods: {
    toggleMenu() {
      this.isOpen = !this.isOpen;
    }
  }
}
</script>
