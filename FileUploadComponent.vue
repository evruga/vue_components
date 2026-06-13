<template>
  <div class="w-full max-w-2xl bg-white rounded-xl ">

    <input type="file" ref="fileInput" class="hidden" multiple
           @change="addFiles($event.target.files); $event.target.value = ''"/>

    <div
        v-if="mode === 'dropzone'"
        @dragover.prevent="isDragging = true"
        @dragleave.prevent="isDragging = false"
        @drop.prevent="isDragging = false; addFiles($event.dataTransfer.files)"
        :class="[
          'border-2 border-dashed rounded-lg py-4 px-2 transition-all text-center cursor-pointer',
          isDragging ? 'border-blue-500 bg-blue-50' : 'border-blue-200 hover:border-blue-400 hover:bg-blue-50/30'
        ]"
        @click="$refs.fileInput.click()"
    >
      <div class="flex flex-col items-center justify-center space-y-1">
        <svg class="w-6 h-6 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M7 16a4 4 0 01-.88-7.9A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"/>
        </svg>
        <p class="text-sm text-gray-600 font-medium">Нажмите или перетащите файлы сюда</p>
      </div>
    </div>

    <div v-else-if="mode === 'button'" class="flex items-center">
      <button
          @click="$refs.fileInput.click()"
          class="flex items-center space-x-2 bg-blue-50 hover:bg-blue-100 text-blue-600 px-4 py-2 rounded-lg font-medium transition-colors text-sm"
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/>
        </svg>
        <span>Добавить файлы</span>
      </button>
    </div>

    <div v-if="files.length" class="mt-5 flex flex-wrap gap-4">

      <div
          v-for="(f, i) in files"
          :key="i"
          class="relative flex flex-col items-center w-24"
      >
        <button
            @click.stop="removeFile(i)"
            class="absolute -top-2 -right-2 bg-white rounded-full p-1 shadow-sm border border-gray-100 text-gray-400 hover:text-red-500 hover:bg-red-50 z-10 transition-colors"
            title="Удалить"
        >
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>

        <div
            class="w-20 h-20 rounded-lg overflow-hidden border border-gray-200 bg-gray-50 flex items-center justify-center relative group cursor-pointer">

          <img
              v-if="f.isImage && (f.url || f.localPreview)"
              :src="f.url || f.localPreview"
              class="w-full h-full object-cover transition-opacity duration-300"
              :class="{'opacity-50': f.status === 'uploading' || f.status === 'compressing'}"
              alt="Превью"
          />

          <div v-else class="flex flex-col items-center justify-center text-gray-400">
            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                    d="M7 21h10a2 2 0 002-2V9.414a1 1 0 00-.293-.707l-5.414-5.414A1 1 0 0012.586 3H7a2 2 0 00-2 2v14a2 2 0 002 2z"/>
            </svg>
            <span class="text-[8px] font-bold uppercase mt-1">{{ getFileExtension(f.name) }}</span>
          </div>

          <div v-if="f.status === 'uploading' || f.status === 'compressing'"
               class="absolute inset-0 flex items-center justify-center bg-white/40 backdrop-blur-[1px]">
            <svg class="animate-spin w-6 h-6 text-blue-600" xmlns="http://www.w3.org/2000/svg" fill="none"
                 viewBox="0 0 24 24">
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor"
                    d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
            </svg>
          </div>
          <div v-if="f.status === 'error'" class="absolute inset-0 flex items-center justify-center bg-red-50/80">
            <svg class="w-6 h-6 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                    d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
          </div>

          <template v-if="f.status === 'completed' && f.url">
            <div
                v-if="f.isImage"
                @click="openViewer(f.url)"
                class="absolute inset-0 bg-black/50 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity"
                title="Смотреть"
            >
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
              </svg>
            </div>
            <a
                v-else
                :href="f.url"
                target="_blank"
                download
                class="absolute inset-0 bg-blue-600/80 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity"
                title="Скачать"
            >
              <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                      d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/>
              </svg>
            </a>
          </template>
        </div>

        <span class="mt-1.5 text-[10px] leading-tight text-center text-gray-600 truncate w-full px-1" :title="f.name">
          {{ f.name }}
        </span>
      </div>

    </div>

    <Teleport to="body">
      <div v-if="viewingImage" @click.self="viewingImage = null"
           class="fixed inset-0 z-[100] flex items-center justify-center bg-black/85 p-4 backdrop-blur-sm transition-all">
        <button @click="viewingImage = null"
                class="absolute top-4 right-4 text-white/70 hover:text-white bg-black/20 hover:bg-black/50 rounded-full p-2 transition-all">
          <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
        <img :src="viewingImage" class="max-w-full max-h-[90vh] object-contain rounded-md shadow-2xl" alt="Просмотр"/>
      </div>
    </Teleport>

  </div>
</template>

<script setup>
import {ref, reactive, watch} from 'vue'; // Убрали onMounted, добавили watch
import {apiService} from '@/services/index';

const props = defineProps({
  mode: {
    type: String,
    default: 'dropzone',
    validator: (value) => ['dropzone', 'button'].includes(value)
  },
  initialFiles: {
    type: Array,
    default: () => []
  },
  folder: {type: String, default: 'general'},
  documentType: {type: String, default: 'file'},
  metadata: {type: Object, default: {}},
  compressOnClient: {type: Boolean, default: true},
  quality: {type: Number, default: 80},
  maxWidth: {type: Number, default: 1920}
});

const emit = defineEmits(['remove', 'update']); // Добавил 'update', чтобы родитель знал о новых файлах

const isDragging = ref(false);
const fileInput = ref(null);
const files = ref([]);
const viewingImage = ref(null);

const UPLOAD_ENDPOINT = '/base/upload-file';

// Заменяем onMounted на watch для поддержки асинхронной передачи initialFiles
watch(() => props.initialFiles, (newFiles) => {
  if (newFiles && newFiles.length > 0) {
    const existingMapped = newFiles.map(f => {
      const ext = (f.original_name || f.url || '').split('.').pop().toLowerCase();
      const isImg = ['jpg', 'jpeg', 'png', 'gif', 'webp'].includes(ext);

      return reactive({
        name: f.original_name || 'Без имени',
        isImage: isImg,
        url: f.url,
        localPreview: null,
        status: 'completed',
        isExisting: true
      });
    });

    // Фильтруем, чтобы не добавить дубликаты, если watch сработает несколько раз
    const currentUrls = new Set(files.value.map(f => f.url));
    const toAdd = existingMapped.filter(f => !currentUrls.has(f.url));

    files.value.push(...toAdd);
  }
}, {immediate: true, deep: true});

const openViewer = (url) => viewingImage.value = url;

const getFileExtension = (filename) => {
  if (!filename) return 'FILE';
  return filename.split('.').pop().substring(0, 4);
};

const removeFile = (index) => {
  const fileToRemove = files.value[index];

  if (fileToRemove.localPreview) {
    URL.revokeObjectURL(fileToRemove.localPreview);
  }

  files.value.splice(index, 1);
  emit('remove', fileToRemove);
  emit('update', files.value); // Уведомляем родителя об изменении списка
};

const compressImage = (file, quality, maxWidth) => {
  return new Promise((resolve) => {
    if (!file.type.startsWith('image/')) {
      resolve(file);
      return;
    }
    const reader = new FileReader();
    reader.readAsDataURL(file);
    reader.onload = (e) => {
      const img = new Image();
      img.src = e.target.result;
      img.onload = () => {
        let width = img.width, height = img.height;
        if (width > maxWidth) {
          height = Math.round((height * maxWidth) / width);
          width = maxWidth;
        }
        const canvas = document.createElement('canvas');
        canvas.width = width;
        canvas.height = height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0, width, height);
        canvas.toBlob((blob) => {
          const newFileName = file.name.replace(/\.[^/.]+$/, ".jpeg");
          resolve(new File([blob], newFileName, {type: 'image/jpeg'}));
        }, 'image/jpeg', quality / 100);
      };
    };
  });
};

const addFiles = (newFiles) => {
  Array.from(newFiles).forEach(file => {
    const isImg = file.type.startsWith('image/');
    const localPreviewUrl = isImg ? URL.createObjectURL(file) : null;

    const fileObj = reactive({
      name: file.name,
      isImage: isImg,
      url: null,
      localPreview: localPreviewUrl,
      status: 'pending',
      isExisting: false
    });

    files.value.push(fileObj);
    processAndUpload(file, fileObj);
  });
};

const processAndUpload = async (file, fileObj) => {
  let fileToUpload = file;

  if (props.compressOnClient && fileObj.isImage) {
    fileObj.status = 'compressing';
    fileToUpload = await compressImage(file, props.quality, props.maxWidth);
    fileObj.name = fileToUpload.name;
  }

  fileObj.status = 'uploading';
  const formData = new FormData();
  formData.append('file', fileToUpload);
  formData.append('folder', props.folder);
  formData.append('document_type', props.documentType);
  formData.append('compress', false);
  if (props.metadata) {
    formData.append('metadata', JSON.stringify(props.metadata));
  }

  try {
    const response = await apiService.post(UPLOAD_ENDPOINT, formData, {
      headers: {'Content-Type': undefined},
      timeout: 0
    });

    if (response.data && response.data.url) {
      fileObj.url = response.data.url;
    }
    fileObj.status = 'completed';
    emit('update', files.value); // Уведомляем родителя об успешной загрузке

  } catch (error) {
    fileObj.status = 'error';
  }
};
</script>