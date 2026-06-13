<template>
  <div class="inline-block" ref="triggerRef">
    <div @click="toggleMenu" class="cursor-pointer">
      <slot name="trigger">
        <button class="p-2 text-gray-600 rounded-full hover:bg-gray-100 focus:outline-none">
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
               stroke="currentColor" class="w-5 h-5">
            <path stroke-linecap="round" stroke-linejoin="round"
                  d="M12 6.75a.75.75 0 110-1.5.75.75 0 010 1.5zM12 12.75a.75.75 0 110-1.5.75.75 0 010 1.5zM12 18.75a.75.75 0 110-1.5.75.75 0 010 1.5z"/>
          </svg>
        </button>
      </slot>
    </div>

    <Teleport to="body">
      <div
          v-if="isOpen"
          ref="menuRef"
          :style="menuStyles"
          class="fixed z-[9999] w-48 bg-white rounded-md shadow-lg ring-1 ring-black ring-opacity-5 focus:outline-none"
      >
        <ul class="py-1" role="menu">
          <slot></slot>
        </ul>
      </div>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import {ref, provide, onMounted, onUnmounted, nextTick, CSSProperties} from 'vue';

const isOpen = ref(false);
const triggerRef = ref<HTMLElement | null>(null);
const menuRef = ref<HTMLElement | null>(null);
const menuStyles = ref<CSSProperties>({});

// Функция для расчета позиции
const updatePosition = () => {
  if (!isOpen.value || !triggerRef.value) return;

  const rect = triggerRef.value.getBoundingClientRect();

  // Вычисляем координаты (под кнопкой, выравнивание по правому краю)
  menuStyles.value = {
    top: `${rect.bottom + window.scrollY + 5}px`,
    left: `${rect.right - 192}px`, // 192px — это ширина w-48 (12rem * 16px)
    position: 'absolute'
  };
};

const toggleMenu = async (e: MouseEvent) => {
  e.stopPropagation();
  isOpen.value = !isOpen.value;

  if (isOpen.value) {
    await nextTick();
    updatePosition();
  }
};

const closeMenu = () => {
  isOpen.value = false;
};

const handleOutsideClick = (event: MouseEvent) => {
  const target = event.target as Node;
  const isClickInside = triggerRef.value?.contains(target) || menuRef.value?.contains(target);

  if (!isClickInside) {
    closeMenu();
  }
};

// Важно: отслеживаем скролл и изменение размеров окна
onMounted(() => {
  document.addEventListener('click', handleOutsideClick);
  window.addEventListener('scroll', updatePosition, true); // true для перехвата скролла внутри таблицы
  window.addEventListener('resize', updatePosition);
});

onUnmounted(() => {
  document.removeEventListener('click', handleOutsideClick);
  window.removeEventListener('scroll', updatePosition, true);
  window.removeEventListener('resize', updatePosition);
});

provide('close-menu', closeMenu);
</script>