<template>
  <div class="bg-gray-50 min-h-screen">
    <!-- Hero Section -->
    <section class="bg-blue-600 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h1 class="text-5xl font-bold mb-4">Welcome to MyBlog</h1>
        <p class="text-lg mb-8">Your source for tutorials, tips, and latest updates in web development.</p>
        <router-link to="/blog" class="bg-white text-blue-600 px-6 py-3 rounded font-semibold hover:bg-gray-100 transition">
          Explore Blog
        </router-link>
      </div>
    </section>

    <!-- Featured Section -->
    <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
      <h2 class="text-3xl font-bold text-gray-800 mb-8 text-center">Featured Posts</h2>
      
      <div class="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <div class="bg-white shadow-md rounded-lg p-6 hover:shadow-xl transition">
          <h3 class="text-xl font-semibold mb-2">Post Title 1</h3>
          <p class="text-gray-600 mb-4">Short description for the first post. Highlight key info to attract readers.</p>
          <router-link to="/blog" class="text-blue-600 font-semibold hover:underline">Read More</router-link>
        </div>
        
        <div class="bg-white shadow-md rounded-lg p-6 hover:shadow-xl transition">
          <h3 class="text-xl font-semibold mb-2">Post Title 2</h3>
          <p class="text-gray-600 mb-4">Short description for the second post. Give a sneak peek of the content.</p>
          <router-link to="/blog" class="text-blue-600 font-semibold hover:underline">Read More</router-link>
        </div>
        
        <div class="bg-white shadow-md rounded-lg p-6 hover:shadow-xl transition">
          <h3 class="text-xl font-semibold mb-2">Post Title 3</h3>
          <p class="text-gray-600 mb-4">Short description for the third post. Encourage readers to click and read.</p>
          <router-link to="/blog" class="text-blue-600 font-semibold hover:underline">Read More</router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: "Home"
}
</script>
