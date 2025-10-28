<template>
  <div class="min-h-screen bg-black text-white">
    <!-- Navigation -->
    <nav class="sticky top-0 z-50 bg-black/95 backdrop-blur border-b border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="flex items-center gap-2">
            <div class="w-8 h-8 bg-red-600 rounded-lg flex items-center justify-center font-bold">VIP</div>
            <span class="text-xl font-bold">OTT</span>
          </div>
          <div class="hidden md:flex gap-8">
            <a href="#" class="hover:text-red-500 transition">Home</a>
            <a href="#" class="hover:text-red-500 transition">Services</a>
            <a href="#" class="hover:text-red-500 transition">Pricing</a>
            <a href="#" class="hover:text-red-500 transition">Blog</a>
            <a href="#" class="hover:text-red-500 transition">About</a>
            <a href="#" class="hover:text-red-500 transition">Contact</a>
          </div>
          <button class="bg-red-600 hover:bg-red-700 px-6 py-2 rounded-lg font-semibold transition">
            Get Started
          </button>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative py-20 px-4 overflow-hidden">
      <div class="absolute inset-0 bg-gradient-to-b from-red-600/10 to-transparent"></div>
      <div class="max-w-7xl mx-auto relative z-10">
        <div class="text-center mb-12">
          <h1 class="text-5xl md:text-6xl font-bold mb-6 leading-tight">
            Journey with <span class="text-red-500">The best OTT</span> buy the<span class="text-red-500">IPTV</span> for your home
          </h1>
          <p class="text-xl text-gray-400 mb-8 max-w-2xl mx-auto">
            Access thousands of live channels and on-demand content with crystal-clear HD quality
          </p>
        </div>

        <!-- Search Bar -->
        <div class="max-w-2xl mx-auto mb-12">
          <div class="flex gap-2 bg-gray-900 rounded-lg p-2">
            <input
              type="text"
              placeholder="Search channels, movies, or shows..."
              class="flex-1 bg-transparent px-4 py-3 outline-none"
            />
            <button class="bg-red-600 hover:bg-red-700 px-8 py-3 rounded-lg font-semibold transition">
              Search
            </button>
          </div>
        </div>

        <!-- Feature Highlights -->
        <div class="grid md:grid-cols-3 gap-6">
          <div class="bg-gray-900/50 backdrop-blur border border-gray-800 rounded-lg p-6 hover:border-red-500/50 transition">
            <div class="text-3xl mb-3">📺</div>
            <h3 class="text-lg font-semibold mb-2">10,000+ Channels</h3>
            <p class="text-gray-400">Access live TV from around the world</p>
          </div>
          <div class="bg-gray-900/50 backdrop-blur border border-gray-800 rounded-lg p-6 hover:border-red-500/50 transition">
            <div class="text-3xl mb-3">🎬</div>
            <h3 class="text-lg font-semibold mb-2">Movies & Series</h3>
            <p class="text-gray-400">Unlimited on-demand entertainment</p>
          </div>
          <div class="bg-gray-900/50 backdrop-blur border border-gray-800 rounded-lg p-6 hover:border-red-500/50 transition">
            <div class="text-3xl mb-3">⚡</div>
            <h3 class="text-lg font-semibold mb-2">Ultra HD Quality</h3>
            <p class="text-gray-400">Stream in 4K with zero buffering</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Who We Are Section -->
    <section class="py-20 px-4 bg-gray-900/30">
      <div class="max-w-7xl mx-auto">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-4xl font-bold mb-6">Who We Are</h2>
            <p class="text-gray-400 mb-6 leading-relaxed">
              NYLO is a leading IPTV service provider dedicated to delivering premium streaming experiences to millions of users worldwide. With cutting-edge technology and an extensive content library, we bring entertainment to your fingertips.
            </p>
            <div class="grid grid-cols-2 gap-6">
              <div>
                <div class="text-3xl font-bold text-red-500">5M+</div>
                <p class="text-gray-400">Active Users</p>
              </div>
              <div>
                <div class="text-3xl font-bold text-red-500">150+</div>
                <p class="text-gray-400">Countries</p>
              </div>
              <div>
                <div class="text-3xl font-bold text-red-500">99.9%</div>
                <p class="text-gray-400">Uptime</p>
              </div>
              <div>
                <div class="text-3xl font-bold text-red-500">24/7</div>
                <p class="text-gray-400">Support</p>
              </div>
            </div>
          </div>
          <div class="bg-gradient-to-br from-red-600/20 to-transparent rounded-lg p-8 border border-red-500/20">
            <div class="aspect-video bg-gray-800 rounded-lg flex items-center justify-center">
              <span class="text-6xl">▶️</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials Section -->
    <section class="py-20 px-4">
      <div class="max-w-7xl mx-auto">
        <h2 class="text-4xl font-bold mb-12 text-center">What Our Users Say</h2>
        <div class="grid md:grid-cols-3 gap-6">
          <div v-for="testimonial in testimonials" :key="testimonial.id" class="bg-gray-900/50 backdrop-blur border border-gray-800 rounded-lg p-6">
            <div class="flex gap-1 mb-4">
              <span v-for="i in 5" :key="i" class="text-yellow-400">★</span>
            </div>
            <p class="text-gray-300 mb-4">{{ testimonial.text }}</p>
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 bg-red-600 rounded-full"></div>
              <div>
                <p class="font-semibold">{{ testimonial.author }}</p>
                <p class="text-sm text-gray-400">{{ testimonial.role }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="py-20 px-4 bg-gradient-to-r from-red-600/20 to-transparent border-t border-gray-800">
      <div class="max-w-4xl mx-auto text-center">
        <h2 class="text-4xl font-bold mb-6">Ready to Stream?</h2>
        <p class="text-xl text-gray-400 mb-8">Join millions of users enjoying premium IPTV content</p>
        <button class="bg-red-600 hover:bg-red-700 px-8 py-4 rounded-lg font-semibold text-lg transition">
          Start Free Trial
        </button>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-black border-t border-gray-800 py-12 px-4">
      <div class="max-w-7xl mx-auto">
        <div class="grid md:grid-cols-4 gap-8 mb-8">
          <div>
            <h3 class="font-bold mb-4">Product</h3>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#" class="hover:text-red-500 transition">Features</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Pricing</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Security</a></li>
            </ul>
          </div>
          <div>
            <h3 class="font-bold mb-4">Company</h3>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#" class="hover:text-red-500 transition">About</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Blog</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Careers</a></li>
            </ul>
          </div>
          <div>
            <h3 class="font-bold mb-4">Support</h3>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#" class="hover:text-red-500 transition">Help Center</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Contact</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Status</a></li>
            </ul>
          </div>
          <div>
            <h3 class="font-bold mb-4">Legal</h3>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#" class="hover:text-red-500 transition">Privacy</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Terms</a></li>
              <li><a href="#" class="hover:text-red-500 transition">Cookies</a></li>
            </ul>
          </div>
        </div>
        <div class="border-t border-gray-800 pt-8 text-center text-gray-400">
          <p>&copy; 2025 NYLO IPTV. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const testimonials = ref([
  {
    id: 1,
    text: "Best IPTV service I've used. Crystal clear quality and amazing channel selection!",
    author: "John Smith",
    role: "Premium User"
  },
  {
    id: 2,
    text: "The customer support is incredible. They helped me set up everything in minutes.",
    author: "Sarah Johnson",
    role: "Verified Customer"
  },
  {
    id: 3,
    text: "Worth every penny. No buffering, no downtime. Highly recommended!",
    author: "Mike Davis",
    role: "Long-time User"
  }
])
</script>

<style scoped>
* {
  @apply transition-colors duration-300;
}
</style>