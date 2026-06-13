<template>
  <div
      v-if="show"
      class="fixed top-4 right-4 z-50 max-w-sm w-full bg-white shadow-lg rounded-lg pointer-events-auto ring-1 ring-black ring-opacity-5"
  >
    <div class="p-4">
      <div class="flex items-start">
        <div class="flex-shrink-0">
          <i
              :class="[
              'text-xl',
              notification.type === 'success' ? 'fas fa-check-circle text-green-400' :
              notification.type === 'error' ? 'fas fa-times-circle text-red-400' :
              notification.type === 'warning' ? 'fas fa-exclamation-triangle text-yellow-400' :
              'fas fa-info-circle text-blue-400'
            ]"
          ></i>
        </div>
        <div class="ml-3 w-0 flex-1 pt-0.5">
          <p class="text-sm font-medium text-gray-900">
            {{ notification.title }}
          </p>
          <p v-if="notification.message" class="mt-1 text-sm text-gray-500">
            {{ notification.message }}
          </p>
        </div>
        <div class="ml-4 flex-shrink-0 flex">
          <button
              @click="close"
              class="bg-white rounded-md inline-flex text-gray-400 hover:text-gray-500 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500"
          >
            <i class="fas fa-times"></i>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';

// Props
interface Props {
  notification: {
    id: string;
    type: 'success' | 'error' | 'warning' | 'info';
    title: string;
    message?: string;
    duration?: number;
  };
}

const props = defineProps<Props>();

// Emits
const emit = defineEmits<{
  remove: [id: string];
}>();

// State
const show = ref(false);

// Methods
const close = () => {
  show.value = false;
  setTimeout(() => {
    emit('remove', props.notification.id);
  }, 300);
};

// Lifecycle
onMounted(() => {
  show.value = true;

  const duration = props.notification.duration || 5000;
  setTimeout(close, duration);
});
</script>