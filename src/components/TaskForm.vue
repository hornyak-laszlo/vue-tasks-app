<script lang="ts" setup>
import { ref } from "vue";

const emit = defineEmits<{
  addTask: [newTask: string];
}>();

const newTask = ref("");
const error = ref("");

function formSubmitted() {
  if (newTask.value.trim()) {
    emit("addTask", newTask.value.trim());
    newTask.value = "";
  } else {
    error.value = "Task cannot be empty!";
  }
}

// "Controlled input" version, like React's value + onChange.
// Note: use @input, not @change. Vue's @change is the native change event
// and only fires on blur, while React's onChange fires on every keystroke.
// function onInput(e: Event) {
//   newTask.value = (e.target as HTMLInputElement).value;
//   error.value = "";
// }
</script>

<template>
  <form @submit.prevent="formSubmitted">
    <label>
      New Task
      <input
        v-model="newTask"
        name="newTask"
        :aria-invalid="!!error || undefined"
        :aria-describedby="error ? 'invalid-helper' : undefined"
        @input="error = ''"
      />
      <!-- <input
        :value="newTask"
        name="newTask"
        :aria-invalid="!!error || undefined"
        :aria-describedby="error ? 'invalid-helper' : undefined"
        @input="onInput"
      /> -->
      <small v-if="error" id="invalid-helper">
        {{ error }}
      </small>
    </label>
    <div class="button-container">
      <button>Add</button>
    </div>
  </form>
</template>

<style scoped>
.button-container {
  display: flex;
  justify-content: end;
  gap: 0.5rem;
}
</style>
