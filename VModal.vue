<script setup lang="ts">
import {ref} from "vue";
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

// Props
interface Props {
  title: string;
}

const props = withDefaults(defineProps<Props>(), {});
const emit = defineEmits<{
  close: [];
}>();

// --- Логика перетаскивания (Drag) ---
const position = ref({x: 0, y: 0});
const isDragging = ref(false);
const startPos = ref({x: 0, y: 0});

const startDrag = (e: MouseEvent) => {
  isDragging.value = true;
  // Запоминаем изначальное смещение клика относительно текущей позиции окна
  startPos.value = {
    x: e.clientX - position.value.x,
    y: e.clientY - position.value.y
  };

  // Вешаем слушатели на document, чтобы окно не "отлипало", если мышь движется быстро
  document.addEventListener('mousemove', onDrag);
  document.addEventListener('mouseup', stopDrag);
};

const onDrag = (e: MouseEvent) => {
  if (!isDragging.value) return;
  // Вычисляем новую позицию
  position.value = {
    x: e.clientX - startPos.value.x,
    y: e.clientY - startPos.value.y
  };
};

const stopDrag = () => {
  isDragging.value = false;
  document.removeEventListener('mousemove', onDrag);
  document.removeEventListener('mouseup', stopDrag);
};
</script>

<template>
  <teleport to="body">
    <div class="fixed inset-0 z-10 overflow-y-auto" aria-labelledby="modal-title" role="dialog" aria-modal="true">
      <div class="flex items-end justify-center min-h-screen  text-center sm:block  ">
        <div
            @click="$emit('close')"
            class="fixed inset-0 bg-gray-900/75 bg-opacity-75 transition-opacity z-0"
        ></div>

        <div
            class="z-50 relative inline-block align-bottom bg-white rounded-lg  text-left overflow-hidden shadow-xl sm:my-8 sm:align-middle sm:max-w-2xl sm:w-full  "
            :class="[isDragging ? '' : 'transition-all']"
            :style="{ transform: `translate(${position.x}px, ${position.y}px)` }"
        >
          <div
              class="flex items-center justify-between mb-6 cursor-move bg-gray-200/75 p-4 py-2"
              @mousedown="startDrag"
          >
            <h3 class="text-lg font-medium text-gray-900 select-none" id="modal-title">
              {{ props.title }}
            </h3>

            <button
                @mousedown.stop
                @click="$emit('close')"
                class="text-white-400 hover:text-gray-600 transition-colors cursor-pointer"
            >
              <FontAwesomeIcon icon="times" class="text-xl"></FontAwesomeIcon>
            </button>
          </div>

          <div class="m-4">
            <slot></slot>
          </div>

        </div>
      </div>
    </div>
  </teleport>
</template>

<style scoped lang="scss">
</style>