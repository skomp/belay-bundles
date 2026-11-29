# A Beginner's Guide to Svelte: Build a Reading List

## Goal

You build one small app — a reading list — with Svelte 5 and TypeScript. You can add a
book, mark it read, filter by status, remove it, and keep the list across reloads. At the
end the app is strictly typed, has component tests, and is a production build.

More important than the app: you can explain why each piece of state is `$state`,
`$derived` or neither, and where it lives. You can also tell modern Svelte from the
Svelte 4 code that most of the internet still shows.

## Who this is for

You know TypeScript well, and you know HTML and CSS. You have not used Svelte. The course
does not teach TypeScript. It teaches where TypeScript meets Svelte: typed props, generic
components, typed snippets, and runes in `.svelte.ts` modules and classes.

You need Node.js 20 or newer and a terminal.

## Two words to keep apart

**Reactive** means that when a value changes, everything that depends on it updates
automatically. A spreadsheet is reactive: change cell A1 and every formula that reads A1
recalculates. In Svelte, state and the parts of the page that show it work the same way.

**Responsive** means a layout that adapts to screen size. That is CSS, and this course does
not teach it.

## How this course teaches

- **One project, start to finish.** You scaffold an empty project in lesson 00 and every
  lesson changes the code you already have. Nothing is handed to you finished.
- **Each lesson starts from a problem in your code.** Components arrive when `App.svelte`
  is too big to read. Shared state arrives when passing the list down by hand has become
  the problem. You feel the cost before you get the tool.
- **You write the code.** The tutor explains, asks, reviews and points at the mistake. It
  shows a solution only when you ask for one.
- **Checks, not impressions.** A lesson is complete when its checks pass: `npm run check`
  (with no warnings), the tests, the build, and what the running app does.
- **Svelte 5 runes only.** When an answer from the web uses `export let`, `$:` or
  `on:click`, it is Svelte 4. The tutor says so, and you write the modern form.

## Lessons

### Chapter 1 — A component that reacts

From an empty project to a working list in one file.

- **00 · First component** — scaffold a Vite + Svelte + TypeScript project and make the first
   component your own.
- **01 · State and events** — make the page respond with `$state`, `onclick` and `bind:value`.
- **02 · Lists and conditionals** — a keyed list of books, an empty state, and a style for read
   books.

### Chapter 2 — Structure and correctness

Typed components, derived state, a generic component, and tests that hold it in place.

- **03 · Components and props** — split `App.svelte` into typed components that talk through
   callback props.
- **04 · Derived state** — filters and counts that are always right, through a generic filter
   component.
- **05 · Testing components** — Vitest and Testing Library, so you stop clicking through the
   app by hand.

### Chapter 3 — A real app

Persistence, a shared store, snippets, and a production build.

- **06 · Effects and persistence** — keep the list across reloads, and learn when not to use
   `$effect`.
- **07 · Shared state** — move the list into a class in a `.svelte.ts` module.
- **08 · Polish and ship** — a generic list component with snippets, transitions, and a
   production build.

## Milestones

- **After lesson 02:** a working reading list in one component.
- **After lesson 05:** a structured, typed, tested app.
- **After lesson 08:** a persistent app with shared state, as a production build.

## Topics this course must cover

- components
- svelte file structure
- scoped styles
- runes
- reactive state
- deep reactivity
- state proxies and `$state.snapshot`
- derived state
- effects
- effect vs derived
- event handling
- two-way binding
- keyed each blocks
- if blocks
- class directive
- typed props
- callback props
- `$bindable`
- generic components
- snippets
- the `Snippet` type
- `ComponentProps`
- svelte-check
- svelte component testing
- Testing Library
- localStorage persistence
- validating untrusted data
- shared state modules
- runes in classes
- svelte transitions
- production build
- svelte 4 vs 5

## Not in this course

- TypeScript itself (assumed)
- SvelteKit, routing, server-side rendering, load functions and form actions
- `svelte/store`
- writing Svelte 4 syntax (you learn to recognise it, never to write it)
- context (`setContext` / `getContext`)
- actions (`use:`)
- accessibility beyond querying by role in tests
- responsive design and CSS frameworks
- deploying to a host
