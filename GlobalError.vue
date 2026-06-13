<script setup lang="ts">
import {inject} from 'vue'
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

type ErrorItem = { id: number; message: string; detail: string }
const globalErrors = inject('globalErrors') as ErrorItem[]
</script>

<template>
  <div class="fixed top-4 right-4 flex flex-col gap-2 z-50 ">
    <transition-group name="fade" tag="div">
      <div
          v-for="error in globalErrors"
          :key="error.id"
          class="max-w-sm  bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded-lg shadow-lg mb-2"
          role="alert"
      >

        <div class="flex flex-col">

          <div class="flex justify-between"><strong class="font-bold">Ошибка:</strong>
            <FontAwesomeIcon icon="times"></FontAwesomeIcon>
          </div>
          <span class="block sm:inline">{{ error.message }}</span>
          <span class="block sm:inline" v-html="error.detail"> </span>
        </div>


      </div>
    </transition-group>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: all 0.3s;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>