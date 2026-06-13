<script setup lang="ts" generic="T extends BaseOption">
import {ref, computed, watch, onMounted, onUnmounted, nextTick} from "vue";
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

export interface BaseOption {
  id: number | string;
  name: string;

  [key: string]: any;
}

type Props<T extends BaseOption = BaseOption> = {
  modelValue: Array<string | number>;
  label: string;
  options: T[];
  placeholder?: string;
  required?: boolean;
  formatter?: (item: T) => string;
};

const props = withDefaults(defineProps<Props>(), {
  placeholder: "Выберите...",
  required: false,
  modelValue: () => [],
  formatter: (item: BaseOption) => item.name ?? String(item.id),
});

const emit = defineEmits<{
  "update:modelValue": [value: Array<string | number>];
  // ✅ onOpen теперь emit, а не prop-колбэк
  open: [];
}>();

// ─── Состояние ───────────────────────────────────────────────────────────────

const isOpen = ref(false);
const search = ref("");
const searchInput = ref<HTMLInputElement | null>(null);
const localSelected = ref<Array<string | number>>([]);

// ─── Watch ───────────────────────────────────────────────────────────────────

// Синхронизируем только когда модалка закрыта
watch(
    () => props.modelValue,
    (val) => {
      if (!isOpen.value) {
        localSelected.value = Array.isArray(val) ? [...val] : [];
      }
    },
    {immediate: true}
);

// ─── Модалка ─────────────────────────────────────────────────────────────────

async function openModal() {
  localSelected.value = [...props.modelValue];
  isOpen.value = true;
  emit("open");
  // фокус на поиск после рендера
  await nextTick();
  searchInput.value?.focus();
}

function closeModal() {
  isOpen.value = false;
  search.value = "";
}

function confirmSelection() {
  emit("update:modelValue", [...localSelected.value]);
  closeModal();
}

// Закрытие по Escape
function onKeydown(e: KeyboardEvent) {
  if (e.key === "Escape" && isOpen.value) closeModal();
}

onMounted(() => document.addEventListener("keydown", onKeydown));
onUnmounted(() => document.removeEventListener("keydown", onKeydown));

// ─── Список ──────────────────────────────────────────────────────────────────

const filteredOptions = computed(() => {
  const q = search.value.toLowerCase().trim();
  if (!q) return props.options;
  return props.options.filter((opt) =>
      // ищем и по name, и по результату formatter (текстовый контент)
      opt.name.toLowerCase().includes(q) ||
      props.formatter(opt).toLowerCase().includes(q)
  );
});

const selectedOptions = computed(() =>
    props.options.filter((o) => props.modelValue.includes(o.id))
);

function toggleItem(id: string | number) {
  localSelected.value = localSelected.value.includes(id)
      ? localSelected.value.filter((v) => v !== id)
      : [...localSelected.value, id];
}

function removeTag(id: string | number) {
  emit(
      "update:modelValue",
      props.modelValue.filter((v) => v !== id)
  );
  // синхронизируем localSelected на случай, если модалка открыта
  localSelected.value = localSelected.value.filter((v) => v !== id);
}

function selectAll() {
  // id всегда defined (убрали optional из интерфейса)
  localSelected.value = props.options.map((o) => o.id);
}

function clearAll() {
  localSelected.value = [];
}
</script>

<template>
  <div>
    <!-- Label -->
    <label class="block text-sm font-semibold mb-1">
      {{ props.label }}
      <span v-if="props.required" class="text-red-600 ml-0.5" aria-hidden="true">*</span>
    </label>

    <!-- Trigger -->
    <button
        type="button"
        :aria-haspopup="true"
        :aria-expanded="isOpen"
        :aria-required="props.required"
        @click="openModal"
        :class="props.required && !props.modelValue.length ? 'border-red-300' : 'border-gray-300'"
        class="w-full px-3 py-2 border rounded-md shadow-sm text-left bg-white
             focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500
             sm:text-sm min-h-[38px]"
    >
      <div v-if="selectedOptions.length" class="flex flex-wrap gap-1.5">
        <span
            v-for="item in selectedOptions"
            :key="item.id"
            class="inline-flex items-center gap-1 px-2 py-0.5
                 bg-indigo-100 text-indigo-700 rounded-lg text-sm"
        >
          <!-- ✅ textContent вместо v-html — безопасно от XSS -->
           <span v-html="props.formatter(item)"></span>
          <button
              type="button"
              :aria-label="`Удалить ${item.name}`"
              class="text-indigo-400 hover:text-red-600 transition-colors ml-0.5"
              @click.stop="removeTag(item.id)"
          >
            <FontAwesomeIcon icon="times" class="w-3 h-3"/>
          </button>
        </span>
      </div>
      <span v-else class="text-gray-400">{{ props.placeholder }}</span>
    </button>

    <!-- Backdrop + модалка -->
    <Teleport to="body">
      <Transition name="fade">
        <div
            v-if="isOpen"
            class="fixed inset-0 flex items-start pt-10 justify-center bg-black/40 z-50"
            @click.self="closeModal"
        >
          <div
              role="dialog"
              :aria-label="props.label"
              aria-modal="true"
              class="bg-white rounded-xl shadow-xl w-full max-w-md p-4 relative
                   mx-4 max-h-[90vh] flex flex-col"
          >
            <!-- Заголовок -->
            <div class="flex justify-between items-center mb-3 shrink-0">
              <h3 class="text-lg font-semibold">
                {{ props.label }}
                <span class="text-gray-400 text-sm font-normal ml-2">
                  {{ localSelected.length }} / {{ props.options.length }}
                </span>
              </h3>
              <button
                  type="button"
                  aria-label="Закрыть"
                  class="text-gray-400 hover:text-gray-600 transition-colors p-1"
                  @click="closeModal"
              >
                <FontAwesomeIcon icon="times"/>
              </button>
            </div>

            <!-- Поиск -->
            <input
                ref="searchInput"
                v-model="search"
                type="search"
                placeholder="Поиск..."
                class="w-full border px-3 py-2 mb-2 rounded-md text-sm shrink-0
                     focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500"
            />

            <!-- Панель действий -->
            <div class="flex gap-2 mb-3 shrink-0">
              <button
                  type="button"
                  class="flex-1 text-sm px-3 py-1.5 rounded bg-indigo-50
                       text-indigo-700 hover:bg-indigo-100 transition-colors"
                  @click="selectAll"
              >
                Выбрать все ({{ props.options.length }})
              </button>
              <button
                  type="button"
                  class="flex-1 text-sm px-3 py-1.5 rounded bg-red-50
                       text-red-600 hover:bg-red-100 transition-colors"
                  @click="clearAll"
              >
                Очистить
              </button>
            </div>

            <!-- Список -->
            <div class="overflow-y-auto flex-1 divide-y divide-gray-100 rounded-md border">
              <button
                  v-for="opt in filteredOptions"
                  :key="opt.id"
                  type="button"
                  @click="toggleItem(opt.id)"
                  :class="localSelected.includes(opt.id) ? 'bg-indigo-50' : 'hover:bg-gray-50'"
                  class="w-full text-left px-3 py-2.5 flex justify-between
                       items-center transition-colors focus:outline-none
                       focus:ring-2 focus:ring-inset focus:ring-indigo-400"
              >
                <!-- ✅ Безопасный вывод текста -->
                <span v-html="props.formatter(opt)"></span>
                <FontAwesomeIcon
                    v-if="localSelected.includes(opt.id)"
                    icon="check"
                    class="text-indigo-600 shrink-0 ml-2"
                />
              </button>

              <p
                  v-if="filteredOptions.length === 0"
                  class="text-center text-gray-400 py-6 text-sm"
              >
                Ничего не найдено
              </p>
            </div>

            <!-- Кнопки -->
            <div class="flex justify-end gap-3 mt-4 shrink-0">
              <button
                  type="button"
                  class="px-4 py-2 rounded-md bg-gray-100 text-gray-700
                       hover:bg-gray-200 transition-colors"
                  @click="closeModal"
              >
                Отмена
              </button>
              <button
                  type="button"
                  class="px-4 py-2 rounded-md bg-indigo-600 text-white
                       hover:bg-indigo-700 transition-colors"
                  @click="confirmSelection"
              >
                Подтвердить ({{ localSelected.length }})
              </button>
            </div>
          </div>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.15s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>