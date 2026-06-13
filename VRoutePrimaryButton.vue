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
               class="block disabled:bg-gray-600 disabled:cursor-not-allowed cursor-pointer rounded-md bg-indigo-500 px-3.5 py-2.5 text-center text-sm font-semibold text-white shadow-xs hover:bg-indigo-400 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-indigo-500 "
  >
    <slot></slot>
  </router-link>
</template>

<style scoped lang="scss">

</style>