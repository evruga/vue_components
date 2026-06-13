<script setup lang="ts">
import {ref, computed} from "vue";

interface Props {
  title: string,
  description?: string,
  className?: string,
  open?: boolean,
  columns?: number, // количество колонок
}

const props = withDefaults(defineProps<Props>(), {
  description: "",
  className: "",
  open: true,
  columns: 2, // по умолчанию 2 колонки
})

const isOpen = ref(props.open)

// динамический класс для сетки
const gridClass = computed(() => {
  return `grid grid-cols-1 md:grid-cols-${props.columns} gap-4`
})
</script>

<template>
  <div
      :class="[
      'bg-white rounded-md shadow-sm border border-gray-200',
      props.className
    ]"
  >
    <!-- Заголовок -->
    <button
        type="button"
        @click="isOpen = !isOpen"
        class="w-full flex items-center justify-between px-2 py-1 text-left"
    >
      <div>
        <h3 class="text-md text-gray-400">
          {{ props.title }}
        </h3>
        <p v-if="props.description" class="text-sm text-gray-500 mt-1">
          {{ props.description }}
        </p>
      </div>
      <svg
          :class="[
          'w-5 h-5 text-gray-500 transition-transform duration-300',
          isOpen ? 'rotate-180' : 'rotate-0'
        ]"
          fill="none" stroke="currentColor" stroke-width="2"
          viewBox="0 0 24 24"
      >
        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
      </svg>
    </button>

    <!-- Контент -->
    <div v-show="isOpen" class="px-2 pb-3 overflow-hidden">
      <div :class="gridClass">
        <slot/>
      </div>
    </div>
  </div>
</template>