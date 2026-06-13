<template>
  <div class="w-full max-w-2xl mx-auto">
    <div class="overflow-x-auto pb-1 -mb-1">
      <div
          :class="[
          'space-x-1 rounded-lg bg-gray-100 p-1',
          fullWidth ? 'flex w-full' : 'inline-flex'
        ]"
          role="tablist"
      >
        <button
            v-for="(tab, index) in tabs"
            :key="tab[valueKey] || index"
            @click="setActiveTab(tab[valueKey])"
            :class="[
            'rounded-md py-1.5 text-sm cursor-pointer font-medium transition-all duration-200 focus:outline-none focus:ring-2 ring-white/60 ring-offset-1 ring-offset-blue-400 whitespace-nowrap',
            fullWidth ? 'w-full' : 'px-4',
            activeTab === tab[valueKey]
              ? 'text-white bg-indigo-600 shadow-sm'
              : 'text-gray-500 hover:bg-indigo-200/50 hover:text-gray-700'
          ]"
            role="tab"
            :aria-selected="activeTab === tab[valueKey]"
        >
          {{ tab[labelKey] }}
        </button>
      </div>
    </div>

    <div class="mt-2" v-if="props.showTabs">
      <div
          v-for="(tab, index) in tabs"
          :key="tab[valueKey] || index"
          v-show="activeTab === tab[valueKey]"
          class="rounded-lg bg-white p-3 ring-white/60 ring-offset-1 focus:outline-none focus:ring-2 shadow-sm border border-gray-100"
      >
        <slot :name="tab[valueKey]"></slot>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import {computed, ref} from 'vue'

const props = withDefaults(defineProps<{
  tabs: Record<string, any>[]
  modelValue?: string | number
  defaultTab?: string | number
  valueKey: string | number
  labelKey: string
  fullWidth?: boolean
  showTabs?: boolean
}>(), {
  valueKey: 'name',
  labelKey: 'label',
  fullWidth: false,
  showTabs: true
})

// const emit = defineEmits<{
//   (e: 'update:modelValue', value: string | number): void
// }>()

// const activeTab = computed({
//   get() {
//     return props.defaultTab ?? props.tabs[0]?.[props.valueKey]
//   },
//   set(value) {
//     emit('update:modelValue', value)
//   }
// })

const setActiveTab = (value: string | number) => {
  activeTab.value = value

}
const model = defineModel<string | number>()
const internalTab = ref(props.defaultTab ?? props.tabs[0]?.[props.valueKey])

const activeTab = computed({
  get: () => model.value ?? internalTab.value,
  set: (val) => {
    internalTab.value = val
    model.value = val
  }
})
</script>