<script lang="ts" setup>
import { computed, ref } from "vue";
import type { Task, TaskFilter } from "./types";

import TaskForm from "./components/TaskForm.vue";
import TaskList from "./components/TaskList.vue";
import TaskHeader from "./components/TaskHeader.vue";

const message = "Tasks App";
const tasks = ref<Task[]>([]);
const filter = ref<TaskFilter>("all");

const filteredTasks = computed(() => {
  switch (filter.value) {
    case "all":
      return tasks.value;
    case "done":
      return tasks.value.filter((task) => task.done);
    case "todo":
      return tasks.value.filter((task) => !task.done);
  }
  return tasks.value;
});

function addTask(newTask: string) {
  const newTaskObj: Task = {
    id: crypto.randomUUID(),
    title: newTask,
    done: false,
  };
  tasks.value.push(newTaskObj);
  // tasks.value = [...tasks.value, newTaskObj];
}

function toggleDone(id: string) {
  const task = tasks.value.find((task) => task.id === id);
  if (task) {
    task.done = !task.done;
  }
}

function removeTask(id: string) {
  const index = tasks.value.findIndex((task) => task.id === id);
  if (index !== -1) {
    tasks.value.splice(index, 1);
  }
}

function setFilter(value: TaskFilter) {
  filter.value = value;
}
</script>

<template>
  <main>
    <h1>{{ message }}</h1>

    <TaskForm @add-task="addTask" />

    <TaskHeader :tasks="tasks" :filter="filter" @set-filter="setFilter" />

    <TaskList
      :tasks="filteredTasks"
      @toggle-done="toggleDone"
      @remove-task="removeTask"
    />
  </main>
</template>

<style scoped>
main {
  max-width: 800px;
  margin: 1rem auto;
}
</style>
