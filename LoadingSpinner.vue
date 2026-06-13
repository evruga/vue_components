<template>
  <div :class="['flex items-center justify-center', fullScreen ? 'fixed inset-0 bg-white bg-opacity-75 z-50' : '']">
    <div class="text-center">
      <div
          :class="[
          'animate-spin rounded-full border-b-2 mx-auto',
          size === 'small' ? 'h-8 w-8' : size === 'large' ? 'h-16 w-16' : 'h-12 w-12',
          color === 'primary' ? 'border-indigo-600' : color === 'white' ? 'border-white' : 'border-gray-600'
        ]"
      ></div>
      <p v-if="text" :class="['mt-2', textColor]">{{ text }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';

// Props
interface Props {
  size?: 'small' | 'medium' | 'large';
  color?: 'primary' | 'gray' | 'white';
  text?: string;
  fullScreen?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  size: 'medium',
  color: 'primary',
  fullScreen: false
});

// Computed
const textColor = computed(() => {
  switch (props.color) {
    case 'white':
      return 'text-white';
    case 'gray':
      return 'text-gray-600';
    default:
      return 'text-gray-600';
  }
});
</script>