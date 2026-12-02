<script lang="ts" setup>
import type { TaskFilter } from "../types";

defineProps<{
  filter: TaskFilter;
  currentFilter: TaskFilter;
}>();

const emit = defineEmits<{
  setFilter: [filter: TaskFilter];
}>();

// Alternative: move the class logic into a computed.
// Assign the props first so they can be used in script:
// const props = defineProps<{ filter: TaskFilter; currentFilter: TaskFilter }>();
// const buttonClass = computed(() =>
//   props.currentFilter === props.filter ? "contrast" : "",
// );
// :class="buttonClass"
</script>

<template>
  <button
    class="secondary"
    :class="{ contrast: currentFilter === filter }"
    @click="emit('setFilter', filter)"
  >
    {{ filter }}
  </button>
</template>

<style scoped>
button {
  text-transform: capitalize;
}
</style>
