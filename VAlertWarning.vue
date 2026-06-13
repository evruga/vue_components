<script setup lang="ts">

</script>

<template>
  <div class="flex items-center p-4 text-sm font-medium text-yellow-800 rounded-lg mb-2 bg-yellow-50" role="alert">
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="w-5 h-5 mr-3">
      <path fill-rule="evenodd"
            d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-8-5a.75.75 0 01.75.75v4.5a.75.75 0 01-1.5 0v-4.5A.75.75 0 0110 5zm0 10a1 1 0 100-2 1 1 0 000 2z"
            clip-rule="evenodd"/>
    </svg>
    <div>
      <slot></slot>
    </div>
  </div>
</template>

<style scoped lang="scss">

</style>