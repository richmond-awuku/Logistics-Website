<template>
  <section
    class="relative bg-gradient-to-br from-primary-600 via-primary-700 to-primary-800 min-h-screen flex items-center"
  >
    <!-- Background Pattern -->
    <div class="absolute inset-0 bg-black opacity-20"></div>
    <div class="absolute inset-0 bg-hero-pattern opacity-10"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
        <!-- Content -->
        <div class="text-white space-y-8">
          <div class="space-y-4">
            <h1
              class="text-4xl md:text-5xl lg:text-6xl font-bold leading-tight"
            >
              Smarter <span class="text-yellow-400">Logistics</span>,<br />
              Faster <span class="text-yellow-400">Deliveries</span>.
            </h1>
            <p class="text-xl text-gray-200 leading-relaxed max-w-2xl">
              Experience real optimization with our next-generation predictive
              technology that transforms your supply chain operations.
            </p>
          </div>

          <div class="flex flex-col sm:flex-row gap-4">
            <button
              class="bg-yellow-400 hover:bg-yellow-500 text-gray-900 px-8 py-4 rounded-lg font-semibold text-lg transition-all duration-200 transform hover:scale-105 hover:shadow-xl"
            >
              Start Free Trial
            </button>
            <button
              class="border-2 border-white text-white hover:bg-white hover:text-primary-700 px-8 py-4 rounded-lg font-semibold text-lg transition-all duration-200 transform hover:scale-105"
            >
              Watch Demo
            </button>
          </div>

          <!-- Trust Indicators -->
          <div class="pt-8">
            <p class="text-sm text-gray-300 mb-4">
              Trusted by the world's best companies
            </p>
            <div class="flex flex-wrap items-center gap-6 opacity-60">
              <div class="text-white font-semibold">Google</div>
              <div class="text-white font-semibold">Siemens</div>
              <div class="text-white font-semibold">Oracle</div>
              <div class="text-white font-semibold">Intel</div>
              <div class="text-white font-semibold">IBM</div>
            </div>
          </div>
        </div>

        <!-- Dashboard Preview -->
        <div class="relative">
          <div
            class="bg-white rounded-xl shadow-2xl p-6 transform rotate-1 hover:rotate-0 transition-transform duration-300"
          >
            <div
              class="bg-gray-100 h-64 rounded-lg flex items-center justify-center"
            >
              <img
                src="https://images.pexels.com/photos/590020/pexels-photo-590020.jpeg?auto=compress&cs=tinysrgb&w=800"
                alt="Logistics Dashboard"
                class="w-full h-full object-cover rounded-lg"
              />
            </div>
            <div class="mt-4 grid grid-cols-3 gap-4">
              <div class="text-center">
                <div class="text-2xl font-bold text-primary-600">98%</div>
                <div class="text-sm text-gray-600">On-time</div>
              </div>
              <div class="text-center">
                <div class="text-2xl font-bold text-primary-600">24/7</div>
                <div class="text-sm text-gray-600">Support</div>
              </div>
              <div class="text-center">
                <div class="text-2xl font-bold text-primary-600">5k+</div>
                <div class="text-sm text-gray-600">Routes</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
