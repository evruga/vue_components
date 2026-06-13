<template>
  <VModal mode="delete" title="Удаление" @close="$emit('cancel')">
    <!-- Content -->
    <div class="mt-3 text-center sm:mt-5">
      <h3 class="text-lg leading-6 font-medium text-gray-900" id="modal-title">
        {{ title }}
      </h3>
      <div class="mt-2">
        <p class="text-sm text-gray-500">
          {{ message }}
        </p>
      </div>
    </div>

    <!-- Actions -->
    <div class="mt-5 sm:mt-6 sm:grid sm:grid-cols-2 sm:gap-3 sm:grid-flow-row-dense">
      <VButton
          @click="$emit('confirm')"
          :disabled="isLoading"
          class="w-full inline-flex justify-center rounded-md border border-transparent shadow-sm px-4 py-2 bg-red-600 text-base font-medium text-white hover:bg-red-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-red-500 sm:col-start-2 sm:text-sm disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
      >
        <FontAwesomeIcon v-if="isLoading" icon="spinner" class="fas fa-spinner fa-spin mr-2"></FontAwesomeIcon>

        {{ isLoading ? 'Удаляем...' : 'Удалить' }}
      </VButton>
      <button
          @click="$emit('cancel')"
          :disabled="isLoading"
          class="mt-3 w-full inline-flex justify-center rounded-md border border-gray-300 shadow-sm px-4 py-2 bg-white text-base font-medium text-gray-700 hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 sm:mt-0 sm:col-start-1 sm:text-sm disabled:opacity-50 transition-colors"
      >
        <i class="fas fa-times mr-2"></i>
        Отмена
      </button>
    </div>
  </VModal>
</template>

<script setup lang="ts">
import {ref} from 'vue';
import VModal from "@/components/base/VModal.vue";
import VButton from "@/components/base/VButton.vue";
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

// Props
interface Props {
  title: string;
  message: string;
}

defineProps<Props>();

// Emits
defineEmits<{
  confirm: [];
  cancel: [];
}>();

// State
const isLoading = ref(false);
</script>