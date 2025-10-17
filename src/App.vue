<template>
  <div class="mt-10">
    <div class="bg-gray-100 p-4 container ">
      <TableHeader v-model:activeTab="activeTab"/>
      <TableMain :events="events"
                 :isDragMode="isDragMode"
                 :expendedDates="expendedDates"
                 @toggleDate="toggleDate"
                 @dragstart="dragStart"
                 @dragover="dragOver"
                 @drop="ondrop"
      />
      <TableFooter :isDragMode="isDragMode" @toggleDragMode="toggleDragMode"/>
    </div>
  </div>
</template>
<script setup>
import TableHeader from "./componets/table/Header.vue";
import TableMain from "./componets/table/Main.vue";
import TableFooter from "./componets/table/Footer.vue";
import events from "./data/events.js";
import {ref} from "vue";

const activeTab = ref("All")
const isDragMode = ref(false)
const dragSource = ref(null)
const expendedDates = ref(["2025-09-25", "2025-09-26"])

const toggleDate = (date) => {
  const index = expendedDates.value.indexOf(date);
  if (index >= 0) {
    expendedDates.value.splice(index, 1)
  } else {
    expendedDates.value.push(date)
  }
}


const toggleDragMode = () => {
  isDragMode.value = !isDragMode.value
  if (!isDragMode.value) {
    dragSource.value = null
  }
}
const dragStart = (item) => {
  if (!isDragMode.value) return;
  dragSource.value = item;
}
const dragOver = (item) => {
  if (!isDragMode.value || !dragSource.value || dragSource.value.id === item.id) return;
}
const ondrop = (targetItem) => {
  if (!isDragMode.value || !dragSource.value || dragSource.value.id === targetItem.id) return;
  const tempLocation = targetItem.location;
  targetItem.location = dragSource.value.location;
  dragSource.value.location = tempLocation;
  dragSource.value = null;
}
</script>