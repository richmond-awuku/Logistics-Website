<template>
  <div class="bg-white rounded-xl shadow-lg p-8">
    <h2 class="text-3xl font-bold text-gray-900 mb-2">Contact us</h2>
    <p class="text-gray-600 mb-8">
      Lorem ipsum dolor sit amet, consectetur adipiscing elit.
    </p>

    <form @submit.prevent="submitForm" class="space-y-6">
      <div>
        <label
          for="fullName"
          class="block text-sm font-medium text-gray-700 mb-2"
        >
          Full Name
        </label>
        <input
          id="fullName"
          v-model="form.fullName"
          type="text"
          required
          class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-colors duration-200"
          placeholder="Enter your full name"
        />
      </div>

      <div>
        <label for="email" class="block text-sm font-medium text-gray-700 mb-2">
          Email
        </label>
        <input
          id="email"
          v-model="form.email"
          type="email"
          required
          class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-colors duration-200"
          placeholder="Enter your email"
        />
      </div>

      <div>
        <label
          for="message"
          class="block text-sm font-medium text-gray-700 mb-2"
        >
          Message
        </label>
        <textarea
          id="message"
          v-model="form.message"
          rows="5"
          required
          class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-500 focus:border-transparent transition-colors duration-200 resize-none"
          placeholder="Type your message..."
        ></textarea>
      </div>

      <div class="flex items-start space-x-2">
        <input
          id="terms"
          v-model="form.acceptTerms"
          type="checkbox"
          required
          class="mt-1 rounded border-gray-300 text-primary-600 focus:ring-primary-500"
        />
        <label for="terms" class="text-sm text-gray-600">
          I accept the
          <a href="#" class="text-primary-600 hover:text-primary-700 underline"
            >Terms</a
          >
        </label>
      </div>

      <button
        type="submit"
        :disabled="isSubmitting"
        class="w-full bg-primary-600 hover:bg-primary-700 disabled:bg-gray-400 text-white font-semibold py-3 px-6 rounded-lg transition-all duration-200 transform hover:scale-105 disabled:transform-none"
      >
        {{ isSubmitting ? "Submitting..." : "Submit" }}
      </button>
    </form>
  </div>
</template>

<script setup>
const form = reactive({
  fullName: "",
  email: "",
  message: "",
  acceptTerms: false,
});

const isSubmitting = ref(false);

const submitForm = async () => {
  isSubmitting.value = true;

  // Simulate form submission
  await new Promise((resolve) => setTimeout(resolve, 1000));

  alert("Form submitted successfully!");

  // Reset form
  form.fullName = "";
  form.email = "";
  form.message = "";
  form.acceptTerms = false;

  isSubmitting.value = false;
};
</script>
