<template>
  <div class="flex items-center justify-end mt-10">
    <button class="px-2 py-2 rounded-md text-sm font-semibold text-white bg-blue-600"
            :class="isDragMode ? 'bg-green-600' : 'bg-blue-600'"
            @click="$emit('toggleDragMode')">
      {{ isDragMode ? "Drag drop Active" : "Drag drop" }}
    </button>

  </div>
</template>

<script setup>
defineProps({
  isDragMode: Boolean,
})
defineEmits(["toggleDragMode"])
</script>

