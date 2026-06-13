<script setup lang="ts">
interface Props {
  title: string;
  sub_title?: string;

}

const props = withDefaults(defineProps<Props>(), {
  title: '',
  sub_title: '',
});
</script>

<template>
  <div class="flex justify-between items-center">

    <div class="flex justify-start items-center">
      <slot name="before_header"></slot>
      <div>
        <h2 class="text-base/7 font-semibold text-gray-900">{{ props.title }}</h2>
        <p class="mt-1 text-sm/6 text-gray-600">{{ props.sub_title }}</p>
      </div>
    </div>
    <div>
      <slot></slot>
    </div>
  </div>

</template>

<style scoped lang="scss">

</style>