<script setup lang="ts">
import { computed } from "vue";
import type { TaskFilter, Task } from "../types";
import FilterButton from "./FilterButton.vue";

const props = defineProps<{
  tasks: Task[];
  filter: TaskFilter;
}>();

const emit = defineEmits<{
  setFilter: [filter: TaskFilter];
}>();

const filters: TaskFilter[] = ["all", "todo", "done"];

const totalDone = computed(
  () => props.tasks.filter((task) => task.done).length,
);
</script>

<template>
  <h3 v-if="!tasks.length">Add a task to get started.</h3>
  <template v-else>
    <h3>{{ totalDone }} / {{ tasks.length }} tasks completed</h3>
    <div class="button-container">
      <FilterButton
        v-for="option in filters"
        :key="option"
        :filter="option"
        :current-filter="filter"
        @set-filter="(value) => emit('setFilter', value)"
      />
    </div>
  </template>
</template>

<style scoped>
.button-container {
  display: flex;
  justify-content: end;
  gap: 0.5rem;
}
</style>
