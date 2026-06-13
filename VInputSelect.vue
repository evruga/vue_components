<script setup lang="ts" generic="T extends Record<string, any>">
import {computed} from "vue";
import {uuid4} from "@/utils/uuid";

interface Props {
  modelValue: string | number | null | undefined;
  label: string;
  options: T[];
  name?: string;
  id?: string;
  className?: string;
  required?: boolean;
  disabled?: boolean;
  keyID?: keyof T;
  keyValue?: keyof T;
  placeholder?: string;
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  name: () => uuid4(),
  className: "",
  required: false,
  disabled: false,
  keyID: "id" as any,
  keyValue: "name" as any,
  placeholder: "Выберите...",
});

const emit = defineEmits<{
  "update:modelValue": [value: string | number | null | undefined];
}>();

// Единый computed вместо ref + watch — нет риска рассинхрона
const value = computed({
  get: () => props.modelValue ?? "",
  set: (val) => emit("update:modelValue", val === "" ? null : val),
});

const selectClass = computed(() => [
  "block w-full px-3 py-2 border rounded-md shadow-sm",
  "focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500",
  "sm:text-sm transition-colors",
  props.disabled
      ? "bg-gray-100 cursor-not-allowed text-gray-400 border-gray-200"
      : props.required && !value.value
          ? "border-red-300 bg-red-50"
          : "border-gray-300 bg-white",
  props.className,
]);
</script>

<template>
  <div>
    <label :for="props.id" class="block text-sm/6 font-semibold text-gray-700">
      {{ props.label }}
      <span v-if="props.required" class="text-red-600 ml-0.5" aria-hidden="true">*</span>
    </label>

    <div class="mt-1">
      <select
          :id="props.id"
          :name="props.name"
          v-model="value"
          :required="props.required"
          :disabled="props.disabled"
          :aria-required="props.required"
          :class="selectClass"
      >
        <!-- Placeholder всегда, не только при required -->
        <option value="" disabled>{{ props.placeholder }}</option>

        <option
            v-for="opt in props.options"
            :key="String(opt[props.keyID])"
            :value="opt[props.keyID]"
        >
          {{ opt[props.keyValue] }}
        </option>

        <slot/>
      </select>
    </div>
  </div>
</template>