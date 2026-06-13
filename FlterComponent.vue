<script setup lang="ts">
import {ref, watch} from "vue"
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome"

interface Props {
  modelValue: string,
  placeholder: string,
}

const props = defineProps<Props>()

const emit = defineEmits<{
  "update:modelValue": [value: string]
  search: [value: string]
}>()

// локальное состояние
const text = ref(props.modelValue)

// следим за изменением от родителя
watch(
    () => props.modelValue,
    (val) => {
      text.value = val
    }
)

const handleSearch = () => {
  emit("update:modelValue", text.value) // обновляем v-model
  emit("search", text.value)            // отдельное событие
}
</script>

<template>
  <div class="bg-white shadow-sm border-b border-gray-200">
    <div class="px-4 sm:px-6 lg:px-8 py-4">
      <div class="flex flex-row  gap-2">
        <div class=" w-[400px]">
          <div class=" ">
            <input
                v-model="text"
                @input="handleSearch"
                type="text"
                :placeholder="props.placeholder"
                class="block w-full pl-10 pr-3 py-2 border border-gray-300 rounded-md leading-5 bg-white placeholder-gray-500 focus:outline-none focus:placeholder-gray-400 focus:ring-1 focus:ring-indigo-500 focus:border-indigo-500"
            />
            <FontAwesomeIcon
                :icon="['fas', 'search']"
                class="absolute left-3 top-2.5 text-gray-400"
            />
          </div>
        </div>

        <slot name="additional"></slot>
      </div>
    </div>
  </div>
</template>