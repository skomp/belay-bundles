# A Beginner's Guide to Svelte: Build a Reading List

**Bundle id:** `svelte-beginners-guide`
**Scale:** standard (9 lessons, several sittings)
**Status:** approved (lesson numbers follow the toolkit: 00 to 08)
**Date:** 2026-11-29 (revised 2026-11-29: the learner is proficient in TypeScript; approved 2026-11-29)

A project-driven introduction to Svelte 5 for TypeScript developers: the learner builds
one small reading-list app, lesson by lesson, from an empty Vite project to typed generic
components, tests and a production build.

## The learner

For someone who is **proficient in TypeScript** and knows HTML and CSS, and who has never
used Svelte. They may or may not have used another component framework; the course
assumes none. They do not need TypeScript taught — interfaces, unions, generics, narrowing
and `tsc` errors are assumed. What the course teaches is how TypeScript meets Svelte: typed
`$props()`, generic components, the `Snippet` type, `ComponentProps`, runes in `.svelte.ts`
modules and in classes. `level: beginner` — a beginner in Svelte, not in programming or in
TypeScript.

At the end they have a working reading-list app — add a book, mark it read, filter by
status, remove it, and keep the list across reloads — written in Svelte 5 with runes,
strictly typed, with a generic list component, component tests and a production build. They
can explain why each piece of state is `$state`, `$derived` or neither, and where it lives.

**One sentence:** they can build and explain a small, fully typed Svelte 5 app on their own,
and they can tell modern Svelte from the Svelte 4 code most of the internet still shows.

## The arc

| # | slug | purpose | objective | instructive failure | completion | design_refs | validators |
|---|---|---|---|---|---|---|---|
| 00 | `first-component` | get a Svelte + TS project running and make the first component their own | project scaffolding with Vite; what a `.svelte` file is; `<script lang="ts">`; markup with `{expressions}`; scoped styles | picking the plain `svelte` template instead of `svelte-ts`; scaffolding into the non-empty workspace and choosing "Remove existing files", which deletes `tutorial/` (the only safe answer is "Ignore files and continue", and `--overwrite` also removes); not knowing that a component with no runes compiles in legacy mode until `compilerOptions.runes` is set; forgetting `npm install`; styling `body` from a component and seeing nothing, because component styles are scoped | `scaffolded`, `runes-forced` and `check` pass; `svelte.config.js` forces runes mode; the dev server shows a styled heading and one hard-coded book from `App.svelte`; the learner can say why a style on `body` in `App.svelte` did not apply | `#runes-only` | `scaffolded`, `runes-forced`, `check`, `in-browser` |
| 01 | `state-and-events` | make the page respond to the learner | what reactivity means (dependent values and UI update when state changes — not responsive design); reactivity with `$state`; how `$state` infers and accepts a type argument; event handlers as attributes (`onclick`); two-way binding with `bind:value` | declaring a plain `let` and watching the UI not update (and reading the `non_reactive_update` warning); copying `on:click` from an old tutorial: alone it is an `event_directive_deprecated` warning, which fails `check`; next to an `onclick` in the same component it is the `mixed_event_handler_syntaxes` error | a title and an author input plus an "Add" button update visible state; `check` passes with no warnings | `#runes-only` | `check`, `in-browser` |
| 02 | `lists-and-conditionals` | turn one book into a list of books | `$state` arrays and deep reactivity; the `$state` proxy and `$state.snapshot`; keyed `{#each}`; `{#if}` / `{:else}`; `class:` for a read book | an unkeyed `{#each}` that shows the wrong row's checkbox after a removal (measured: this shows only for DOM state no `$state` drives, such as an unbound checkbox; `bind:checked` hides the bug rather than fixing it); assuming `push` will not update the UI because an old tutorial said to reassign; logging a book and being confused by the proxy | added books appear in a keyed list; removing a book removes the right one; read books are styled with `class:`; an empty-state message shows when the list is empty; `check` passes | `#book-model`, `#runes-only`, `#state-ownership` | `check`, `in-browser` |
| 03 | `components-and-props` | `App.svelte` has grown too big to read | components; typing `$props()` with a `Props` type on the destructuring; callback props as the way a child reports an event | writing `$props<Props>()`, which Svelte 5 does not accept; mutating a prop the parent owns and meeting the `ownership_invalid_mutation` warning, which appears only in the browser console, never in `check`; naming the callback like a DOM event and confusing it with one | the list item and the form are their own components (`BookItem.svelte`, `BookForm.svelte`) with typed props; the list still lives in `App.svelte`; behaviour is unchanged; `check` passes | `#book-model`, `#state-ownership`, `#runes-only` | `check`, `in-browser` |
| 04 | `derived-state` | filter buttons and counts that are always right | `$derived` and `$derived.by`; deriving instead of syncing; a generic component (`generics="T extends string"`) with a `$bindable` prop | storing the filtered list in a second `$state` and updating it by hand, so it drifts after a toggle; a filter component typed `string`, so a misspelt filter value compiles, and then a plain generic that still compiles it, because `T` is inferred from both `options` and the bound value (measured; only `options: readonly NoInfer<T>[]` rejects it); binding to a prop that is not `$bindable` | All / Unread / Read filters work through a generic `FilterBar` whose own signature makes `check` reject a misspelt filter option; the "n of m read" count is correct after every add, toggle and remove; no filtered list is held in `$state`; `check` passes | `#book-model`, `#state-ownership` | `check`, `in-browser` |
| 05 | `testing-components` | prove the app works without clicking through it | installing and configuring Vitest with `@testing-library/svelte` and jsdom; rendering a component in a test with props typed by `ComponentProps`; querying by role and text; simulating a user | a test that fails with a lifecycle / `mount` error because the test run resolves Svelte's server build (the browser resolve condition is missing); a config with only `resolve.conditions: ['browser']`, which fixes `mount` but leaves no cleanup, so a second test finds two checkboxes; leaving out the `vitest/config` reference, which the tests survive and `check-config` does not; querying by CSS class instead of by role; a test that passes because it asserts nothing | `test` passes with at least one test for `BookItem` (renders title and author; the toggle calls its callback), its props typed with `ComponentProps<typeof BookItem>`, and one for `App` (adding a book shows it, the filter hides it); `check` passes | `#book-model` | `check`, `check-config`, `test` |
| 06 | `effects-and-persistence` | the list disappears on every reload | `$effect` as the escape hatch for side effects; reading initial state from `localStorage` and validating it at the boundary; when **not** to use `$effect` | casting `JSON.parse(...) as Book[]` and trusting it, then crashing on a corrupt value; writing the array without `JSON.stringify` (a `check` error in TypeScript; it becomes `[object Object]` only if the learner silences it with `String(...)`); using `$effect` to compute a value that should be `$derived`; an effect that writes state it reads and throws `effect_update_depth_exceeded` | the list survives a reload; a corrupt or wrongly shaped `reading-list:v1` value starts an empty list instead of crashing; no `$effect` computes state; `test` and `check` pass | `#persistence-format`, `#book-model`, `#state-ownership` | `check`, `check-config`, `test`, `in-browser` |
| 07 | `shared-state` | passing the list and every callback through each component has become the problem | runes outside components in a `.svelte.ts` module; a class with `$state` and `$derived` fields as the shared store | exporting `let books = $state([])` and reassigning it, which Svelte refuses at dev and build time (`state_invalid_export`) although `check` passes; destructuring `store.books` into a local and losing reactivity; passing `store.toggle` as a callback and losing `this`; creating an `$effect` in the class constructor, which throws `effect_orphan`; keeping two copies of the list, one in the store and one in `App.svelte` | `src/lib/books.svelte.ts` exports one instance of a class that owns the list, its derived counts and its operations; components import it instead of receiving list callbacks; persistence still works; every test from lesson 05 still passes, updated only where a component's props changed and to reset the shared store between tests | `#state-ownership`, `#persistence-format`, `#runes-only` | `check`, `check-config`, `test`, `in-browser` |
| 08 | `polish-and-ship` | the each-and-empty-state pattern is repeated, and the app is not yet deployable | a generic `List<T>` component taking `item: Snippet<[T]>` and an optional `empty: Snippet`; `{@render}`; `transition:` and why transitions are local by default; `npm run build` and `npm run preview` | typing the snippet as `Snippet<T>` instead of `Snippet<[T]>`; rendering an optional snippet without guarding it; a transition that does not play when the whole list first appears, because transitions are local; opening `dist/index.html` straight from disk and getting a blank page, then learning why `preview` exists; the lesson 05 tests failing with `element.animate is not a function` once items have a transition, because jsdom has no Web Animations API, and removal assertions then needing `waitFor` | the book list renders through a generic `List<Book>` with an `item` and an `empty` snippet; adding and removing books animate; `build` passes; the tests pass, changed only by an `Element.prototype.animate` stub and waiting for removals; the learner runs `npm run preview` and the built app behaves like the dev one; `test` and `check` pass | `#state-ownership`, `#runes-only` | `check`, `check-config`, `test`, `build`, `in-browser` |

## Chapters and milestones

| Chapter | Lessons | What it is |
|---|---|---|
| 1. A component that reacts | 00, 01, 02 | from an empty project to a working list in one file |
| 2. Structure and correctness | 03, 04, 05 | typed components, derived state, a generic component, and tests that hold it in place |
| 3. A real app | 06, 07, 08 | persistence, a shared store, snippets, and a production build |

## Teaching stance

```yaml
style: [project-driven, interactive]
workspace_kind: new-repository
tutor_owned:    [tutorial/STATE.md, tutorial/DESIGN.md]
learner_owned:  [src/**, public/**, index.html, package.json, package-lock.json, vite.config.ts, svelte.config.js, "tsconfig*.json"]
ownership_policy: tutor-must-not-edit-learner-owned

validators:
  node-present: { kind: command, command: [node, -e, "process.exit(+process.versions.node.split('.')[0] >= 20 ? 0 : 1)"] }
  scaffolded:   { kind: file-exists, path: svelte.config.js }
  runes-forced: { kind: file-contains, path: svelte.config.js, pattern: '^[^/*]*runes:\s*true' }
  check:        { kind: command, command: [npx, svelte-check, --tsconfig, ./tsconfig.app.json, --fail-on-warnings] }
  check-config: { kind: command, command: [npx, tsc, -p, tsconfig.node.json] }
  test:         { kind: command, command: [npx, vitest, run] }
  build:        { kind: command, command: [npm, run, build] }
  in-browser:   { kind: manual }

setup_validators:
  - name: node-present
    describe: confirms Node.js 20 or newer is on your PATH before the first lesson

one_task_at_a_time: true
solution_code: on-request-only
advance_on: validated-evidence-only
```

`check` is the `check` script the Vite `svelte-ts` template writes (`svelte-check` plus
`tsc`). Because the learner is proficient in TypeScript, the course expects `check` to pass
with **no warnings** from lesson 01 on; a warning is a finding, not noise. `in-browser` is
the learner describing or showing what the running app does; it is the only way to confirm
a visual result, and it is never the only validator after lesson 00.

## Supplied files

**none.** Decided in the interview: the learner scaffolds the project themselves in lesson
00 with `npm create vite@latest`, and installs the test tooling themselves in lesson 05.
The scaffold stays with the learner because scaffolding into a non-empty directory without
losing `tutorial/` is itself an objective of lesson 00. The test tooling install needs the
network, so the bundle could not ship its result.

## Durable decisions

### book-model

`interface Book { id: string; title: string; author: string; read: boolean }`, with `id`
from `crypto.randomUUID()`, and `type Filter = 'all' | 'unread' | 'read'`. Introduced in
lessons 02 and 04. Lessons 02 to 08 key the `{#each}`, toggle, filter, test and persist by
these fields. A lesson that adds a field, or keys by index or by title, breaks removal
(lesson 02), the tests (05) and old saved data (06). Resolved.

### runes-only

Svelte 5 runes mode only: `$state`, `$derived`, `$effect`, `$props`, `$bindable`, event
attributes (`onclick`), snippets and `{@render}`. No `export let`, no `$:`, no `on:`
directives, no `<slot>`, no `createEventDispatcher`, no `svelte/store`. Most search results
and many AI answers still show Svelte 4; the tutor names the difference when a learner
brings one in rather than accepting it. A lesson that accepted legacy syntax would leave the
learner with two mental models and a component that cannot mix them. Resolved.

### state-ownership

In lessons 01 to 06 the list lives in `App.svelte` and travels down as props, with changes
coming back up through callback props. Lesson 07 moves it into a class instance exported
from `src/lib/books.svelte.ts`. This is deliberate: lesson 07 needs the learner to have
felt the cost of passing the list down before it offers the alternative. A lesson before
07 that introduces a module-level store removes the problem lesson 07 solves. Resolved.

### persistence-format

`localStorage` key `reading-list:v1`, holding a JSON array of `Book`. The stored value is
untrusted input: it is validated when read, and a missing, unparseable or wrongly shaped
value means an empty list, never a crash. The `v1` is there so a learner who later changes
the model has an obvious place to version it; the course does not teach a migration. A
lesson that changes the key or the shape silently loses every saved list. Resolved.

### visual-design

**Open, deliberately.** Layout, colours and CSS approach are the learner's choice. Lessons
require only what a behaviour needs (scoped styles in 00, a `class:` for read books in 02).
The tutor does not grade appearance.

## Coverage

**The course owes the learner:** components, `.svelte` file structure, `<script lang="ts">`,
scoped styles, runes, `$state`, deep reactivity, `$state` proxies, `$state.snapshot`,
`$derived`, `$derived.by`, `$effect` vs `$derived`, event handling, `bind:value`,
`$bindable`, keyed each blocks, `{#if}` blocks, `class:` directive, typing props, callback
props, generic components, snippets, the `Snippet` type, `{@render}`, `ComponentProps`,
`svelte-check`, component testing, `@testing-library/svelte`, `localStorage` persistence,
`.svelte.ts` modules, runes in classes, shared state, transitions, production build,
Svelte 4 vs Svelte 5 syntax.

**Deliberately not taught:** TypeScript itself (assumed), SvelteKit, routing, server-side
rendering, load functions and form actions, `svelte/store`, legacy Svelte 4 syntax
(recognised, never written), context (`setContext`/`getContext`), actions (`use:`),
accessibility beyond querying by role, CSS frameworks, deployment to a host.

## Proposed manifest fields

```yaml
bundle_format: 1
id: svelte-beginners-guide
version: "1.0"
title: "A Beginner's Guide to Svelte: Build a Reading List"
description: >
  Learn Svelte 5 as a TypeScript developer by building a small reading-list app, from an
  empty Vite project to typed generic components, tests and a production build.
subjects: [svelte, typescript, frontend, web]
aliases: [svelte 5, runes, sveltejs, javascript framework, reactive ui]
level: beginner
style: [project-driven, interactive]
covers: one entry per coverage topic above that the course teaches from first principles
assumes: typescript (proficient); html and css (working); npm and a terminal (working)
```

## Changes after approval

- 2026-11-29: lesson numbers follow the toolkit, 00 to 08.
- 2026-11-29: probing a real `svelte-ts` scaffold showed that a component with no runes compiles in legacy mode, where a plain `let` is reactive and the lesson 01 failure cannot happen. Lesson 00 now sets `compilerOptions: { runes: true }` in `svelte.config.js`, checked by a new `runes-forced` validator. The probe also showed that `create-vite`'s "Remove existing files" answer deletes `tutorial/`, so lesson 00 names the safe answer.

- 2026-11-29: the lesson authors ran every instructive failure against a real scaffold, and the arc rows now name the failures as measured. Two changes of substance. Lesson 04: a plain generic `FilterBar` does not catch a misspelt option, and the lesson reaches `NoInfer`. Lesson 08: transitions break the lesson 05 tests under jsdom, so the lesson teaches the stub and `waitFor`.
- 2026-11-29: `npm run check` exits 0 on warnings, so the `check` validator now runs `svelte-check --fail-on-warnings` directly. The script's `tsc` half became the `check-config` validator, used from lesson 05 on, where `vite.config.ts` gains a `test` block.
- 2026-11-29: `tutor_owned` follows the house form, `[tutorial/STATE.md, tutorial/DESIGN.md]`.
- 2026-11-29: the course-quality audit's proposals P1 to P8 were applied: fallbacks and completion conditions for the usage-site error (03), `state_referenced_locally` (04) and the effect loop (06); a completion condition for the scaffold's unsafe answer (00); `book-model` cited by 08; lesson 07 prose fixes; completion conditions in 04 and 08 that no longer presuppose a mistake; and the 06 persist note.

## Open questions

None.
