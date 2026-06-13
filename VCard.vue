<script setup lang="ts">
interface Props {
  title?: string
  subtitle?: string
  bordered?: boolean
  hover?: boolean
}

withDefaults(defineProps<Props>(), {
  bordered: true,
  hover: false
})
</script>

<template>
  <div
      class="bg-white rounded-xl shadow-sm"
      :class="[
      bordered ? 'border border-gray-200' : '',
      hover ? 'transition-all duration-200 hover:shadow-md hover:-translate-y-1' : ''
    ]"
  >
    <!-- Header -->
    <div
        v-if="title || subtitle || $slots.header"
        class="px-5 py-3 border-b border-gray-200 bg-gray-50 rounded-t-xl"
    >
      <slot name="header">
        <h5 v-if="title" class="text-lg font-semibold text-gray-900">
          {{ title }}
        </h5>
        <p v-if="subtitle" class="text-sm text-gray-500">
          {{ subtitle }}
        </p>
      </slot>
    </div>

    <!-- Body -->
    <div class="p-5">
      <slot/>
    </div>

    <!-- Footer -->
    <div
        v-if="$slots.footer"
        class="px-5 py-3 border-t border-gray-200 bg-gray-50 rounded-b-xl"
    >
      <slot name="footer"/>
    </div>
  </div>
</template>