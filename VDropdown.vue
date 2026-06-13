<script setup lang="ts">
import {computed} from 'vue';
import {Menu, MenuButton, MenuItems, MenuItem} from '@headlessui/vue'
import {ChevronDownIcon, CheckIcon} from '@heroicons/vue/20/solid'

interface DropdownItem {
  id: string | number; // Используем id вместо value
  name: string;
  href?: string;
  onClick?: () => void;
  divider?: boolean;
}

interface Props {
  title?: string;
  items: DropdownItem[];
  modelValue?: string | number | null; // Текущий id
  secondaryID?: number | string | null;
}

const props = withDefaults(defineProps<Props>(), {
  title: 'Dropdown',
  items: () => []
});

const emit = defineEmits(['update:modelValue']);

// Вычисляем отображаемое имя (выбранный пункт или стандартный заголовок)
const displayTitle = computed(() => {
  const selected = props.items.find(item => item.id === props.modelValue);
  return selected ? selected.name : props.title;
});

const selectItem = (item: DropdownItem) => {
  if (item.onClick) item.onClick();
  emit('update:modelValue', item.id);
};
</script>

<template>
  <div class="inline-block text-left">
    <Menu as="div" class="relative">
      <MenuButton
          class="inline-flex w-full justify-center items-center   px-3   text-sm font-medium cursor-pointer   rounded-md   hover:bg-gray-200 focus:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 transition-all  "
      >
        <span class="truncate">{{ displayTitle }}</span>
        <ChevronDownIcon
            class="ml-2 -mr-1 h-5 w-5 text-gray-400 transition-transform duration-200 ui-open:rotate-180"
            aria-hidden="true"
        />
      </MenuButton>

      <transition
          enter-active-class="transition duration-100 ease-out"
          enter-from-class="transform scale-95 opacity-0"
          enter-to-class="transform scale-100 opacity-100"
          leave-active-class="transition duration-75 ease-in"
          leave-from-class="transform scale-100 opacity-100"
          leave-to-class="transform scale-95 opacity-0"
      >
        <MenuItems
            class="absolute left-0 mt-2 w-40 origin-top-left divide-y divide-gray-700 rounded-md bg-gray-800 shadow-xl ring-1 ring-black ring-opacity-5 focus:outline-none z-50"
        >
          <div class="px-1 py-1">
            <template v-for="item in items" :key="item.id">
              <div v-if="item.divider" class="my-1 border-t border-gray-700"></div>

              <MenuItem v-else v-slot="{ active }">
                <button
                    type="button"
                    @click="selectItem(item)"
                    :class="[
                    active || modelValue === item.id ? 'bg-gray-700 text-white' : 'text-gray-300',
                    'group flex w-full items-center rounded-md px-3 py-1 cursor-pointer  text-sm transition-colors'
                  ]"
                >
                  <span :class="['flex-1 text-left', modelValue === item.id ? 'font-semibold text-white' : '']">
                    {{ item.name }}
                  </span>

                  <CheckIcon
                      v-if="modelValue === item.id"
                      class="h-4 w-4 ml-2 text-blue-400"
                      aria-hidden="true"
                  />
                </button>
              </MenuItem>
            </template>
          </div>
        </MenuItems>
      </transition>
    </Menu>
  </div>
</template>