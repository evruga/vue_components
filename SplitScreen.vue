<script setup lang="ts">
import {ref, computed, onMounted, onUnmounted} from 'vue'

// Состояние высоты в пикселях
const topPanelHeight = ref<number>(300)
const containerHeight = ref<number>(0)
const isDragging = ref<boolean>(false)
const containerRef = ref<HTMLDivElement | null>(null)

const RESIZER_HEIGHT = 8 // Высота разделителя из CSS

// Вычисляем высоту нижней панели в px
const bottomPanelHeight = computed(() => {
  return Math.max(0, containerHeight.value - topPanelHeight.value - RESIZER_HEIGHT)
})

// Следим за изменением размера окна, чтобы обновлять общую высоту
const updateContainerHeight = () => {
  if (containerRef.value) {
    containerHeight.value = containerRef.value.offsetHeight
  }
}

let resizeObserver: ResizeObserver | null = null

onMounted(() => {
  updateContainerHeight()
  resizeObserver = new ResizeObserver(updateContainerHeight)
  if (containerRef.value) resizeObserver.observe(containerRef.value)
})

const startDrag = () => {
  isDragging.value = true
  window.addEventListener('mousemove', onDrag)
  window.addEventListener('mouseup', stopDrag)
  document.body.style.userSelect = 'none'
  document.body.style.cursor = 'row-resize'
}

const onDrag = (e: MouseEvent) => {
  if (!isDragging.value || !containerRef.value) return

  const containerRect = containerRef.value.getBoundingClientRect()

  // Вычисляем новую высоту верхней панели в px
  let newHeight = e.clientY - containerRect.top

  // Ограничения в пикселях (например, от 100px до "высота минус 100px")
  const minHeight = 100
  const maxHeight = containerHeight.value - 100

  if (newHeight < minHeight) newHeight = minHeight
  if (newHeight > maxHeight) newHeight = maxHeight

  topPanelHeight.value = newHeight
}

const stopDrag = () => {
  isDragging.value = false
  window.removeEventListener('mousemove', onDrag)
  window.removeEventListener('mouseup', stopDrag)
  document.body.style.userSelect = ''
  document.body.style.cursor = ''
}

onUnmounted(() => {
  stopDrag()
  if (resizeObserver) resizeObserver.disconnect()
})
</script>

<template>
  <div class="split-container" ref="containerRef">

    <div
        class="panel top-panel"
        :style="{ height: topPanelHeight + 'px' }"
    >
      <slot name="first_screen"></slot>
    </div>

    <div
        class="resizer"
        :class="{ 'active': isDragging }"
        @mousedown="startDrag"
    >
      <div class="handle"></div>
    </div>

    <div
        class="panel bottom-panel"
        :style="{ height: bottomPanelHeight + 'px' }"
    >

      <slot name="second_screen"></slot>
    </div>

  </div>
</template>

<style scoped>
.split-container {
  display: flex;
  flex-direction: column;
  height: calc(100vh - 64px);
  width: 100%;
  overflow: hidden;
}

.panel {
  overflow: auto;
  box-sizing: border-box;
  width: 100%;
}

.bottom-panel {
  padding-bottom: 60px;
  flex-grow: 1; /* Позволяет забирать остаток, если расчет px чуть не совпал */
}

.resizer {
  height: 8px; /* Это значение RESIZER_HEIGHT в JS */
  background-color: #111828;
  cursor: row-resize;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-shrink: 0;
  width: 100%;
}

.resizer:hover, .resizer.active {
  background-color: oklch(58.5% 0.233 277.117);
}

.handle {
  width: 40px;
  height: 2px;
  background-color: #fff;
  border-radius: 2px;
}
</style>