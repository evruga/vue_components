<script setup lang="ts">
import {ref, watch} from "vue";
import {uuid4} from "@/utils/uuid";

interface Option extends Record<string, any> {
}

interface Group {
  group: string;
  options: Option[];
}

interface Props {
  modelValue: string | number | null,
  label: string,
  options: Group[],
  name?: string,
  id?: string,
  className?: string,
  required?: boolean,
  keyID?: string,
  keyValue?: string,
  placeholder?: string,
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  name: () => uuid4(),
  className: () => "",
  required: () => false,
  keyID: () => "id",
  keyValue: () => "name",
  placeholder: () => "Выберите...",
});

const emit = defineEmits<{
  "update:modelValue": [value: string | number | null],
}>()

const value = ref(props.modelValue);

watch(
    () => props.modelValue,
    (val) => {
      value.value = val;
    }
);

const handleChange = () => {
  emit("update:modelValue", value.value);
};
</script>

<template>
  <div>
    <label :for="props.id" class="block text-sm font-semibold">
      {{ props.label }}
      <span class="text-red-600">{{ props.required ? "*" : "" }}</span>
    </label>
    <div class="mt-1">
      <select
          :id="props.id"
          :name="props.name"
          v-model="value"
          @change="handleChange"
          :required="props.required"
          :class="[props.required ? 'border-red-200' : 'border-gray-300', props.className]"
          class="block w-full px-3 py-2 border rounded-md shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
      >
        <option value="" disabled selected v-if="props.required">{{ props.placeholder }}</option>

        <optgroup
            v-for="(group, gIndex) in props.options"
            :key="gIndex"
            :label="group.group"
        >
          <option
              v-for="opt in group.options"
              :key="opt[props.keyID!]"
              :value="opt[props.keyID!]"
          >
            {{ opt[props.keyValue!] }}
          </option>
        </optgroup>
      </select>
    </div>
  </div>
</template>

<style scoped lang="scss">

</style>