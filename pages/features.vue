<template>
  <div class="min-h-screen bg-white">
    <!-- Hero Section -->
    <section class="bg-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center space-y-6">
          <h1 class="text-4xl md:text-5xl font-bold text-gray-900">
            Features That Matter
          </h1>
          <p class="text-xl text-gray-600 max-w-3xl mx-auto">
            Discover how our platform transforms logistics operations, making
            supply chain management effortless and efficient for your business.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <button
              class="bg-gray-900 hover:bg-gray-800 text-white px-8 py-3 rounded-lg font-medium transition-all duration-200 transform hover:scale-105"
            >
              Learn More
            </button>
            <button
              class="bg-primary-600 hover:bg-primary-700 text-white px-8 py-3 rounded-lg font-medium transition-all duration-200 transform hover:scale-105"
            >
              Sign Up
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Features Grid Section -->
    <section class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Image Placeholder -->
          <div
            class="bg-gray-200 rounded-xl h-80 flex items-center justify-center"
          >
            <img
              src="https://images.pexels.com/photos/590020/pexels-photo-590020.jpeg?auto=compress&cs=tinysrgb&w=800"
              alt="Features Overview"
              class="w-full h-full object-cover rounded-xl"
            />
          </div>

          <!-- Features List -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <FeatureCard
              title="Short heading here"
              description="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros."
              icon="truck"
              :show-button="true"
            />
            <FeatureCard
              title="Short heading here"
              description="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros."
              icon="clock"
              :show-button="true"
            />
            <FeatureCard
              title="Short heading here"
              description="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros."
              icon="shield"
              :show-button="true"
            />
            <FeatureCard
              title="Short heading here"
              description="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros."
              icon="chart"
              :show-button="true"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Blue Section with Features -->
    <section class="py-20 bg-primary-600 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Features List -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div class="space-y-4">
              <div
                class="w-12 h-12 bg-white bg-opacity-20 rounded-xl flex items-center justify-center"
              >
                <div
                  class="w-8 h-8 bg-white rounded-lg flex items-center justify-center"
                >
                  <svg
                    class="w-5 h-5 text-primary-600"
                    fill="currentColor"
                    viewBox="0 0 20 20"
                  >
                    <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
              </div>
              <h3 class="text-xl font-semibold">New heading here</h3>
              <p class="text-primary-100 leading-relaxed">
                Duis aute irure ut fugiat laboris ut ipsum aliqua. Duisi cursus
                et elit dictum vestibulum.
              </p>
              <button
                class="inline-flex items-center text-white hover:text-primary-100 font-medium group"
              >
                Click me
                <svg
                  class="ml-2 w-4 h-4 transform group-hover:translate-x-1 transition-transform duration-200"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M9 5l7 7-7 7"
                  ></path>
                </svg>
              </button>
            </div>

            <div class="space-y-4">
              <div
                class="w-12 h-12 bg-white bg-opacity-20 rounded-xl flex items-center justify-center"
              >
                <div
                  class="w-8 h-8 bg-white rounded-lg flex items-center justify-center"
                >
                  <svg
                    class="w-5 h-5 text-primary-600"
                    fill="currentColor"
                    viewBox="0 0 20 20"
                  >
                    <path
                      d="M3 4a1 1 0 011-1h12a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zM3 10a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H4a1 1 0 01-1-1v-6zM14 9a1 1 0 00-1 1v6a1 1 0 001 1h2a1 1 0 001-1v-6a1 1 0 00-1-1h-2z"
                    />
                  </svg>
                </div>
              </div>
              <h3 class="text-xl font-semibold">Another heading here</h3>
              <p class="text-primary-100 leading-relaxed">
                Proin volutpat dia sit amet dictum tincidunt nec ut lorem
                molestie ligula dapibus nec.
              </p>
              <button
                class="inline-flex items-center text-white hover:text-primary-100 font-medium group"
              >
                Learn more
                <svg
                  class="ml-2 w-4 h-4 transform group-hover:translate-x-1 transition-transform duration-200"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M9 5l7 7-7 7"
                  ></path>
                </svg>
              </button>
            </div>

            <div class="space-y-4">
              <div
                class="w-12 h-12 bg-white bg-opacity-20 rounded-xl flex items-center justify-center"
              >
                <div
                  class="w-8 h-8 bg-white rounded-lg flex items-center justify-center"
                >
                  <svg
                    class="w-5 h-5 text-primary-600"
                    fill="currentColor"
                    viewBox="0 0 20 20"
                  >
                    <path
                      fill-rule="evenodd"
                      d="M6 2a1 1 0 00-1 1v1H4a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V6a2 2 0 00-2-2h-1V3a1 1 0 10-2 0v1H7V3a1 1 0 00-1-1zm0 5a1 1 0 000 2h8a1 1 0 100-2H6z"
                      clip-rule="evenodd"
                    />
                  </svg>
                </div>
              </div>
              <h3 class="text-xl font-semibold">Short heading here</h3>
              <p class="text-primary-100 leading-relaxed">
                Lorem ipsum dolor sit amet, consectetur adipiscing elit.
                Suspendisse varius enim in eros.
              </p>
              <button
                class="inline-flex items-center text-white hover:text-primary-100 font-medium group"
              >
                Button
                <svg
                  class="ml-2 w-4 h-4 transform group-hover:translate-x-1 transition-transform duration-200"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M9 5l7 7-7 7"
                  ></path>
                </svg>
              </button>
            </div>

            <div class="space-y-4">
              <div
                class="w-12 h-12 bg-white bg-opacity-20 rounded-xl flex items-center justify-center"
              >
                <div
                  class="w-8 h-8 bg-white rounded-lg flex items-center justify-center"
                >
                  <svg
                    class="w-5 h-5 text-primary-600"
                    fill="currentColor"
                    viewBox="0 0 20 20"
                  >
                    <path d="M9 2a1 1 0 000 2h2a1 1 0 100-2H9z" />
                    <path
                      fill-rule="evenodd"
                      d="M4 5a2 2 0 012-2v1a2 2 0 002 2h4a2 2 0 002-2V3a2 2 0 012 2v6.5A1.5 1.5 0 0116.5 13H16v-1a4 4 0 10-8 0v1h-.5A1.5 1.5 0 016 11.5V5zm8 5a2 2 0 10-4 0v3a2 2 0 104 0v-3z"
                      clip-rule="evenodd"
                    />
                  </svg>
                </div>
              </div>
              <h3 class="text-xl font-semibold">Short heading here</h3>
              <p class="text-primary-100 leading-relaxed">
                Lorem ipsum dolor sit amet, consectetur adipiscing elit.
                Suspendisse varius enim in eros.
              </p>
              <button
                class="inline-flex items-center text-white hover:text-primary-100 font-medium group"
              >
                Button
                <svg
                  class="ml-2 w-4 h-4 transform group-hover:translate-x-1 transition-transform duration-200"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M9 5l7 7-7 7"
                  ></path>
                </svg>
              </button>
            </div>
          </div>

          <!-- Image Placeholder -->
          <div
            class="bg-primary-300 bg-opacity-30 rounded-xl h-96 flex items-center justify-center"
          >
            <img
              src="https://images.pexels.com/photos/3184465/pexels-photo-3184465.jpeg?auto=compress&cs=tinysrgb&w=800"
              alt="Advanced Features"
              class="w-full h-full object-cover rounded-xl opacity-80"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Bottom Features Section -->
    <section class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Image Placeholder -->
          <div
            class="bg-gray-200 rounded-xl h-80 flex items-center justify-center"
          >
            <img
              src="https://images.pexels.com/photos/7174408/pexels-photo-7174408.jpeg?auto=compress&cs=tinysrgb&w=800"
              alt="Additional Features"
              class="w-full h-full object-cover rounded-xl"
            />
          </div>

          <!-- Features List -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <FeatureCard
              title="Exciting new updates"
              description="Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium."
              icon="shield"
              button-text="Discover more"
            />
            <FeatureCard
              title="Fresh insights here"
              description="Neque vero ipsum voluptatem quia dolores et ea molestiae qui sed ut perspiciatis maxum fugit."
              icon="chart"
              button-text="Get started"
            />
            <FeatureCard
              title="Short heading here"
              description="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros."
              icon="truck"
              :show-button="true"
            />
            <FeatureCard
              title="Short heading here"
              description="Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius enim in eros."
              icon="clock"
              :show-button="true"
            />
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
