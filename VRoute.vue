<script setup lang="ts">
import type {RouteLocationRaw} from 'vue-router'

interface Props {
  className?: string
  to?: RouteLocationRaw
}

const props = withDefaults(defineProps<Props>(), {
  className: '',
  to: '/'
})
</script>

<template>
  <router-link :to="props.to"
               class="block disabled:bg-gray-600 disabled:cursor-not-allowed  cursor-pointer text-gray-950 underline decoration-indigo-400 underline-offset-3 hover:decoration-2   "
  >
    <slot></slot>
  </router-link>
</template>

<style scoped lang="scss">

</style>