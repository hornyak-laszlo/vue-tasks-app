# Vue.js Basics for React Developers — Slide Texts

## Slide 1 — Why this talk?

### On slide

- Goal: learn Vue fundamentals through a React mental model
- First concepts, then code demo
- Focus: practical differences you feel on day 1

### Talk track

- If you know React, Vue will feel familiar quickly.
- We will map concepts one by one, then read the demo app with that map.

## Slide 2 — Shared foundation (React and Vue)

### On slide

- Component-based UI
- Virtual DOM diffing
- Props for parent -> child data flow
- Devtools + modern build tooling (Vite)

### Talk track

- Vue is not a different category of framework; it solves the same UI class of problems.
- This reduces migration/learning risk for React teams.

## Slide 3 — Main mindset shift

### On slide

- React: “UI is a function of state” with JSX and hooks
- Vue: “state + template directives” with declarative HTML-first syntax
- Both are declarative; ergonomics differ

### Talk track

- In React, logic and markup are usually blended in JSX.
- In Vue, template syntax and directives carry more of the rendering intent explicitly.

## Slide 4 — Single File Component anatomy

### On slide

- `<script setup lang="ts">` — logic/state
- `<template>` — UI structure and bindings
- `<style scoped>` — component-local CSS

### Talk track

- Vue SFC keeps related logic/template/style together.
- This is similar in spirit to co-locating component files in React, but more structured by default.

## Slide 5 — React state/hooks -> Vue reactivity

### On slide

- `useState` -> `ref` / `reactive`
- `useMemo` -> `computed`
- `useEffect` -> `watch` + lifecycle hooks (`onMounted`, ...)

### Talk track

- `ref` is the basic reactive primitive.
- `computed` is derived/cached state.
- `watch` is for side effects when specific reactive inputs change.

## Slide 6 — Template directives you use immediately

### On slide

- `{{ }}` interpolation
- `:prop="value"` dynamic binding
- `@click="handler"` event binding
- `v-if` vs `v-show`
- `v-for` + `:key`
- `v-model` for form input binding

### Talk track

- Most day-to-day rendering in Vue is these directives.
- `v-if` unmounts/mounts; `v-show` only toggles CSS display.

## Slide 7 — Component communication

### On slide

- Parent -> child: `defineProps`
- Child -> parent: `defineEmits`
- Compare to React callback props

### Talk track

- In React, child-to-parent communication is usually callback props.
- In Vue, explicit custom events (`emit`) make this contract visible.

## Slide 8 — Global concerns: routing and state

### On slide

- Routing: Vue Router (official)
- Global store: Pinia (official recommendation)
- Also possible: provide/inject for local dependency trees

### Talk track

- Vue’s core ecosystem is smaller but very coherent.
- For teams, this often means fewer competing “standard” choices.

## Slide 9 — Performance and DX notes

### On slide

- Fast local dev with Vite
- Fine-grained reactivity model
- Good TypeScript support with Volar
- Strong Vue Devtools inspection

### Talk track

- Performance patterns are familiar: stable keys, avoid unnecessary work, split large components.
- Tooling quality is production-ready.

## Slide 10 — Common React-to-Vue gotchas

### On slide

- Forgetting `.value` in script when using `ref`
- Using `watch` where `computed` is enough
- Mixing `v-if`/`v-show` without lifecycle intent
- Mutating props directly

### Talk track

- These are the first mistakes most React developers hit.
- Once these are clear, Vue development becomes very predictable.

## Slide 11 — Demo roadmap (before showing code)

### On slide

- App features: task list, add/remove, completion toggle, filter
- What to look for:
  - where state lives (`ref`/`reactive`)
  - where derivation happens (`computed`)
  - how UI is wired (template directives)
  - how components communicate (props/emits)

### Talk track

- We are not just reading syntax; we are mapping each line to a concept already introduced.

## Slide 12 — Recap

### On slide

- Vue is easy to learn from a React baseline
- Biggest delta is template + directive style
- React hooks map cleanly to Vue Composition API primitives
- Next step: read and run the demo app

### Talk track

- The objective is confidence, not framework tribalism.
- After this, code walkthrough should feel straightforward.
