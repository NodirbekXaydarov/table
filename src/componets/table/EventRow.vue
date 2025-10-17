<template>
  <tr class="bg-white border-b ">
    <td class="p-4 w-10">
      <input type="checkbox" class="w-4 h-4 border-gray-300 rounded ">
    </td>

    <td class="px-2 py-4 font-medium text-gray-900 whitespace-nowrap">
      {{ item.id }}
    </td>

    <td class="px-6 py-4">
      {{item.time}}
    </td>
    <td class="px-6 py-4">{{ item.duration }}</td>
    <td class="px-6 py-4">
      <div class="flex items-center gap-2">
        <span
            v-if="ColorClass"
            class="w-3 h-3 rounded-full"
            :class="ColorClass"
        ></span>
        <span>{{ item.event }}</span>
      </div>
    </td>

    <td class="px-6 py-4"
        :draggable="isDragMode"
        @dragstart.stop="$emit('dragstart' , item)"
        @dragover.prevent.stop="$emit('dragover' , item)"
        @drop.prevent.stop="$emit('drop' , item)"
    >
      <span v-if="isDragMode" class="cursor-grab">::</span>
      <span :class="{'ml-3': isDragMode}">{{ item.location }}</span>
    </td>
    <td class="px-6 py-4">{{ item.system }}</td>
    <td class="px-6 py-4">{{ item.odometer }}</td>
    <td class="px-6 py-4">{{ item.engHours }}</td>
    <td class="px-6 py-4">{{ item.notes}}</td>
    <td class="px-6 py-4">{{ item.status }}</td>
  </tr>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  item: {type: Object, required: true},
  isDragMode: Boolean,
})

defineEmits(["dragstart", "dragover", "drop"]);

const ColorClass = computed(() => {
  const eventName = props.item.event;
  if (eventName === 'Off duty') {
    return 'bg-gray-500';
  }
  if (eventName === 'Driving') {
    return 'bg-green-500';
  }
  if (eventName === 'Sleeper') {
    return 'bg-blue-600';
  }
  return null;
});
</script>