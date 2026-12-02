# Vue.js Basics for React Developers — Slide Texts

Suggested timing: ~20–22 min slides, ~25 min demo (45 min total).
Code slides are two-column: React left, Vue right. Code is taken from the demo app wherever possible.

| #   | Slide                               | Time   |
| --- | ----------------------------------- | ------ |
| 1   | Why this talk?                      | 1 min  |
| 2   | Same problems, different defaults   | 1.5 min |
| 3   | The real mindset shift              | 3 min  |
| 4   | Single File Component anatomy       | 1.5 min |
| 5   | Hooks → Composition API             | 2 min  |
| 6   | JSX → template directives           | 2 min  |
| 7   | Callback props → props + emits      | 2 min  |
| 8   | `children` → slots                  | 1.5 min |
| 9   | Custom hooks → composables          | 2 min  |
| 10  | Ecosystem map                       | 1.5 min |
| 11  | React-to-Vue gotchas                | 2 min  |
| 12  | Demo roadmap                        | 1 min  |
| 13  | Recap                               | 1 min  |

---

## Slide 1 — Why this talk?

### On slide

- Goal: learn Vue through the React mental model you already have
- Concepts first, then a code walkthrough of a small tasks app
- Focus: the differences you notice on day 1

### Talk track

- If you know React, most of Vue will feel familiar within an hour.
- We'll map React concepts to Vue one by one, then read the demo app with that map.
- This isn't about which framework is better. It's about where the defaults differ.

---

## Slide 2 — Same problems, different defaults

### On slide

**Shared foundation**

- Component-based UI, one-way data flow through props
- Virtual DOM + diffing
- Vite, TypeScript, devtools, the same testing tools

**Different defaults**

| React                         | Vue                                   |
| ----------------------------- | ------------------------------------- |
| JSX (JavaScript with markup)  | Templates (HTML with directives)      |
| Component re-runs on render   | Setup runs once, reactivity tracks changes |
| Immutable state updates       | Mutable reactive state                |
| Pick router/store from community | Official router + store             |

**Two APIs:** Options API (older tutorials, Vue 2 code) and Composition API with `<script setup>`. **We only use Composition API today.**

### Talk track

- Vue solves the same kind of UI problems, so learning it is low-risk for a React team.
- The table is the agenda. Each row gets its own slide.
- When you search online you'll find a lot of Options API code (`data()`, `methods`, `computed: {}`). It's still supported, but `<script setup>` is the modern default and the closest to hooks.

---

## Slide 3 — The real mindset shift: re-render vs. run once

### On slide

```tsx
// React — the whole function re-runs on every render
function App() {
  const [tasks, setTasks] = useState<Task[]>([]);

  function addTask(title: string) {
    setTasks((prev) => [
      ...prev,
      { id: crypto.randomUUID(), title, done: false },
    ]);
  }

  function toggleDone(id: string) {
    setTasks((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)),
    );
  }
}
```

```ts
// Vue — <script setup> runs ONCE per component instance
const tasks = ref<Task[]>([]);

function addTask(title: string) {
  tasks.value.push({ id: crypto.randomUUID(), title, done: false });
}

function toggleDone(id: string) {
  const task = tasks.value.find((t) => t.id === id);
  if (task) task.done = !task.done;
}
```

- React: re-run the component, then compare the result
- Vue: track which state is **read**, react when it is **written**
- So in Vue there are no dependency arrays, no stale closures and no `useCallback` / `memo` for most code

### Talk track

- This is the most important slide. Everything else follows from it.
- In React, a state change re-runs the component function, so every variable and closure is created again. Dependency arrays and memoization exist to manage that.
- In Vue, the setup code runs once. Reactive values are wrapped (`ref`, or a Proxy for objects), so Vue knows who read them and who changed them. Only the template's render function of affected components re-runs.
- That's why you can just `push` or flip `task.done`. Immutable replacement (`tasks.value = [...tasks.value, x]`) also works, you just don't need it.
- It also explains `.value`: a `ref` is a box, so Vue can intercept reading and writing a primitive.

---

## Slide 4 — Single File Component anatomy

### On slide

```vue
<script setup lang="ts">
// logic + state — runs once
import { computed } from "vue";
const props = defineProps<{ tasks: Task[] }>();
const totalDone = computed(() => props.tasks.filter((t) => t.done).length);
</script>

<template>
  <!-- markup + bindings — re-renders when used state changes -->
  <h3>{{ totalDone }} / {{ tasks.length }} tasks completed</h3>
</template>

<style scoped>
/* only applies to this component */
h3 { text-align: right; }
</style>
```

- React equivalent: `Component.tsx` + `Component.module.css` (or CSS-in-JS)
- `scoped` ≈ CSS Modules, without the `styles.foo` imports

### Talk track

- One `.vue` file contains logic, markup and styles, in a fixed structure.
- Everything declared in `<script setup>` is available in the template automatically. There's no return statement and no export.
- Scoped styles work by adding a data attribute to the elements, similar in result to CSS Modules.

---

## Slide 5 — Hooks → Composition API

### On slide

| React                        | Vue                                        |
| ---------------------------- | ------------------------------------------ |
| `useState`                   | `ref` (any value) / `reactive` (objects)   |
| `useMemo`                    | `computed` — **no dependency array**       |
| `useEffect`                  | `watch`, `watchEffect`, `onMounted`, `onUnmounted` |
| `useRef` (DOM element)       | `useTemplateRef`                           |
| `useRef` (mutable value)     | a plain `let` — setup runs once            |
| `useCallback`, `React.memo`  | not needed                                 |
| `useContext`                 | `provide` / `inject`                       |
| custom hooks                 | composables (slide 9)                      |

```tsx
// React
const filteredTasks = useMemo(
  () => tasks.filter((t) => !t.done),
  [tasks],
);
```

```ts
// Vue (App.vue)
const filteredTasks = computed(() =>
  tasks.value.filter((t) => !t.done),
);
```

### Talk track

- `computed` finds its dependencies by itself and caches the result until one of them changes.
- `watchEffect` is closest to `useEffect`: it runs immediately and tracks whatever it reads. `watch` is the explicit version: you name the source and get old and new values.
- `useRef` for mutable values has no direct equivalent because it isn't needed. A normal variable in setup already survives re-renders.

---

## Slide 6 — JSX → template directives

### On slide

| JSX                                       | Vue template                          |
| ----------------------------------------- | ------------------------------------- |
| `{value}`                                 | `{{ value }}`                         |
| `<Comp title={x} />`                      | `<Comp :title="x" />`                 |
| `onClick={handler}`                       | `@click="handler"`                    |
| `{cond ? <A /> : <B />}`                  | `v-if` / `v-else`                     |
| `style={{ display: cond ? "" : "none" }}` | `v-show="cond"`                       |
| `{items.map((i) => <Row key={i.id} />)}`  | `<Row v-for="i in items" :key="i.id" />` |
| `className={clsx({ done })}`              | `:class="{ done }"`                   |
| `value` + `onChange`                      | `v-model`                             |
| `e.preventDefault()` in handler           | `@submit.prevent`                     |

```tsx
// React — controlled input
const [newTask, setNewTask] = useState("");
<input value={newTask} onChange={(e) => setNewTask(e.target.value)} />
```

```vue
<!-- Vue (TaskForm.vue) -->
<input v-model="newTask" />
```

### Talk track

- Most everyday Vue templates use just these directives.
- `v-if` mounts and unmounts. `v-show` keeps the element and toggles CSS `display`, so it's cheaper for things that toggle often.
- `v-model` is shorthand for `:value` plus an `@input` listener. It's not magic two-way data binding, just less boilerplate.
- Modifiers like `.prevent`, `.stop` and `.enter` move event plumbing out of your handlers.
- If you really want JSX, Vue supports it, but templates let the compiler optimize more.

---

## Slide 7 — Callback props → props + emits

### On slide

```tsx
// React
type Props = {
  filter: TaskFilter;
  currentFilter: TaskFilter;
  onSetFilter: (f: TaskFilter) => void;
};

function FilterButton({ filter, currentFilter, onSetFilter }: Props) {
  return (
    <button
      className={currentFilter === filter ? "contrast" : ""}
      onClick={() => onSetFilter(filter)}
    >
      {filter}
    </button>
  );
}

<FilterButton filter="all" currentFilter={filter} onSetFilter={setFilter} />
```

```vue
<!-- Vue (FilterButton.vue) -->
<script setup lang="ts">
defineProps<{ filter: TaskFilter; currentFilter: TaskFilter }>();
const emit = defineEmits<{ setFilter: [filter: TaskFilter] }>();
</script>

<template>
  <button
    :class="{ contrast: currentFilter === filter }"
    @click="emit('setFilter', filter)"
  >
    {{ filter }}
  </button>
</template>

<!-- parent -->
<FilterButton filter="all" :current-filter="filter" @set-filter="setFilter" />
```

- Props go down, events go up, same as React
- Events are declared and typed separately, not mixed into props
- `v-model` on components (`defineModel`) ≈ a `value` + `onChange` prop pair

### Talk track

- In React, "child talks to parent" means passing a function as a prop. In Vue, the child emits an event and the parent listens with `@`.
- Because `defineEmits` is separate from props, the component's contract is explicit: these are its inputs, these are its outputs.
- Props are read-only in Vue too, and Vue warns at runtime if you mutate one.

---

## Slide 8 — `children` → slots

### On slide

```tsx
// React
function Card({ title, children, footer }: CardProps) {
  return (
    <article>
      <h3>{title}</h3>
      {children}
      <footer>{footer}</footer>
    </article>
  );
}

<Card title="Tasks" footer={<button>Clear done</button>}>
  <TaskList tasks={tasks} />
</Card>
```

```vue
<!-- Vue (Card.vue, script omitted) -->
<template>
  <article>
    <h3>{{ title }}</h3>
    <slot />
    <footer><slot name="footer" /></footer>
  </article>
</template>

<Card title="Tasks">
  <TaskList :tasks="tasks" />
  <template #footer><button>Clear done</button></template>
</Card>
```

| React                         | Vue                                  |
| ----------------------------- | ------------------------------------ |
| `children`                    | default `<slot />`                   |
| JSX passed as a prop          | named slot `<slot name="footer" />`  |
| render prop `renderItem={(task) => …}` | scoped slot `<template #item="{ task }">` |

### Talk track

- Slots are Vue's way to pass markup into a component.
- Scoped slots are render props: the child passes data back out to the content the parent provided.
- Our demo doesn't use slots yet. This is where you'd reach for them, for example to customize how a task row looks.

---

## Slide 9 — Custom hooks → composables

### On slide

```ts
// React — useTasks.ts
export function useTasks() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const doneCount = useMemo(
    () => tasks.filter((t) => t.done).length,
    [tasks],
  );
  const addTask = useCallback((title: string) => {
    setTasks((prev) => [
      ...prev,
      { id: crypto.randomUUID(), title, done: false },
    ]);
  }, []);
  return { tasks, doneCount, addTask };
}
```

```ts
// Vue — useTasks.ts
export function useTasks() {
  const tasks = ref<Task[]>([]);
  const doneCount = computed(
    () => tasks.value.filter((t) => t.done).length,
  );
  function addTask(title: string) {
    tasks.value.push({ id: crypto.randomUUID(), title, done: false });
  }
  return { tasks, doneCount, addTask };
}
```

- Same idea and naming convention (`useX`), same purpose: reusable stateful logic
- Runs once, so there's no call-order problem across re-renders and no stale closures
- Call it synchronously in `<script setup>` (lifecycle hooks and `inject` depend on that)
- Move the `ref` outside the function and every caller shares one piece of state
- Ready-made composables: VueUse (≈ react-use / usehooks-ts)

### Talk track

- Composables are the Vue answer to custom hooks, and React devs usually like them right away.
- Because a `ref` works anywhere, not only inside components, a composable with module-level state is a simple shared store. For anything larger, use Pinia.

---

## Slide 10 — Ecosystem map

### On slide

| Need            | React                              | Vue                                     |
| --------------- | ---------------------------------- | --------------------------------------- |
| Scaffolding     | `npm create vite@latest`           | `npm create vue@latest`                 |
| Routing         | React Router, TanStack Router      | Vue Router (official)                   |
| Global state    | Redux Toolkit, Zustand, Context    | Pinia (official), `provide` / `inject`  |
| Meta-framework  | Next.js, React Router (framework)  | Nuxt                                    |
| Data fetching   | TanStack Query                     | TanStack Query (Vue adapter)            |
| Utilities       | react-use, usehooks-ts             | VueUse                                  |
| Testing         | Vitest / Jest + Testing Library    | Vitest + Vue Test Utils / Testing Library |
| Editor          | built-in TS support                | "Vue - Official" extension              |
| Devtools        | React DevTools                     | Vue Devtools                            |

### Talk track

- Vue's ecosystem is smaller, but the core pieces (router, store, devtools, editor tooling) are maintained by the Vue team, so there are fewer competing "standard" choices.
- Many tools you already use (Vite, Vitest, TanStack Query, Testing Library, Tailwind) work the same way in Vue.
- Performance advice carries over: stable keys, avoid unnecessary work, split large components. Fine-grained reactivity means you rarely need manual memoization.

---

## Slide 11 — React-to-Vue gotchas

### On slide

- Forgetting `.value` in script (templates unwrap refs automatically)
- Destructuring a `reactive()` object breaks reactivity → keep the object, or use `toRefs`
- `watch(props.filter, …)` ❌ → `watch(() => props.filter, …)` ✅
- Using `watch` + assignment where a `computed` is enough (the `useEffect` + `setState` anti-pattern again)
- Mutating props → emit an event instead (or use `defineModel`)
- Event names: declared as `setFilter`, usually written `@set-filter` in templates (both work, pick one)

### Talk track

- These are the mistakes almost every React developer makes in their first week.
- The watch one is subtle: `props.filter` is evaluated once and gives a plain string. A getter function gives Vue something it can track.
- Since Vue 3.5, destructuring `defineProps` is reactive. Destructuring `reactive()` still isn't.

---

## Slide 12 — Demo roadmap

### On slide

- App: add, complete, remove and filter tasks
- `App.vue` — state in a `ref`, `computed` filter, direct mutation (slides 3, 5)
- `TaskForm.vue` — `v-model`, `@submit.prevent`, emitting `addTask` (slides 6, 7)
- `TaskHeader.vue` + `FilterButton.vue` — props down, events up, `:class` object (slide 7)
- `TaskList.vue` — `v-for` + `:key`, built-in `<TransitionGroup>` animations

### Talk track

- We won't just read syntax. For each file, we connect it to a slide we just saw.
- Look for where state lives, where values are derived, how the template is wired and how components talk to each other.

---

## Slide 13 — Recap

### On slide

- Same problems, same building blocks: components, props, virtual DOM, Vite
- Biggest shift: **setup runs once, reactivity tracks changes**. Mutate state, no dependency arrays
- Hooks → Composition API, custom hooks → composables, `children` → slots
- Templates are JSX with directives: `:bind`, `@event`, `v-if`, `v-for`, `v-model`
- Different defaults, not better or worse

### Talk track

- The goal is confidence, not choosing sides.
- If one thing sticks, make it slide 3. Most other differences follow from it.
- Next step: run the demo (`pnpm install && pnpm dev`) and try changing it.
