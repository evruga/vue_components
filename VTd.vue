<script setup lang="ts">
interface Props {
  className?: string | any
  colspan?: string
}

const props = withDefaults(defineProps<Props>(), {
  className: '',
  colspan: '0'
});
</script>

<template>
  <td :colspan="props.colspan" class="px-3 py-2   whitespace-nowrap text-xs" :class="props.className">
    <slot></slot>
  </td>
</template>

<style scoped lang="scss">
td {
  border-right: 1px solid #e5e7eb;

  &:last-child {
    border-right: none;
  }
}
</style>