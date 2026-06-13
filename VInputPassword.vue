<script setup lang="ts">
import {ref, watch, computed} from "vue";
import {uuid4} from "@/utils/uuid";

interface Props {
  modelValue: string | undefined | null,
  label: string,
  name?: string,
  id?: string,
  className?: string,
  required?: boolean,
  disabled?: boolean,
}

const props = withDefaults(defineProps<Props>(), {
  id: () => uuid4(),
  name: () => uuid4(),
  className: () => "",
  disabled: () => false,
})

const emit = defineEmits<{
  "update:modelValue": [value: string | undefined | null],
}>()

// локальное состояние
const value = ref(props.modelValue ?? "")
const showPassword = ref(false)

// обновление извне
watch(() => props.modelValue, (val) => {
  value.value = val ?? ""
})

// отправка наверх
const handleInput = () => {
  emit("update:modelValue", value.value || undefined)
}

// ---------- Проверка сложности ----------
const rules = {
  length: (v: string) => v.length >= 8,
  upper: (v: string) => /[A-Z]/.test(v),
  lower: (v: string) => /[a-z]/.test(v),
  number: (v: string) => /[0-9]/.test(v),
  special: (v: string) => /[!@#$%^&*()_\-+=]/.test(v),
}

// Компьютед: пароль сильный?
const isStrong = computed(() =>
    value.value && Object.values(rules).every(fn => fn(value.value))
)

// ---------- Генерация ----------
function generatePassword() {
  const chars =
      "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()_+-=";

  let pass = "";
  for (let i = 0; i < 12; i++) {
    pass += chars[Math.floor(Math.random() * chars.length)];
  }

  value.value = pass;
  handleInput();
}
</script>

<template>
  <div>
    <label :for="props.id"
           :class="{'text-gray-400': props.disabled}"
           class="block text-sm/6 font-semibold">
      {{ props.label }}
      <span v-if="props.required" class="text-red-600">*</span>
    </label>

    <div class="mt-1 flex gap-2">
      <div class="relative flex-1">
        <input
            :id="props.id"
            :name="props.name"
            :disabled="props.disabled"
            :required="props.required"
            :type="showPassword ? 'text' : 'password'"
            autocomplete="new-password"
            v-model="value"
            @input="handleInput"
            :class="[props.required ? 'border-red-200' : 'border-gray-300', props.className]"
            class="block w-full px-3 py-2 pr-10 disabled:bg-gray-200 border rounded-md shadow-sm
                 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm"
        />

        <button
            type="button"
            @click="showPassword = !showPassword"
            :disabled="props.disabled"
            class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-500 hover:text-gray-700
                 disabled:text-gray-300 transition"
        >
          <svg v-if="!showPassword" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"></path>
          </svg>
          <svg v-else class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-4.803m5.596-3.856a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0z"></path>
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M17.921 17.922l2.121 2.121m-5.357-5.357l2.121 2.121m-7.071 0l2.121-2.121m5.357 5.357l-2.121-2.121"></path>
          </svg>
        </button>
      </div>

      <button
          type="button"
          @click="generatePassword"
          :disabled="props.disabled"
          class="px-3 py-2 bg-indigo-500 hover:bg-indigo-600 disabled:bg-gray-400 text-white rounded-md text-sm transition"
      >
        Сгенерировать
      </button>
    </div>

    <!-- Подсказки -->
    <ul class="text-xs mt-2 pl-4 space-y-1">
      <li :class="rules.length(value) ? 'text-green-600' : 'text-red-500'">
        ✓ Минимум 8 символов
      </li>
      <li :class="rules.upper(value) ? 'text-green-600' : 'text-red-500'">
        ✓ Заглавная буква (A–Z)
      </li>
      <li :class="rules.lower(value) ? 'text-green-600' : 'text-red-500'">
        ✓ Строчная буква (a–z)
      </li>
      <li :class="rules.number(value) ? 'text-green-600' : 'text-red-500'">
        ✓ Цифра (0–9)
      </li>
      <li :class="rules.special(value) ? 'text-green-600' : 'text-red-500'">
        ✓ Спецсимвол (!@#$%^&)
      </li>
    </ul>

    <!-- Индикатор -->
    <div class="mt-2 text-sm font-medium"
         :class="isStrong ? 'text-green-600' : 'text-red-600'">
      {{ isStrong ? '✓ Пароль надёжный' : '✗ Пароль слабый' }}
    </div>
  </div>
</template>