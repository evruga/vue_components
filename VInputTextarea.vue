<script setup lang="ts">
import {ref, watch} from "vue";
import {uuid4} from '@/utils/uuid';

interface Props {
  modelValue: string | number | any,
  label: string,
  name?: string,
  id?: string,
  className?: string,
  required?: boolean,
  disabled?: boolean,
  rows?: number,
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  name: () => uuid4(),
  className: () => '',
  rows: () => 4

})
const emit = defineEmits<{
  "update:modelValue": [value: string | number],
}>()

// локальное состояние
const value = ref(props.modelValue)

// следим за изменением от родителя
watch(
    () => props.modelValue,
    (val) => {
      value.value = val
    }
)

const handleInput = () => {
  emit("update:modelValue", value.value) // обновляем v-model

}
</script>

<template>
  <div>
    <div class="flex justify-between items-center">
      <label :for="props.id"
             class="block text-sm/6 font-semibold disabled:bg-gray-200">
        {{ props.label }} <span class="text-red-600">{{ props.required ? '*' : '' }}</span> </label>
      <slot name="label_block"></slot>
    </div>


    <div class="mt-1">
      <textarea :rows="props.rows" :disabled="props.disabled"
                :class="[props.required ? 'border-red-200' :'border-gray-300 ']"
                :id="props.id" @input="handleInput"
                :required="props.required"
                v-model="value" type="text" :name="props.name"
                class=" disabled:bg-gray-200 disabled:cursor-not-allowed block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"></textarea>
    </div>
  </div>
</template>

<style scoped lang="scss">

</style>