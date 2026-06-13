<script setup lang="ts">
import {ref, watch} from "vue";
import {uuid4} from "@/utils/uuid";

interface Option extends Record<string, any> {
}

interface Props {
  modelValue: Array<string | number>, // массив значений
  label: string,
  options: Option[],
  name?: string,
  id?: string,
  className?: string,
  required?: boolean,
  disabled?: boolean,
  keyID?: string,
  keyValue?: string,
  placeholder?: string,
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  name: () => uuid4(),
  className: () => "",
  required: () => false,
  disabled: () => false,
  keyID: () => "id",
  keyValue: () => "name",
  placeholder: () => "Выберите...",
});

const emit = defineEmits<{
  "update:modelValue": [value: Array<string | number>],
}>();

// локальное состояние
const value = ref<Array<string | number>>([...props.modelValue]);

// если родитель меняет modelValue → обновляем локальное значение
watch(
    () => props.modelValue,
    (val) => {
      if (JSON.stringify(val) !== JSON.stringify(value.value)) {
        value.value = [...(val ?? [])];
      }
    }
);

const handleChange = (event: Event) => {
  const target = event.target as HTMLSelectElement;
  if (!target.value) return;

  const val = isNaN(Number(target.value)) ? target.value : Number(target.value);

  if (!value.value.includes(val)) {
    const updated = [...value.value, val];
    value.value = updated;
    emit("update:modelValue", updated);
  }

  // сбрасываем select после выбора
  target.value = "";
};

const removeItem = (id: string | number) => {
  const updated = value.value.filter((v) => v !== id);
  value.value = updated;
  emit("update:modelValue", updated);
};
</script>


<template>
  <div>
    <label :class="{'text-gray-400': props.disabled}" :for="props.id" class="block text-sm font-semibold ">
      {{ props.label }}
      <span class="text-red-600">{{ props.required ? "*" : "" }}</span>
    </label>

    <div class="mt-1">
      <select
          :id="props.id"
          :name="props.name"
          :required="props.required"
          :disabled="props.disabled"
          @change="handleChange"
          :class="[props.required ? 'border-red-200' : 'border-gray-300', props.className]"
          class="block w-full px-3 py-2 border rounded-md disabled:bg-gray-200 shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
      >
        <option value="" :class="{'text-gray-400': props.disabled}">{{ props.placeholder }}</option>
        <option
            v-for="opt in props.options"
            :key="opt[props.keyID!]"
            :value="opt[props.keyID!]"
            :disabled="value.includes(opt[props.keyID!])"
        >
          {{ opt[props.keyValue!] }}
        </option>
      </select>
    </div>

    <!-- Выбранные элементы -->
    <TransitionGroup
        name="fade"
        tag="div"
        class="mt-2 flex flex-wrap gap-2"
    >
      <span
          v-for="item in props.options.filter(f => value.includes(f[props.keyID!]))"
          :key="item[props.keyID!]"
          class="px-2 py-1 bg-indigo-100 text-indigo-700 rounded-lg text-sm flex items-center gap-1"
      >
        {{ item[props.keyValue!] }}
        <button
            type="button"
            class="text-red-500 hover:text-red-700 ml-1"
            @click="removeItem(item[props.keyID!])"
        >
          ✕
        </button>
      </span>
    </TransitionGroup>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: all 0.25s ease;
}

.fade-enter-from {
  opacity: 0;
  transform: scale(0.9);
}

.fade-leave-to {
  opacity: 0;
  transform: scale(0.9);
}
</style>