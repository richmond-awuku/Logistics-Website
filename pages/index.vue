<template>
  <div>
    <HeroSection />

    <!-- Why Choose Us Section -->
    <section class="py-20 bg-primary-600 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold mb-6">
            Why Choose Logistic Journey
          </h2>
          <p class="text-xl text-primary-100 max-w-3xl mx-auto">
            Discover why leading logistics companies trust Logistic Journey to
            optimize their operations and drive growth.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <div class="space-y-8">
            <div class="space-y-6">
              <div>
                <h3 class="text-2xl font-semibold mb-3">
                  Efficiency & Cost Savings
                </h3>
                <p class="text-primary-100 leading-relaxed">
                  Optimize your operations with our advanced routing algorithms.
                  Reduce fuel costs, minimize delivery times, and maximize your
                  fleet utilization with intelligent optimization.
                </p>
              </div>

              <div>
                <h3 class="text-2xl font-semibold mb-3">
                  Overall & Transparency
                </h3>
                <p class="text-primary-100 leading-relaxed">
                  Get complete visibility into your supply chain with real-time
                  tracking and comprehensive analytics dashboards that help you
                  make informed decisions.
                </p>
              </div>

              <div>
                <h3 class="text-2xl font-semibold mb-3">
                  Supply Chain Optimization
                </h3>
                <p class="text-primary-100 leading-relaxed">
                  Transform your logistics operations with AI-powered insights
                  and predictive analytics that anticipate demand and optimize
                  your entire supply chain.
                </p>
              </div>
            </div>

            <button
              class="bg-white text-primary-600 hover:bg-gray-100 px-8 py-3 rounded-lg font-semibold transition-all duration-200 transform hover:scale-105"
            >
              Learn More
            </button>
          </div>

          <div class="relative">
            <img
              src="https://images.pexels.com/photos/3184611/pexels-photo-3184611.jpeg?auto=compress&cs=tinysrgb&w=800"
              alt="Logistics Professional"
              class="rounded-xl shadow-2xl"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Key Features Section -->
    <section class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">
            Key Features
          </h2>
          <p class="text-xl text-gray-600 max-w-3xl mx-auto">
            Discover how our platform simplifies logistics management and
            transforms your operations
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <FeatureCard
            title="Fleet Management"
            description="Optimize all your fleet operations with real-time tracking and maintenance scheduling."
            icon="truck"
            button-text="Learn more"
          />
          <FeatureCard
            title="Real-Time Tracking"
            description="Monitor your shipments in real-time with GPS tracking and delivery notifications."
            icon="map"
            button-text="Learn more"
          />
          <FeatureCard
            title="Route Optimization"
            description="Intelligent routing algorithms that reduce costs and improve delivery times."
            icon="chart"
            button-text="Learn more"
          />
          <FeatureCard
            title="Advanced Reporting"
            description="Get detailed insights with comprehensive analytics and reporting tools."
            icon="chart"
            button-text="Learn more"
          />
          <FeatureCard
            title="Optimized Stock Mgmt."
            description="Manage inventory levels efficiently with automated stock monitoring."
            icon="cube"
            button-text="Learn more"
          />
          <FeatureCard
            title="Virtual Reality"
            description="Experience next-generation logistics with VR and AR technologies."
            icon="shield"
            button-text="Learn more"
          />
        </div>
      </div>
    </section>

    <!-- Stats Section -->
    <StatsSection />

    <!-- Hidden Costs Section -->
    <section class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">
            The Hidden Costs of Doing Nothing
          </h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="text-center space-y-4">
            <div
              class="w-full h-48 bg-orange-100 rounded-xl flex items-center justify-center"
            >
              <img
                src="https://images.pexels.com/photos/590022/pexels-photo-590022.jpeg?auto=compress&cs=tinysrgb&w=400"
                alt="Rising Operational Costs"
                class="w-full h-full object-cover rounded-xl"
              />
            </div>
            <h3 class="text-xl font-semibold text-gray-900">
              Rising Operational Costs
            </h3>
            <p class="text-gray-600">
              Without optimization, fuel costs, labor expenses, and maintenance
              fees continue to climb, eating into your profit margins.
            </p>
          </div>

          <div class="text-center space-y-4">
            <div
              class="w-full h-48 bg-green-100 rounded-xl flex items-center justify-center"
            >
              <img
                src="https://images.pexels.com/photos/586103/pexels-photo-586103.jpeg?auto=compress&cs=tinysrgb&w=400"
                alt="Slower Deliveries Lost Trust"
                class="w-full h-full object-cover rounded-xl"
              />
            </div>
            <h3 class="text-xl font-semibold text-gray-900">
              Slower Deliveries & Lost Trust
            </h3>
            <p class="text-gray-600">
              Inefficient routing leads to delayed deliveries, frustrated
              customers, and ultimately, lost business relationships.
            </p>
          </div>

          <div class="text-center space-y-4">
            <div
              class="w-full h-48 bg-red-100 rounded-xl flex items-center justify-center"
            >
              <img
                src="https://images.pexels.com/photos/373543/pexels-photo-373543.jpeg?auto=compress&cs=tinysrgb&w=400"
                alt="Missed Growth Opportunities"
                class="w-full h-full object-cover rounded-xl"
              />
            </div>
            <h3 class="text-xl font-semibold text-gray-900">
              Missed Growth Opportunities
            </h3>
            <p class="text-gray-600">
              While you struggle with manual processes, competitors with
              optimized logistics capture market share and scale faster.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Getting Started Section -->
    <section class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <div class="space-y-8">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">
                How To Get Started With Logistics Journey
              </h2>
              <p class="text-xl text-gray-600 leading-relaxed">
                Getting started with our platform is simple. Follow these easy
                steps to transform your logistics operations in no time.
              </p>
            </div>

            <div class="space-y-6">
              <div class="flex items-start space-x-4">
                <div
                  class="flex-shrink-0 w-8 h-8 bg-primary-600 text-white rounded-full flex items-center justify-center font-semibold"
                >
                  1
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-1">
                    Contact
                  </h3>
                  <p class="text-gray-600">
                    Reach out to our team of logistics experts
                  </p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div
                  class="flex-shrink-0 w-8 h-8 bg-primary-600 text-white rounded-full flex items-center justify-center font-semibold"
                >
                  2
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-1">
                    Access
                  </h3>
                  <p class="text-gray-600">
                    Get access to our comprehensive logistics platform
                  </p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div
                  class="flex-shrink-0 w-8 h-8 bg-primary-600 text-white rounded-full flex items-center justify-center font-semibold"
                >
                  3
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-1">
                    Orders
                  </h3>
                  <p class="text-gray-600">
                    Start processing and optimizing your orders immediately
                  </p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div
                  class="flex-shrink-0 w-8 h-8 bg-primary-600 text-white rounded-full flex items-center justify-center font-semibold"
                >
                  4
                </div>
                <div>
                  <h3 class="text-lg font-semibold text-gray-900 mb-1">
                    Delivery
                  </h3>
                  <p class="text-gray-600">
                    Experience faster, more efficient deliveries
                  </p>
                </div>
              </div>
            </div>
          </div>

          <div class="relative">
            <img
              src="https://images.pexels.com/photos/4439901/pexels-photo-4439901.jpeg?auto=compress&cs=tinysrgb&w=800"
              alt="Getting Started"
              class="rounded-xl shadow-2xl"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Mobile App Section -->
    <section class="py-20 bg-cyan-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">
              Logistics in Your Pocket
            </h2>
            <p class="text-xl text-gray-600 mb-8 leading-relaxed">
              Manage your logistics operations on the go with our mobile app.
              Real-time tracking, instant notifications, and complete control of
              your supply chain from anywhere.
            </p>

            <div class="mb-8">
              <img
                src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200' viewBox='0 0 200 200'%3E%3Crect width='200' height='200' fill='%23000'/%3E%3Crect x='20' y='20' width='20' height='20' fill='%23fff'/%3E%3Crect x='60' y='20' width='20' height='20' fill='%23fff'/%3E%3Crect x='100' y='20' width='20' height='20' fill='%23fff'/%3E%3Crect x='140' y='20' width='20' height='20' fill='%23fff'/%3E%3Crect x='20' y='60' width='20' height='20' fill='%23fff'/%3E%3Crect x='100' y='60' width='20' height='20' fill='%23fff'/%3E%3Crect x='140' y='60' width='20' height='20' fill='%23fff'/%3E%3Crect x='20' y='100' width='20' height='20' fill='%23fff'/%3E%3Crect x='40' y='100' width='20' height='20' fill='%23fff'/%3E%3Crect x='60' y='100' width='20' height='20' fill='%23fff'/%3E%3Crect x='80' y='100' width='20' height='20' fill='%23fff'/%3E%3Crect x='100' y='100' width='20' height='20' fill='%23fff'/%3E%3Crect x='140' y='100' width='20' height='20' fill='%23fff'/%3E%3Crect x='160' y='100' width='20' height='20' fill='%23fff'/%3E%3Crect x='20' y='140' width='20' height='20' fill='%23fff'/%3E%3Crect x='100' y='140' width='20' height='20' fill='%23fff'/%3E%3Crect x='140' y='140' width='20' height='20' fill='%23fff'/%3E%3Crect x='20' y='180' width='20' height='20' fill='%23fff'/%3E%3Crect x='60' y='180' width='20' height='20' fill='%23fff'/%3E%3Crect x='100' y='180' width='20' height='20' fill='%23fff'/%3E%3Crect x='140' y='180' width='20' height='20' fill='%23fff'/%3E%3C/svg%3E"
                alt="QR Code"
                class="w-48 h-48"
              />
            </div>

            <p class="text-gray-600">
              <strong>Scan the QR code</strong> with your mobile device
            </p>
          </div>

          <div class="flex justify-center">
            <div
              class="w-80 h-96 bg-gray-200 rounded-3xl flex items-center justify-center"
            >
              <img
                src="https://images.pexels.com/photos/147413/twitter-facebook-together-exchange-of-information-147413.jpeg?auto=compress&cs=tinysrgb&w=400"
                alt="Mobile App"
                class="w-full h-full object-cover rounded-3xl"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Insights & Updates -->
    <section class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-6">
            Insights & Updates
          </h2>
          <p class="text-xl text-gray-600">
            Explore the latest articles on fleet optimization, logistics, and
            technology.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <article
            class="bg-white rounded-xl shadow-lg overflow-hidden group hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2"
          >
            <div class="aspect-w-16 aspect-h-9">
              <img
                src="https://images.pexels.com/photos/1213447/pexels-photo-1213447.jpeg?auto=compress&cs=tinysrgb&w=800"
                alt="Fleet Optimization"
                class="w-full h-48 object-cover group-hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-6">
              <p class="text-sm text-gray-500 mb-2">Dec 5, 2024</p>
              <h3
                class="text-xl font-semibold text-gray-900 mb-3 group-hover:text-primary-600 transition-colors duration-200"
              >
                Top 5 Tips to Optimize Your Fleet
              </h3>
              <p class="text-gray-600 mb-4">
                Improve efficiency and reduce costs with these essential fleet
                optimization strategies...
              </p>
              <button
                class="text-primary-600 hover:text-primary-700 font-medium group-hover:underline"
              >
                Read more →
              </button>
            </div>
          </article>

          <article
            class="bg-white rounded-xl shadow-lg overflow-hidden group hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2"
          >
            <div class="aspect-w-16 aspect-h-9">
              <img
                src="https://images.pexels.com/photos/586103/pexels-photo-586103.jpeg?auto=compress&cs=tinysrgb&w=800"
                alt="Technology in Logistics"
                class="w-full h-48 object-cover group-hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-6">
              <p class="text-sm text-gray-500 mb-2">Dec 1, 2024</p>
              <h3
                class="text-xl font-semibold text-gray-900 mb-3 group-hover:text-primary-600 transition-colors duration-200"
              >
                How Technology is Transforming Logistics
              </h3>
              <p class="text-gray-600 mb-4">
                Explore the innovations that are reshaping modern supply chain
                operations...
              </p>
              <button
                class="text-primary-600 hover:text-primary-700 font-medium group-hover:underline"
              >
                Read more →
              </button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Newsletter Section -->
    <section class="py-20 bg-primary-600 text-white">
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-3xl md:text-4xl font-bold mb-4">Join our newsletter</h2>
        <p class="text-xl text-primary-100 mb-8">
          Stay updated with the latest logistics insights and platform updates.
        </p>

        <form class="flex flex-col sm:flex-row gap-4 max-w-md mx-auto">
          <input
            type="email"
            placeholder="Enter your email"
            class="flex-1 px-4 py-3 rounded-lg text-gray-900 focus:outline-none focus:ring-2 focus:ring-white"
          />
          <button
            type="submit"
            class="bg-white text-primary-600 hover:bg-gray-100 px-8 py-3 rounded-lg font-semibold transition-all duration-200 transform hover:scale-105"
          >
            Sign up
          </button>
        </form>
      </div>
    </section>

    <!-- CTA Section -->
    <section
      class="py-20 bg-gradient-to-r from-primary-600 to-primary-800 text-white"
    >
      <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <h2 class="text-3xl md:text-4xl font-bold mb-4">
          From tracking your fleet in real time to keeping customers satisfied.
        </h2>
        <p class="text-xl text-primary-100 mb-8">
          Try it today and see the difference.
        </p>
        <button
          class="bg-yellow-400 hover:bg-yellow-500 text-gray-900 px-8 py-4 rounded-lg font-semibold text-lg transition-all duration-200 transform hover:scale-105"
        >
          Start Free Trial
        </button>
      </div>
    </section>
  </div>
</template>
