<template>
  <footer class="bg-gray-900 text-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <!-- Company Info -->
        <div class="space-y-4">
          <div class="flex items-center space-x-2">
            <div
              class="w-10 h-10 bg-primary-500 rounded-full flex items-center justify-center"
            >
              <svg
                class="w-6 h-6 text-white"
                fill="currentColor"
                viewBox="0 0 20 20"
              >
                <path
                  fill-rule="evenodd"
                  d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z"
                  clip-rule="evenodd"
                />
              </svg>
            </div>
            <span class="text-xl font-bold">Logistics Journey</span>
          </div>
          <p class="text-gray-300 text-sm leading-relaxed">
            Lorem ipsum Dolor Sit Amet, Consectetur Adipiscing Sed Diam Nonummy,
            Tempor Invidunt Ut Labore Et.
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h3 class="font-semibold text-lg mb-4">Quick Link</h3>
          <ul class="space-y-2">
            <li>
              <NuxtLink
                to="/"
                class="text-gray-300 hover:text-white transition-colors duration-200 text-sm"
                >Home</NuxtLink
              >
            </li>
            <li>
              <NuxtLink
                to="/about"
                class="text-gray-300 hover:text-white transition-colors duration-200 text-sm"
                >About us</NuxtLink
              >
            </li>
            <li>
              <NuxtLink
                to="/use-cases"
                class="text-gray-300 hover:text-white transition-colors duration-200 text-sm"
                >Use cases</NuxtLink
              >
            </li>
            <li>
              <NuxtLink
                to="/features"
                class="text-gray-300 hover:text-white transition-colors duration-200 text-sm"
                >Features</NuxtLink
              >
            </li>
          </ul>
        </div>

        <!-- Company -->
        <div>
          <h3 class="font-semibold text-lg mb-4">Company</h3>
          <ul class="space-y-2">
            <li>
              <NuxtLink
                to="/contact"
                class="text-gray-300 hover:text-white transition-colors duration-200 text-sm"
                >Contact Sales</NuxtLink
              >
            </li>
            <li>
              <NuxtLink
                to="/terms"
                class="text-gray-300 hover:text-white transition-colors duration-200 text-sm"
                >Terms of Service</NuxtLink
              >
            </li>
          </ul>
        </div>

        <!-- Install App -->
        <div>
          <h3 class="font-semibold text-lg mb-4">Install the app</h3>
          <div class="space-y-3">
            <a href="#" class="block">
              <img
                src="https://upload.wikimedia.org/wikipedia/commons/7/78/Google_Play_Store_badge_EN.svg"
                alt="Get it on Google Play"
                class="h-12 w-auto"
              />
            </a>
            <a href="#" class="block">
              <img
                src="https://upload.wikimedia.org/wikipedia/commons/3/3c/Download_on_the_App_Store_Badge.svg"
                alt="Download on the App Store"
                class="h-12 w-auto"
              />
            </a>
          </div>
        </div>
      </div>

      <div
        class="border-t border-gray-800 mt-8 pt-8 flex flex-col md:flex-row justify-between items-center"
      >
        <p class="text-gray-400 text-sm">
          Copyright © 2025 Analytical Technologies. Based in South Africa. All
          rights reserved.
        </p>
        <button
          @click="scrollToTop"
          class="mt-4 md:mt-0 bg-primary-600 hover:bg-primary-700 text-white p-3 rounded-full transition-all duration-200 transform hover:scale-105"
        >
          <svg
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M5 10l7-7m0 0l7 7m-7-7v18"
            ></path>
          </svg>
        </button>
      </div>
    </div>
  </footer>
</template>

<script setup>
const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: "smooth",
  });
};
</script>
