<script setup lang="ts">
import {computed} from "vue";

interface Props {
  cols?: number
  sm?: number
  md?: number
  lg?: number
  xl?: number
  gap?: number
  // gapX?: number
  // gapY?: number
}

const props = withDefaults(defineProps<Props>(), {
  cols: 1,
  sm: 1,
  md: 2,
  lg: 2,
  xl: 2,
  gap: 4,
  // gapX: 4,
  // gapY: 4,
})

const gridClasses = computed(() => {
  return [
    `grid`,
    `grid-cols-${props.cols}`,
    // `gap-x-${props.gapX}`,
    // `gap-y-${props.gapY}`,
    `gap-${props.gap}`,
    props.sm ? `sm:grid-cols-${props.sm}` : "",
    props.md ? `md:grid-cols-${props.md}` : "",
    props.lg ? `lg:grid-cols-${props.lg}` : "",
    props.xl ? `xl:grid-cols-${props.xl}` : "",
  ].join(" ")
})
</script>

<template>
  <div :class="gridClasses">
    <slot></slot>
  </div>
</template>

<style scoped lang="scss">

</style>