<template>
  <div class="fixed top-4 right-4 flex flex-col gap-2 z-50 w-80">
    <transition-group name="fade" tag="div" class="flex flex-col gap-2">
      <div
          v-for="toast in toasts"
          :key="toast.id"
          :class="[
            'px-3 py-2 rounded-lg shadow text-sm border flex items-start justify-between gap-2',
            toast.type === 'success' && 'bg-green-50 border-green-300 text-green-700',
            toast.type === 'error'   && 'bg-red-50 border-red-300 text-red-700',
            toast.type === 'info'    && 'bg-blue-50 border-blue-300 text-blue-700',
            toast.type === 'warning' && 'bg-yellow-50 border-yellow-300 text-yellow-700',
          ]"
      >
        <span class="font-semibold">{{ toast.message }}</span>
        <button @click="remove(toast.id)" class="flex-shrink-0 opacity-50 hover:opacity-100 mt-0.5">✕</button>
      </div>
    </transition-group>
  </div>
</template>

<script setup lang="ts">
import {inject} from 'vue'
import type {Toast} from '@/main'

const toasts = inject('toasts') as Toast[]

function remove(id: number) {
  const index = toasts.findIndex((t) => t.id === id)
  if (index !== -1) toasts.splice(index, 1)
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