<script lang="ts" setup>
import type { Task } from "../types";

defineProps<{
  tasks: Task[];
}>();

const emit = defineEmits<{
  toggleDone: [id: string];
  removeTask: [id: string];
}>();
</script>

<template>
  <TransitionGroup name="task-list" tag="div" class="task-list">
    <article v-for="task in tasks" :key="task.id" class="task">
      <label>
        <input
          type="checkbox"
          :checked="task.done"
          @change="emit('toggleDone', task.id)"
        />
        <span :class="{ done: task.done }">{{ task.title }}</span>
      </label>
      <button class="outline" @click="emit('removeTask', task.id)">
        Remove
      </button>
    </article>
  </TransitionGroup>
</template>

<style scoped>
.task-list {
  position: relative;
  margin-top: 1rem;
}

.task {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.done {
  text-decoration: line-through;
}

.task-list-move,
.task-list-enter-active,
.task-list-leave-active {
  transition: all 0.5s ease;
}
.task-list-enter-from,
.task-list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
/* Take leaving items out of the flow so the others can slide up. */
.task-list-leave-active {
  position: absolute;
  width: 100%;
}
</style>
