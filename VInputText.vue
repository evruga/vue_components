<script setup lang="ts">
import {computed} from "vue";
import {uuid4} from '@/utils/uuid';

interface Props {
  modelValue: string | number | undefined;
  label: string;
  name?: string;
  id?: string;
  className?: string;
  placeholder?: string;
  type?: string;
  required?: boolean;
  disabled?: boolean;
  error?: string;
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  name: () => uuid4(),
  className: '',
  placeholder: '',
  type: 'text',
  disabled: false,
  required: false,
  error: '',
});

const emit = defineEmits<{
  "update:modelValue": [value: string | undefined | number];
}>();

const value = computed({
  get: () => props.modelValue,
  set: (val) => emit("update:modelValue", val),
});
</script>

<template>
  <div>
    <label
        v-if="props.label"
        :for="props.id"
        :class="{ 'text-gray-400': props.disabled }"
        class="block text-sm/6 font-semibold mb-1"
    >
      {{ props.label }}
      <span v-if="props.required" class="text-red-600">*</span>
    </label>

    <div>
      <input
          :id="props.id"
          v-model="value"
          :disabled="props.disabled"
          :required="props.required"
          :type="props.type"
          :name="props.name"
          style="min-height: 38px"
          :placeholder="props.placeholder"
          :class="[
          props.error ? 'border-red-500' : 'border-gray-300',
          props.className,
        ]"
          class="block w-full px-3 py-2 disabled:bg-gray-200 border rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
      />
    </div>

    <p v-if="props.error" class="mt-1 text-sm text-red-600">
      {{ props.error }}
    </p>
  </div>
</template>

<style scoped lang="scss"></style>