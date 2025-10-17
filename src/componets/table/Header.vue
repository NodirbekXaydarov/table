<template>
  <div class="flex items-center justify-between mb-5">
    <h2 class="text-2xl font-bold">Events</h2>
    <div class="flex  items-center">

      <button class=" mr-2 px-8 py-2 rounded-md text-sm font-semibold text-white bg-blue-600">
        (Error/ Warnings)
      </button>

      <button
          v-for="tab in tabs"
          :key="tab"
          @click="$emit('update:activeTab', tab)"
          :class="activeTab === tab ? 'bg-blue-600 text-white' : 'bg-gray-200 text-gray-800' "
          class="px-8 py-2 rounded-md text-sm font-semibold text-white">
        {{ tab }}
      </button>

    </div>
  </div>
</template>

<script setup>
defineProps({
  activeTab: {type: String, reflect: true},
})

defineEmits(['update:activeTab'])
const tabs = ['All', 'Events', 'Form']
</script>

