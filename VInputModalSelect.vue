<script setup lang="ts" generic="T extends BaseOption">
import {ref, computed, watch} from "vue";
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";
import {uuid4} from "@/utils/uuid";

export interface BaseOption {
  id?: number | string;
  name?: string;

  [key: string]: any;
}

type Props = {
  modelValue: string | number | null | any;
  label: string;
  nullKey?: string | null | number;
  options: BaseOption[];
  placeholder?: string;
  required?: boolean;
  title?: string;
  id?: string;
  formatter?: (item: any) => string | any;
  onOpen?: () => void | Promise<void>;
};

const props = withDefaults(defineProps<Props>(), {
  placeholder: "Выберите...",
  required: false,
  nullKey: null,
  id: () => uuid4(),
  formatter: (item: any) => item?.name ?? JSON.stringify(item),
  onOpen: () => {
  },
});

const emit = defineEmits<{
  "update:modelValue": [value: string | number | null];
  "change": [value: string | number | null];
}>();

const isOpen = ref(false);
const search = ref("");
const selected = ref<string | number | null>(props.modelValue);

watch(
    () => props.modelValue,
    (val) => {
      selected.value = val;
    }
);

function openModal() {
  isOpen.value = true;
  if (props.onOpen) props.onOpen();
}

const filteredOptions = computed(() => {
  const query = search.value.toLowerCase().trim();
  if (!query) return props.options;

  return props.options.filter((opt) => {
    const byName = (opt.name ?? "").toLowerCase().includes(query);

    const formatted = props.formatter(opt);
    const byFormatted =
        typeof formatted === "string"
            ? formatted.replace(/<[^>]*>/g, "").toLowerCase().includes(query) // strip HTML-тегов если formatter возвращает разметку
            : false;

    return byName || byFormatted;
  });
});

const selectItem = (id: string | number | any) => {
  selected.value = id;
  emit("update:modelValue", id);
  emit("change", id);
  isOpen.value = false;
  search.value = "";
};

const clearSelection = () => {
  const val = props.nullKey;
  selected.value = val;
  emit("update:modelValue", val);
  emit("change", val);
};

const selectedOption = computed(() =>
    props.options.find((o) => o.id === selected.value)
);
</script>

<template>
  <div class="relative w-full">
    <label class="block text-sm/6 font-semibold">
      {{ props.label }}
      <span v-if="props.required" class="text-red-600">*</span>
    </label>

    <button
        :id="props.id"
        type="button"
        @click="openModal"
        :class="[
        'w-full px-3 py-1 mt-1 border rounded-md shadow-sm text-left bg-white focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm flex items-center justify-between transition-colors',
        props.required && !selected ? 'border-red-300' : 'border-gray-300'
      ]"
    >
      <span class="truncate pr-2 py-1 flex-1">
        <span
            v-if="selected !== props.nullKey && selected !== undefined && selected"
            v-html="props.formatter(selectedOption)"
        ></span>
        <span v-else class="text-gray-400">{{ props.placeholder }}</span>
      </span>

      <span class="flex items-center gap-2">
        <span
            v-if="selected !== props.nullKey && selected !== undefined && selected"
            @click.stop="clearSelection"
            class="text-gray-400 hover:text-red-500 cursor-pointer p-1 transition-colors"
            title="Очистить"
        >
          <FontAwesomeIcon icon="times" class="text-sm"/>
        </span>
        <FontAwesomeIcon icon="chevron-down" class="text-gray-400 text-[10px]"/>
      </span>
    </button>

    <div class="absolute w-full opacity-0 pointer-events-none overflow-hidden" style="height: 1px; top: 50px">
      <input
          :value="selected === props.nullKey ? '' : selected"
          :required="props.required"
          tabindex="-1"
      />
    </div>

    <div
        v-if="isOpen"
        class="fixed inset-0 flex items-start pt-10 justify-center bg-black/40 z-50 p-4"
        @click.self="isOpen = false"
    >
      <div class="bg-white rounded-xl shadow-2xl w-full max-w-md p-4 relative animate-in fade-in zoom-in duration-200">
        <div class="flex justify-between items-center mb-4">
          <h3 class="text-lg font-bold text-gray-800">{{ props.title || props.label }}</h3>
          <button @click="isOpen = false" class="text-gray-400 hover:text-gray-600 p-1">
            <FontAwesomeIcon icon="times" class="text-lg"/>
          </button>
        </div>

        <div class="relative mb-3">
          <input
              v-model="search"
              type="text"
              placeholder="Поиск..."
              class="w-full border border-gray-300 px-3 py-2 rounded-md text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
              autofocus
          />
        </div>

        <div class="max-h-64 border-gray-300 overflow-y-auto divide-y divide-gray-100 border rounded-md">
          <div
              v-for="opt in filteredOptions"
              :key="opt.id"
              @click="selectItem(opt.id)"
              class="w-full text-left px-4 py-3 hover:bg-indigo-50 flex justify-between items-center cursor-pointer transition-colors"
          >
            <div class="text-sm text-gray-700" v-html="props.formatter(opt)"></div>
            <span v-if="opt.id === selected" class="text-indigo-600">
              <FontAwesomeIcon icon="check"/>
            </span>
          </div>

          <p v-if="filteredOptions.length === 0" class="text-center text-gray-400 py-6 text-sm">
            Ничего не найдено
          </p>
        </div>
      </div>
    </div>
  </div>
</template>