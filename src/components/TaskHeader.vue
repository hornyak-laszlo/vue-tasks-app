<script setup lang="ts">
import { computed } from "vue";
import { TaskFilter, Task } from "../types";
import FilterButton from "./FilterButton.vue";

const props = defineProps<{
  tasks: Task[];
  filter: TaskFilter;
}>();

const emits = defineEmits<{
  setFilter: [setFilter: TaskFilter];
}>();

const totalDone = computed(() =>
  props.tasks.reduce((total, task) => (task.done ? total + 1 : total), 0),
);
</script>

<template>
  <h3 v-if="!tasks.length">Add a task to get started.</h3>
  <h3 v-else>{{ totalDone }} / {{ tasks.length }} tasks completed</h3>
  <div v-if="tasks.length" class="button-container">
    <FilterButton
      :currentFilter="filter"
      filter="all"
      @set-filter="emits('setFilter', 'all')"
    />
    <FilterButton
      :currentFilter="filter"
      filter="todo"
      @set-filter="emits('setFilter', 'todo')"
    />
    <FilterButton
      :currentFilter="filter"
      filter="done"
      @set-filter="emits('setFilter', 'done')"
    />
  </div>
</template>

<style scoped>
.button-container {
  display: flex;
  justify-content: end;
  gap: 0.5rem;
}
</style>
