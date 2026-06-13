<template>
  <div class="text-center py-12">
    <div class="mx-auto h-24 w-24 text-gray-400">
      <i :class="['text-6xl', icon || 'fas fa-inbox']"></i>
    </div>
    <h3 class="mt-4 text-lg font-medium text-gray-900">
      {{ title }}
    </h3>
    <p class="mt-2 text-sm text-gray-500 max-w-md mx-auto">
      {{ description }}
    </p>
    <div v-if="actionText && actionIcon" class="mt-6">
      <button
          @click="$emit('action')"
          class="inline-flex items-center px-4 py-2 border border-transparent shadow-sm text-sm font-medium rounded-md text-white bg-indigo-600 hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 transition-colors"
      >
        <i :class="[actionIcon, 'mr-2']"></i>
        {{ actionText }}
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
// Props
interface Props {
  icon?: string;
  title: string;
  description: string;
  actionText?: string;
  actionIcon?: string;
}

defineProps<Props>();

// Emits
defineEmits<{
  action: [];
}>();
</script>