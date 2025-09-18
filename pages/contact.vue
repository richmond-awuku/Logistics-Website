<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Contact Form Section -->
    <section class="py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Contact Form -->
          <div>
            <ContactForm />
          </div>

          <!-- Contact Image -->
          <div class="relative">
            <img
              src="https://images.pexels.com/photos/3184611/pexels-photo-3184611.jpeg?auto=compress&cs=tinysrgb&w=800"
              alt="Customer Support Team"
              class="rounded-xl shadow-2xl w-full h-96 object-cover"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Support Section -->
    <section class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">
            Support
          </h2>
          <p class="text-xl text-gray-600">
            Need help? Our support team is available to assist you.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <!-- Phone Support -->
          <div class="text-center space-y-4">
            <div
              class="w-16 h-16 bg-primary-100 rounded-full flex items-center justify-center mx-auto"
            >
              <svg
                class="w-8 h-8 text-primary-600"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900">Phone Support</h3>
            <p class="text-gray-600 leading-relaxed">
              Lorem ipsum dolor sit amet, consectetur adipiscing elit.
              Suspendisse varius enim in ero.
            </p>
            <div class="text-primary-600 font-semibold">+27 11 568 7109</div>
          </div>

          <!-- Email Support -->
          <div class="text-center space-y-4">
            <div
              class="w-16 h-16 bg-primary-100 rounded-full flex items-center justify-center mx-auto"
            >
              <svg
                class="w-8 h-8 text-primary-600"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900">Email Support</h3>
            <p class="text-gray-600 leading-relaxed">
              Lorem ipsum dolor sit amet, consectetur adipiscing elit.
              Suspendisse varius enim in ero.
            </p>
            <div class="text-primary-600 font-semibold">
              support@logisticjourney.com
            </div>
          </div>

          <!-- Physical Address -->
          <div class="text-center space-y-4">
            <div
              class="w-16 h-16 bg-primary-100 rounded-full flex items-center justify-center mx-auto"
            >
              <svg
                class="w-8 h-8 text-primary-600"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
                />
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-semibold text-gray-900">
              Physical Address
            </h3>
            <div class="text-gray-600 space-y-1">
              <p>The Workshop, Unit 7</p>
              <p>70 Seventh Avenue</p>
              <p>Parktown North, Johannesburg</p>
              <p class="text-primary-600 font-semibold">
                Gauteng, South Africa
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
