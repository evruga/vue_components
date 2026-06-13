<script setup lang="ts">

import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

interface Props {
  title: string;
  icon?: string;
  sub_title?: string;

}

const props = withDefaults(defineProps<Props>(), {
  title: '',
  icon: '',
  sub_title: '',
});

</script>

<template>


  <header class="main-header bg-white shadow-sm border-b border-gray-200">
    <div class="px-4 sm:px-6 h-full lg:px-3">
      <div class="flex justify-between items-center py-1">
        <div class="flex items-center gap-3">
          <!--          <FontAwesomeIcon :icon="props.icon" v-if="props.icon" class="fa-2x  text-indigo-600 w-2 "></FontAwesomeIcon>-->
          <div class="flex flex-col h-full ">
            <h1 class="text-2xl   text-gray-900">

              {{ props.title }}
            </h1>
            <p class=" mb-1 text-sm text-gray-600">
              {{ props.sub_title }}
            </p>
          </div>

        </div>
        <slot name="buttons"></slot>
      </div>
    </div>
  </header>

</template>

<style scoped lang="scss">
.main-header {
  height: 64px;
}
</style>