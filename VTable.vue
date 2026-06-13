<script setup lang="ts">

</script>

<template>
  <div class="bg-white    border border-gray-200 table-wrapper ">

    <table class="min-w-full divide-y divide-gray-200">
      <thead class="bg-gray-50">
      <slot name="thead"></slot>
      </thead>
      <tbody class="bg-white divide-y divide-gray-200">
      <slot name="tbody"></slot>
      </tbody>
    </table>

  </div>
</template>

<style scoped lang="scss">
.table-wrapper {
  max-height: 100%;
  height: 100%;
  overflow-y: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  border-bottom: 1px solid #e5e7eb;
}


</style>