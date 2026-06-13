<script setup lang="ts">
import {uuid4} from "@/utils/uuid";

interface Props {
  type?: "reset" | "submit" | "button" | undefined,
  id?: string,
  disabled?: boolean,
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  type: () => 'button',
})
</script>

<template>
  <button
      :type="props.type"
      :id="props.id" :disabled="props.disabled"
      class="block disabled:bg-gray-600 disabled:cursor-not-allowed cursor-pointer rounded-md bg-green-700 px-3.5 py-2.5 text-center text-sm font-semibold text-white shadow-xs hover:bg-green-600 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-green-900">
    <slot></slot>
  </button>
</template>

<style scoped lang="scss">

</style>