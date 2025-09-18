<template>
  <section class="bg-white py-16">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">
          Highlight company impact by the numbers
        </h2>
        <p class="text-xl text-gray-600 max-w-3xl mx-auto">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse
          varius enim in eros elementum tristique. Duis cursus, mi quis viverra
          ornare, eros dolor interdum nulla, ut commodo diam libero vitae erat.
        </p>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
        <div
          v-for="(stat, index) in stats"
          :key="index"
          class="text-center group"
        >
          <div class="mb-4">
            <div
              class="text-4xl md:text-5xl font-bold text-primary-600 group-hover:text-primary-700 transition-colors duration-300"
            >
              {{ stat.value }}
            </div>
          </div>
          <div class="text-gray-600 font-medium">{{ stat.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: "$30m", label: "Revenue" },
  { value: "10m+", label: "Active users" },
  { value: "200%", label: "Year over year growth" },
  { value: "5k+", label: "Enterprise customers" },
];
</script>
