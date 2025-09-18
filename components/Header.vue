<template>
  <header class="bg-white shadow-sm sticky top-0 z-50">
    <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo -->
        <div class="flex-shrink-0">
          <NuxtLink to="/" class="flex items-center space-x-2">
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
            <span class="text-xl font-bold text-gray-900"
              >Logistics Journey</span
            >
          </NuxtLink>
        </div>

        <!-- Desktop Navigation -->
        <div class="hidden md:block">
          <div class="ml-10 flex items-baseline space-x-8">
            <NuxtLink
              v-for="item in navigationItems"
              :key="item.name"
              :to="item.href"
              class="px-3 py-2 text-sm font-medium transition-colors duration-200"
              :class="
                isActiveRoute(item.href)
                  ? 'text-primary-600 border-b-2 border-primary-600'
                  : 'text-gray-600 hover:text-primary-600'
              "
            >
              {{ item.name }}
            </NuxtLink>
          </div>
        </div>

        <!-- Auth Buttons -->
        <div class="hidden md:flex items-center space-x-4">
          <button
            class="text-primary-600 hover:text-primary-700 px-4 py-2 text-sm font-medium transition-colors duration-200"
          >
            Login
          </button>
          <button
            class="bg-primary-600 hover:bg-primary-700 text-white px-6 py-2 rounded-lg text-sm font-medium transition-all duration-200 transform hover:scale-105"
          >
            Sign up
          </button>
        </div>

        <!-- Mobile menu button -->
        <div class="md:hidden">
          <button
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="text-gray-600 hover:text-primary-600 focus:outline-none focus:text-primary-600"
          >
            <svg
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                v-if="!mobileMenuOpen"
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
              <path
                v-else
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden">
        <div class="px-2 pt-2 pb-3 space-y-1 bg-white border-t">
          <NuxtLink
            v-for="item in navigationItems"
            :key="item.name"
            :to="item.href"
            @click="mobileMenuOpen = false"
            class="block px-3 py-2 text-base font-medium transition-colors duration-200"
            :class="
              isActiveRoute(item.href)
                ? 'text-primary-600 bg-primary-50'
                : 'text-gray-600 hover:text-primary-600 hover:bg-gray-50'
            "
          >
            {{ item.name }}
          </NuxtLink>
          <div class="pt-4 pb-3 border-t border-gray-200">
            <div class="flex items-center px-3 space-y-2 flex-col space-x-0">
              <button
                class="w-full text-primary-600 hover:text-primary-700 px-4 py-2 text-sm font-medium transition-colors duration-200"
              >
                Login
              </button>
              <button
                class="w-full bg-primary-600 hover:bg-primary-700 text-white px-6 py-2 rounded-lg text-sm font-medium transition-all duration-200"
              >
                Sign up
              </button>
            </div>
          </div>
        </div>
      </div>
    </nav>
  </header>
</template>

<script setup>
const route = useRoute();
const mobileMenuOpen = ref(false);

const navigationItems = [
  { name: "Home", href: "/" },
  { name: "Features", href: "/features" },
  { name: "Use Cases", href: "/use-cases" },
  { name: "About Us", href: "/about" },
  { name: "Contact Us", href: "/contact" },
];

const isActiveRoute = (href) => {
  if (href === "/") {
    return route.path === "/";
  }
  return route.path.startsWith(href);
};
</script>
