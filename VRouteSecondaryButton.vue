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
               class="cursor-pointer rounded-md px-3.5 py-2.5 text-center text-sm font-semibold border-indigo-500   hover:bg-gray-200 text-gray-900  "
  >
    <slot></slot>
  </router-link>
</template>

<style scoped lang="scss">

</style>