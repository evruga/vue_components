<template>
  <div class="flex flex-col items-center">
    <div class="flex items-start justify-between w-full p-2 mb-4">
      <div
          v-for="(step, index) in props.steps"
          :key="step.index"
          class="flex flex-col items-center flex-grow"
      >
        <div class="flex items-center group w-full">
          <div
              class="w-10 h-10 rounded-full flex items-center justify-center transition-all duration-300 ease-in-out transform flex-shrink-0 group-hover:scale-110"
              :class="{
              'bg-gradient-to-r from-indigo-500 to-indigo-700 text-white shadow-md': step.index <= currentStep,
              'bg-gray-200 text-gray-600': step.index > currentStep
            }"
          >
            <span class="font-semibold">{{ step.index }}</span>
          </div>

          <span
              class="ml-3 text-sm font-semibold tracking-wide transition-colors duration-300 flex-shrink-0 group-hover:text-indigo-500"
              :class="{
              'text-indigo-700': step.index <= currentStep,
              'text-gray-500': step.index > currentStep
            }"
          >
            {{ step.name }}
          </span>

          <div
              v-if="index < props.steps.length - 1"
              class="h-1 rounded-full mx-4 transition-colors duration-300 flex-grow"
              :class="{
              'bg-gradient-to-r from-indigo-500 to-indigo-700': step.index < currentStep,
              'bg-gray-200': step.index >= currentStep,
            }"
          ></div>
        </div>

        <div class="mt-4 text-center">
          <p class="text-xs text-gray-500">
            {{ step.description }}
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import {defineProps} from 'vue';

const props = defineProps<{
  steps: {
    name: string;
    index: number;
    description?: string; // Add optional description field
  }[];
  currentStep: number;
}>();
</script>