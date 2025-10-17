<template>
  <div class="overflow-x-auto border border-gray-200 rounded-lg bg-white">
    <table class="w-full text-sm text-left">
      <thead class="bg-gray-50 text-gray-600">
      <tr>
        <th scope="col" class="p-4 w-10"></th>

        <th scope="col" class="px-2 py-4 font-semibold">#</th>
        <th
            v-for="headerTitle in tableHeads"
            :key="headerTitle"
            scope="col"
            class="px-6 py-4 font-semibold"
        >
          {{ headerTitle }}
        </th>
      </tr>
      </thead>
      <tbody>

      <template v-for="dataGroup in events" :key="dataGroup.date">
        <tr class="bg-white border-t border-b">
          <td class="px-4 py-2 font-bold text-gray-700" :colspan="tableHeads.length + 2">
            <button @click="$emit('toggleDate', dataGroup.date)" class="flex items-center gap-3">
              <img :src="expendedDates.includes(dataGroup.date) ? arrowTop : arrowDown" alt="Toggle" class="w-4 h-4">
              <span>{{ dataGroup.date }}</span>
            </button>
          </td>
        </tr>
        <template v-if="expendedDates.includes(dataGroup.date)">
          <EventRow
              v-for="item in dataGroup.items"
              :key="item.id"
              :item="item"
              :isDragMode="isDragMode"
              @dragstart="(eventItems) => $emit('dragstart', eventItems)"
              @dragover="(eventItems) => $emit('dragover', eventItems)"
              @drop="(eventItems) => $emit('drop', eventItems)"
          />
        </template>
      </template>
      </tbody>
    </table>
  </div>
</template>

<script setup>

import arrowTop from "../../assets/arrowTop.svg";
import arrowDown from "../../assets/arrowDown.svg";
import EventRow from "./EventRow.vue";

const tableHeads = ["Time", "Duration", "Event", "Location", "System", "Odometer", "Eng Hours", "Note", "Status", ]

defineProps({
  events: {type: Array, required: true},
  expendedDates: {type: Array, required: true},
  isDragMode: Boolean,
  dragSource: Object,
  dragTarget: Object,
})

defineEmits(["dragstart", "dragover", "drop", "toggleDate"]);
</script>