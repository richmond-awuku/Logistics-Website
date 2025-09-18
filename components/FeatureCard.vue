<template>
  <div
    class="bg-white rounded-xl shadow-lg p-6 hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2 group"
  >
    <div class="flex items-start space-x-4">
      <div class="flex-shrink-0">
        <div
          class="w-12 h-12 bg-primary-100 rounded-xl flex items-center justify-center group-hover:bg-primary-200 transition-colors duration-300"
        >
          <div
            class="w-8 h-8 rounded-lg flex items-center justify-center"
            :class="iconBg"
          >
            <component :is="iconComponent" class="w-5 h-5 text-white" />
          </div>
        </div>
      </div>
      <div class="flex-1 space-y-2">
        <h3
          class="text-xl font-semibold text-gray-900 group-hover:text-primary-600 transition-colors duration-300"
        >
          {{ title }}
        </h3>
        <p class="text-gray-600 leading-relaxed">{{ description }}</p>
        <button
          v-if="showButton"
          class="inline-flex items-center text-primary-600 hover:text-primary-700 font-medium group-hover:underline transition-all duration-200"
        >
          {{ buttonText }}
          <svg
            class="ml-1 w-4 h-4 transform group-hover:translate-x-1 transition-transform duration-200"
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
  </div>
</template>

<script setup>
import {
  TruckIcon,
  ClockIcon,
  ShieldCheckIcon,
  ChartBarIcon,
  CubeIcon,
  MapPinIcon,
} from "@heroicons/vue/24/outline";

const props = defineProps({
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  icon: {
    type: String,
    required: true,
  },
  showButton: {
    type: Boolean,
    default: true,
  },
  buttonText: {
    type: String,
    default: "Learn more",
  },
});

const iconComponents = {
  truck: TruckIcon,
  clock: ClockIcon,
  shield: ShieldCheckIcon,
  chart: ChartBarIcon,
  cube: CubeIcon,
  map: MapPinIcon,
};

const iconBackgrounds = {
  truck: "bg-blue-500",
  clock: "bg-green-500",
  shield: "bg-purple-500",
  chart: "bg-orange-500",
  cube: "bg-red-500",
  map: "bg-indigo-500",
};

const iconComponent = computed(() => iconComponents[props.icon] || TruckIcon);
const iconBg = computed(() => iconBackgrounds[props.icon] || "bg-blue-500");
</script>
