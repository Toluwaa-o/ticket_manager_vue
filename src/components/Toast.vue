<template>
  <div
    :class="[
      'fixed top-4 right-4 z-50 flex items-center gap-2 px-4 py-3 rounded-lg shadow-lg text-white animate-slide-in',
      type === 'error' ? 'bg-red-500' : 'bg-green-500'
    ]"
  >
    <component :is="icon" class="w-5 h-5" />
    <span>{{ message }}</span>
    <button @click="onClose" class="ml-2">
      <X class="w-4 h-4" />
    </button>
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount } from "vue";
import { AlertCircle, CheckCircle, X } from "lucide-vue-next";

const props = defineProps({
  message: { type: String, required: true },
  type: { type: String, default: "success" },
  onClose: { type: Function, required: true },
});

let timer;

onMounted(() => {
  timer = setTimeout(props.onClose, 3000);
});

onBeforeUnmount(() => {
  clearTimeout(timer);
});

const icon = props.type === "error" ? AlertCircle : CheckCircle;
</script>

<style scoped>
@keyframes slide-in {
  from {
    transform: translateX(120%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.animate-slide-in {
  animation: slide-in 0.4s ease-out;
}
</style>
