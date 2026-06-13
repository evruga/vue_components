<script setup lang="ts">
interface Props {
  className?: string
  colspan?: string
  style?: string
}

const props = withDefaults(defineProps<Props>(), {
  style: '',
  className: '',
  colspan: '0'
});
</script>

<template>
  <th :colspan="props.colspan"
      :style="props.style"
      class="px-3 py-1 text-left text-xs border-gray-700 font-medium text-gray-500 uppercase tracking-wider">
    <slot></slot>
  </th>
</template>

<style scoped lang="scss">
th {
  position: sticky;
  top: 0;
  background: #e5e7eb; /* обязательно */
  z-index: 10;
  border-right: 1px solid #f0f3f4;
  text-wrap: nowrap;

  &:last-child {
    border-right: none;
  }
}

</style>