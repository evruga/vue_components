<template>
  <nav class="bg-indigo-600">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <div class="flex items-center">
          <div class="flex-shrink-0">
            <router-link to="/" class="text-white font-bold text-xl">
              Logistics App
            </router-link>
          </div>
          
          <div v-if="isAuthenticated" class="hidden md:block">
            <div class="ml-10 flex items-baseline space-x-4">
              <router-link
                to="/dashboard"
                class="text-white hover:bg-indigo-500 hover:bg-opacity-75 px-3 py-2 rounded-md text-sm font-medium"
                active-class="bg-indigo-700"
              >
                Дашборд
              </router-link>
              
              <router-link
                to="/companies"
                class="text-white hover:bg-indigo-500 hover:bg-opacity-75 px-3 py-2 rounded-md text-sm font-medium"
                active-class="bg-indigo-700"
              >
                Компании
              </router-link>
              
              <router-link
                v-if="isAdmin"
                to="/users"
                class="text-white hover:bg-indigo-500 hover:bg-opacity-75 px-3 py-2 rounded-md text-sm font-medium"
                active-class="bg-indigo-700"
              >
                Пользователи
              </router-link>
              
              <router-link
                v-if="isSuperAdmin"
                to="/admin"
                class="text-white hover:bg-indigo-500 hover:bg-opacity-75 px-3 py-2 rounded-md text-sm font-medium"
                active-class="bg-indigo-700"
              >
                Админка
              </router-link>
            </div>
          </div>
        </div>
        
        <div v-if="isAuthenticated" class="hidden md:block">
          <div class="ml-4 flex items-center md:ml-6">
            <!-- Profile dropdown -->
            <div class="ml-3 relative">
              <div class="flex items-center space-x-4">
                <router-link
                  to="/profile"
                  class="text-white hover:bg-indigo-500 hover:bg-opacity-75 px-3 py-2 rounded-md text-sm font-medium"
                >
                  {{ user?.full_name }}
                </router-link>
                
                <button
                  @click="handleLogout"
                  :disabled="isLoading"
                  class="text-white hover:bg-indigo-500 hover:bg-opacity-75 px-3 py-2 rounded-md text-sm font-medium disabled:opacity-50"
                >
                  {{ isLoading ? 'Выход...' : 'Выйти' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { useAuth } from '@/composables/useAuth';

const { user, isAuthenticated, isAdmin, isSuperAdmin, logout, isLoading } = useAuth();


</script>