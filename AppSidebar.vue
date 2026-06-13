<script setup lang="ts">
import {ref, computed, onMounted, onUnmounted, reactive, watch, nextTick} from 'vue';
import {useRoute} from 'vue-router';
import {useAuth} from '@/composables/useAuth';
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

// Props
interface Props {
  modelValue?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  modelValue: false
});

const emit = defineEmits<{
  'update:modelValue': [boolean];
  'collapse-change': [boolean];
}>();

const route = useRoute();
const {user, logout} = useAuth();

const isOpen = ref(props.modelValue);
const isMobile = ref(false);
const isCollapsed = ref(false);

// Состояние для всплывающего меню (Flyout)
const hoveredMenu = ref<string | null>(null);
const flyoutMenuStyles = ref({top: '0px', left: '0px'});
const menuHoverTimeout = ref<number | null>(null);
const showTooltip = ref<string | null>(null);

const userInitials = computed(() => {
  if (!user.value?.full_name) return 'U';
  return user.value.full_name
      .split(' ')
      .map(name => name.charAt(0))
      .join('')
      .toUpperCase()
      .slice(0, 2);
});

const sidebarWidth = computed(() => {
  if (isMobile.value) return 'w-64';
  return isCollapsed.value ? 'w-16' : 'w-64';
});

// Методы позиционирования
const handleMenuMouseEnter = (menuId: string, event: MouseEvent) => {
  if (isCollapsed.value && !isMobile.value) {
    if (menuHoverTimeout.value) clearTimeout(menuHoverTimeout.value);

    // Рассчитываем позицию относительно кнопки
    const rect = (event.currentTarget as HTMLElement).getBoundingClientRect();
    flyoutMenuStyles.value = {
      top: `${rect.top}px`,
      left: `${rect.right + 8}px`
    };

    menuHoverTimeout.value = window.setTimeout(() => {
      hoveredMenu.value = menuId;
    }, 150);
  }
};

const handleMenuMouseLeave = () => {
  if (menuHoverTimeout.value) clearTimeout(menuHoverTimeout.value);
  menuHoverTimeout.value = window.setTimeout(() => {
    hoveredMenu.value = null;
  }, 250);
};

const cancelClose = () => {
  if (menuHoverTimeout.value) clearTimeout(menuHoverTimeout.value);
};

// Остальная логика
const toggleSidebar = () => {
  isOpen.value = !isOpen.value;
  emit('update:modelValue', isOpen.value);
};

const toggleCollapse = () => {
  if (!isMobile.value) {
    isCollapsed.value = !isCollapsed.value;

    emit('collapse-change', isCollapsed.value);
    if (isCollapsed.value) {
      menus.forEach(menu => menu.show = false);
    }
  }
};

const closeSidebar = () => {
  if (isMobile.value) {
    isOpen.value = false;
    emit('update:modelValue', isOpen.value);
  }
};

const isActive = (path: string): boolean => (route as { path: string }).path === path;

const checkMobile = () => {
  isMobile.value = window.innerWidth < 1024;
  if (!isMobile.value) {
    isOpen.value = true;
  } else {
    isCollapsed.value = false;
  }
};

const menus = reactive<{
  title: string;
  icon: string;
  id: string;
  show: boolean;
  children: {
    id?: string;
    title: string;
    link: string;
    icon: string;
  }[]
}[]>(
    [
      {
        id: '1',
        title: 'Аналитика',
        icon: 'chart-bar',
        show: false,
        children: [
          {
            id: '1-1',
            icon: 'shipping-fast',
            title: 'Перевозки',
            link: '#',
          },
          {
            id: '1-2',
            icon: 'dollar-sign',
            title: 'Доходы',
            link: '#',
          },
        ]
      },
      {
        id: '2',
        title: 'Операции',
        icon: 'cogs',
        show: true,
        children: [
          {
            id: '2-1', icon: 'truck',
            title: 'Перегоны',
            link: '#',
          },
          {
            id: '2-2', icon: 'gavel',
            title: 'Аукционы',
            link: '/auction',
          },
        ]
      },
      {
        id: '3',
        title: 'Компании',
        icon: 'users',
        show: true,
        children: [
          {
            id: '3-1',
            icon: 'users',
            title: 'Все',
            link: '/clients',
          },
          {
            id: '3-2',
            icon: 'file-signature',
            title: 'Договоры',
            link: '/clients/agreements',
          },
          {
            id: '3-3',
            icon: 'file-invoice',
            title: 'Спецификации',
            link: '/clients/specifications',
          },
          {
            id: '3-4',
            icon: 'file-invoice',
            title: 'Партии',
            link: '/clients/batch',
          },
        ]
      },
      {
        id: '4',
        title: 'Перевозчики',
        icon: 'truck-loading',
        show: true,
        children: [
          {
            id: '4-1',
            icon: 'truck-loading',
            title: 'Все',
            link: '/carrier',
          },
        ]
      },
      {
        id: '5',
        title: 'Управление',
        icon: 'users-cog',
        show: false,
        children: [
          {
            id: '5-1',
            icon: 'users',
            title: 'Пользователи',
            link: '/users',
          },
          {
            id: '5-2',
            icon: 'user-lock',
            title: 'Роли',
            link: '/roles',
          },
          {
            id: '5-3',
            icon: 'key',
            title: 'Разрешения',
            link: '/permissions',
          },
          {
            id: '5-4',
            icon: 'bars-staggered',
            title: 'Меню',
            link: '/menu',
          },
        ]
      },
      {
        id: '6',
        title: 'Справочники',
        icon: 'cogs',
        show: true,
        children: [
          {
            id: '6-1', icon: 'tag',
            title: 'Группы тэгов',
            link: '/system/tag-groups',
          },
          {
            id: '6-2', icon: 'tag',
            title: 'Тэги',
            link: '/system/tag',
          },
          {
            id: '6-3', icon: 'truck-moving',
            title: 'Вид грузовых ТС',
            link: '/system/vehicle-type',
          },
          {
            id: '6-4', icon: 'globe',
            title: 'Страны',
            link: '/system/country',
          },
          {
            id: '6-5', icon: 'city',
            title: 'Города',
            link: '/system/towns',
          },
          {
            id: '6-6', icon: 'map',
            title: 'Таможенные посты',
            link: '/system/customs',
          },
          {
            id: '6-7', icon: 'box-open',
            title: 'Тип груза',
            link: '/system/cargo-type',
          },
          {
            id: '6-8', icon: 'box-open',
            title: 'Тип ТС',
            link: '/system/vehicle-unit',
          },
          {
            id: '6-9', icon: 'box-open',
            title: 'Брэнд ТС',
            link: '/system/vehicle-brand',
          },
          {
            id: '6-10', icon: 'box-open',
            title: 'Модель ТС',
            link: '/system/vehicle-model',
          },
          {
            id: '6-11', icon: 'box-open',
            title: 'Статус спецификации',
            link: '/system/specification-status',
          },
          {
            id: '6-12', icon: 'list-ul',
            title: 'Тип инспекции',
            link: '/system/inspections-type',
          },
        ]
      },

    ]);

onMounted(() => {
  checkMobile();
  window.addEventListener('resize', checkMobile);

  // Закрываем flyout при скролле страницы/сайдбара
  window.addEventListener('scroll', () => hoveredMenu.value = null, true);

  const savedCollapsed = localStorage.getItem('sidebar-collapsed');
  if (savedCollapsed !== null && !isMobile.value) {
    isCollapsed.value = savedCollapsed === 'true';
    emit('collapse-change', isCollapsed.value);
  }
});

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile);
});

watch(isCollapsed, (val) => localStorage.setItem('sidebar-collapsed', String(val)));
</script>

<template>
  <aside class="flex sidebar  z-40" :class="[ isMobile ? 'w-0' : '']">


    <Transition name="fade">
      <div v-show="isOpen && isMobile" @click="closeSidebar" class="absolute inset-0 z-40 bg-black/60 lg:hidden"></div>
    </Transition>

    <div
        :class="[' inset-y-0 left-0 z-50 bg-gray-900 transition-all duration-300 transform lg:translate-x-0  relative h-full', sidebarWidth, isOpen ? 'translate-x-0' : '-translate-x-full']">

      <div class="flex items-center justify-between h-16 bg-gray-800 border-b border-gray-700 px-4">
        <div class="flex items-center overflow-hidden">
          <div class="h-8 w-8 bg-indigo-600 rounded flex items-center justify-center flex-shrink-0">
            <FontAwesomeIcon icon="truck" class="text-white"/>
          </div>
          <h1 v-show="!isCollapsed || isMobile" class="text-white text-xl font-bold ml-3 whitespace-nowrap">
            LogisticsPro</h1>
        </div>
        <button v-if="!isMobile" @click="toggleCollapse"
                class="text-gray-400 hover:text-white p-1 rounded hover:bg-gray-700">
          <FontAwesomeIcon :icon="isCollapsed ? 'chevron-right' : 'chevron-left'" class="w-4"/>
        </button>
      </div>


      <!-- Navigation -->
      <nav class="mt-5 overflow-y-auto px-2 space-y-1" :style="{ height: 'calc(100dvh - 165px)' }">

        <!-- Dashboard -->
        <div
            class="w-full group mb-0 flex items-center py-1 text-sm font-medium rounded-md transition-colors text-gray-300 hover:bg-gray-700 hover:text-white "
            :class="isCollapsed && !isMobile ? 'justify-center px-0' : ''"
        >
          <router-link
              to="/dashboard"
              class="group flex items-center py-1 text-sm font-medium rounded-md transition-colors"
              :class="[isCollapsed && !isMobile ? 'justify-center px-0' : 'px-2']"
              @mouseenter="isCollapsed && !isMobile ? showTooltip = 'dashboard' : null"
              @mouseleave="showTooltip = null"
          >
            <FontAwesomeIcon icon="tachometer-alt" :class="isCollapsed && !isMobile ? '' : 'mr-3'"
                             class="w-5 flex-shrink-0"></FontAwesomeIcon>
            <Transition name="slide-fade">

              <span v-show="!isCollapsed || isMobile">Дашборд</span>

            </Transition>

          </router-link>
        </div>
        <div v-for="menu in menus" :key="menu.id">

          <div class="relative">
            <button
                @click="!isCollapsed ? menu.show = !menu.show : null"
                @mouseenter="handleMenuMouseEnter(menu.id, $event)"
                @mouseleave="handleMenuMouseLeave"
                class="w-full group flex items-center py-2 text-sm font-medium rounded-md transition-colors text-gray-300 hover:bg-gray-700 hover:text-white"
                :class="isCollapsed && !isMobile ? 'justify-center px-0' : 'px-2'"
            >
              <FontAwesomeIcon :icon="menu.icon" :class="isCollapsed && !isMobile ? '' : 'mr-3'"
                               class="w-5 flex-shrink-0"/>
              <span v-show="!isCollapsed || isMobile" class="flex-1 text-left">{{ menu.title }}</span>
              <FontAwesomeIcon v-show="!isCollapsed || isMobile" :icon="menu.show ? 'chevron-down' : 'chevron-right'"
                               class="ml-auto w-3"/>
            </button>

            <Teleport to="body">
              <Transition name="fade-slide">
                <div
                    v-if="hoveredMenu === menu.id && isCollapsed && !isMobile"
                    @mouseenter="cancelClose"
                    @mouseleave="handleMenuMouseLeave"
                    :style="flyoutMenuStyles"
                    class="fixed bg-gray-800 text-white rounded-md text-sm z-[9999] shadow-2xl border border-gray-700 min-w-[200px] overflow-hidden"
                >
                  <div class="px-3 py-2 font-bold bg-gray-900 text-indigo-400 border-b border-gray-700">
                    {{ menu.title }}
                  </div>
                  <div class="py-1">
                    <router-link
                        v-for="child in menu.children"
                        :key="child.id"
                        :to="child.link"
                        class="flex items-center px-4 py-2 text-gray-300 hover:bg-indigo-600 hover:text-white transition-colors"
                        :class="isActive(child.link) ? 'bg-indigo-600 text-white' : ''"
                        @click="hoveredMenu = null"
                    >
                      <FontAwesomeIcon :icon="child.icon" class="mr-3 w-4 opacity-70"/>
                      {{ child.title }}
                    </router-link>
                  </div>
                </div>
              </Transition>
            </Teleport>
          </div>

          <Transition name="slide-down">
            <div v-show="menu.show && (!isCollapsed || isMobile)" class="ml-6 mt-1 space-y-1">
              <router-link
                  v-for="child in menu.children"
                  :key="child.id"
                  :to="child.link"
                  class="block px-2 py-1 text-sm rounded-md transition-colors"
                  :class="isActive(child.link) ? 'bg-indigo-600 text-white' : 'text-gray-400 hover:text-white hover:bg-gray-700'"
              >
                <FontAwesomeIcon :icon="child.icon" class="mr-2 w-4"/>
                {{ child.title }}
              </router-link>
            </div>
          </Transition>
        </div>
      </nav>

      <div class="absolute bottom-0 w-full p-4 bg-gray-800 border-t border-gray-700">
        <div class="flex items-center" :class="isCollapsed && !isMobile ? 'justify-center' : ''">
          <div
              class="h-10 w-10 rounded-full bg-indigo-600 flex items-center justify-center flex-shrink-0 text-white font-bold">
            {{ userInitials }}
          </div>
          <div v-show="!isCollapsed || isMobile" class="ml-3 flex-1 min-w-0">
            <p class="text-sm font-medium text-white truncate">{{ user?.full_name }}</p>
            <p class="text-xs text-gray-400 truncate">{{ user?.email }}</p>
          </div>
          <div v-show="!isCollapsed || isMobile" class="ml-2     min-w-0">
            <FontAwesomeIcon class="text-gray-200" icon="arrow-right-from-bracket" @click="logout"></FontAwesomeIcon>
          </div>
        </div>
      </div>
    </div>

    <button @click="toggleSidebar"
            class="lg:hidden fixed top-4 left-4 z-40 p-2 bg-gray-900 text-white rounded-md shadow-lg">
      <FontAwesomeIcon :icon="isOpen ? 'times' : 'bars'"/>
    </button>
  </aside>
</template>

<style lang="scss" scoped>
.sidebar {
  //position: fixed;
  height: 100%;
}

.fade-slide-enter-active, .fade-slide-leave-active {
  transition: all 0.2s ease;
}

.fade-slide-enter-from, .fade-slide-leave-to {
  opacity: 0;
  transform: translateX(-10px);
}

.slide-down-enter-active, .slide-down-leave-active {
  transition: all 0.3s ease;
  overflow: hidden;
}

.slide-down-enter-from, .slide-down-leave-to {
  max-height: 0;
  opacity: 0;
}

.slide-down-enter-to, .slide-down-leave-from {
  max-height: 500px;
  opacity: 1;
}

nav::-webkit-scrollbar {
  width: 4px;
}

nav::-webkit-scrollbar-thumb {
  background: #4b5563;
  border-radius: 2px;
}
</style>