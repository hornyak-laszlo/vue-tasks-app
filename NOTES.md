# Vue Notes

## Positioning for React developers

- Vue solves similar UI problems as React: component-based architecture, Virtual DOM, one-way data flow via props.
- Typical setup is Vite + Vue plugin (similar dev experience to Vite + React).
- Vue favors progressive adoption: can be embedded in existing pages or used for full SPA applications.
- Tooling:
  - VS Code extension: Vue - Official (Volar)
  - Browser extension: Vue.js Devtools
  - Project scaffolding: `npm create vue@latest` (modern replacement for legacy Vue CLI)
- Ecosystem is smaller than React's, but core libraries (router, state, testing) are first-party and consistent.

## Script setup (`<script setup lang="ts">`)

- `ref()` — reactive wrapper for primitive/object values (`count.value` in script, `count` in template).
- `reactive()` — reactive object/array state without `.value` access.
- `computed()` — cached derived value based on reactive dependencies.
- `watch()` — run side effects on state changes (closest concept to targeted `useEffect` dependency arrays).
- Lifecycle hooks: `onMounted`, `onUpdated`, `onUnmounted`.
- `defineProps()` — typed props declaration for the component.
- `defineEmits()` — typed custom events emitted upward.

## Template essentials

- `{{ value }}` — interpolation.
- `@event` — event listener binding (e.g., `@click`).
- `:attr` / `v-bind:attr` — dynamic attribute or prop binding.
- `v-model` — two-way binding abstraction for input + update event.
- `v-if / v-else-if / v-else` — conditional rendering (mount/unmount).
- `v-show` — conditional visibility via CSS `display`; component stays mounted.
- `v-for="item in items" :key="item.id"` — list rendering with explicit key.
- `:class` / `:style` — reactive class/style bindings.

## Mental mapping: React -> Vue

- JSX render function -> Template syntax (or JSX if preferred, but template is common).
- `useState` -> `ref` / `reactive`.
- `useMemo` -> `computed`.
- `useEffect` -> `watch` + lifecycle hooks.
- Props -> `defineProps`; callbacks via props often become `emit` events.
- Context/global state -> Pinia (common), provide/inject (lightweight local dependency graph).

## Style

- `<style scoped>` scopes selectors to component instance.
- You can still use global styles, CSS modules, or utility frameworks like Tailwind.

## Demo emphasis ideas

- Show how little boilerplate is needed for common UI state.
- Highlight explicit template directives compared with React's JS-in-JSX approach.
- Compare equivalent component side-by-side: React hooks version vs Vue Composition API version.
- Mention what is different, not "better": different defaults and ergonomics.
