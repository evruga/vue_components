<template>
  <div class="fixed top-4 right-4 flex flex-col gap-2 z-50 w-80">
    <transition-group name="fade" tag="div" class="flex flex-col gap-2">
      <div
          v-for="error in errors"
          :key="error.id"
          class="bg-red-50 border border-red-300 text-red-700 px-3 py-2 rounded-lg shadow text-sm"
      >
        <div class="flex items-start justify-between gap-2">
          <div class="flex flex-col gap-0.5 min-w-0">
            <span class="font-semibold  ">{{ error.message }}</span>
            <span v-if="error.detail" class="text-red-500 text-xs ">{{ error.detail }}</span>
          </div>
          <button @click="removeError(error.id)" class="text-red-400 hover:text-red-600 flex-shrink-0 mt-0.5">
            <FontAwesomeIcon icon="times"/>
          </button>
        </div>
      </div>
    </transition-group>
  </div>
</template>

<script setup lang="ts">
import {globalErrors as errors} from '@/utils/errors'
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

function removeError(id: number) {
  const index = errors.findIndex((e) => e.id === id)
  if (index !== -1) errors.splice(index, 1)
}
</script>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: all 0.3s;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateX(20px);
}
</style>