<template>
  <li
      @click="handleClick"
      :class="[
      'flex items-center w-full px-4 py-2 text-sm text-left hover:bg-gray-100 cursor-pointer transition duration-200',
      props.isDestructive ? 'text-red-600' : 'text-gray-700'
    ]"
      role="menuitem"
  >
    <router-link class="w-full" :to="props.to">
      <slot></slot>
    </router-link>
  </li>
</template>

<script setup lang="ts">
import {inject} from 'vue';
import type {RouteLocationRaw} from "vue-router";

// 1. Типизация Props с помощью withDefaults
// (Более явный способ, чем defineProps<{...}>())
interface Props {
  isDestructive?: boolean;
  to?: RouteLocationRaw
}

const props = withDefaults(defineProps<Props>(), {
  isDestructive: false,
  to: '/'
});

// 2. Типизация Emits
const emit = defineEmits<{
  (e: 'click', event: MouseEvent): void;
}>();

// 3. Типизация Inject
// Мы "ожидаем" получить функцию без аргументов, возвращающую void
const close = inject<() => void>('close-menu');

// 4. Типизация обработчика
const handleClick = (event: MouseEvent) => {
  // 5. 'emit' теперь строго типизирован
  emit('click', event);

  if (close) {
    close();
  }
};
</script>