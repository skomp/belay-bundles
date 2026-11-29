# A Beginner's Guide to Svelte: Build a Reading List

**Bundle id:** `svelte-beginners-guide`
**Scale:** standard (9 lessons, several sittings)
**Status:** draft, pending author approval
**Date:** 2026-11-29

A project-driven introduction to Svelte 5 and TypeScript: the learner builds one small
reading-list app, lesson by lesson, from an empty Vite project to a production build.

## The learner

For someone who knows JavaScript, HTML and CSS — functions, arrays, objects, a little DOM —
and has never used a component framework. They have not necessarily written TypeScript;
the course uses it throughout and teaches the parts the app needs (interfaces, typed props,
type errors from `svelte-check`) where the app needs them, never as a chapter of its own.
`level: beginner`.

At the end they have a working reading-list app — add a book, mark it read, filter by
status, remove it, and keep the list across reloads — written in Svelte 5 with runes and
TypeScript, with component tests and a production build. They can explain why each piece
of state is `$state`, `$derived` or neither, and where it lives.

**One sentence:** they can build and explain a small reactive Svelte 5 app on their own,
and they can tell modern Svelte from the Svelte 4 code most of the internet still shows.

## The arc

| # | slug | purpose | objective | instructive failure | completion | design_refs | validators |
|---|---|---|---|---|---|---|---|
| 01 | `first-component` | get a Svelte + TS project running and make the first component their own | project scaffolding with Vite; what a `.svelte` file is; markup with `{expressions}`; scoped styles | picking the plain `svelte` template instead of `svelte-ts`; scaffolding into the non-empty workspace and not understanding the prompt; forgetting `npm install`; styling `body` from a component and seeing nothing, because component styles are scoped | `scaffolded` and `check` pass; the dev server shows a styled heading and one hard-coded book from `App.svelte`; the learner can say why a style on `body` in `App.svelte` did not apply | `#runes-only` | `scaffolded`, `check`, `in-browser` |
| 02 | `state-and-events` | make the page respond to the learner | reactivity with `$state`; event handlers as attributes (`onclick`); two-way binding with `bind:value` | declaring a plain `let` and watching the UI not update (and reading the `non_reactive_update` warning); copying `on:click` from an old tutorial and getting a mixed-syntax error | a title and an author input plus an "Add" button update visible state; `check` passes with no warnings | `#runes-only` | `check`, `in-browser` |
| 03 | `lists-and-conditionals` | turn one book into a list of books | a TypeScript `interface`; `$state` arrays and deep reactivity; keyed `{#each}`; `{#if}` / `{:else}` | an unkeyed `{#each}` that shows the wrong row's checkbox after a removal; assuming `push` will not update the UI because an old tutorial said to reassign | added books appear in a keyed list; removing a book removes the right one; an empty-state message shows when the list is empty; `check` passes | `#book-model`, `#runes-only`, `#state-ownership` | `check`, `in-browser` |
| 04 | `components-and-props` | `App.svelte` has grown too big to read | components; typed `$props()`; callback props as the way a child reports an event | mutating a prop the parent owns and meeting the ownership warning; an untyped `$props()` that hides a misspelt prop until runtime; naming the callback like a DOM event and confusing it with one | the list item and the form are their own components (`BookItem.svelte`, `BookForm.svelte`) with typed props; the list still lives in `App.svelte`; behaviour is unchanged; `check` passes | `#book-model`, `#state-ownership`, `#runes-only` | `check`, `in-browser` |
| 05 | `derived-state` | filter buttons and counts that are always right | `$derived` and `$derived.by`; deriving instead of syncing | storing the filtered list in a second `$state` and updating it by hand, so it drifts after a toggle; putting a multi-statement computation in `$derived` instead of `$derived.by` | All / Unread / Read filters work; the "n of m read" count is correct after every add, toggle and remove; no filtered list is held in `$state`; `check` passes | `#book-model`, `#state-ownership` | `check`, `in-browser` |
| 06 | `testing-components` | prove the app works without clicking through it | installing and configuring Vitest with `@testing-library/svelte` and jsdom; rendering a component in a test; querying by role and text; simulating a user | a test that fails with a lifecycle / `mount` error because the test run resolves Svelte's server build (the browser resolve condition is missing); querying by CSS class instead of by role; a test that passes because it asserts nothing | `test` passes with at least one test for `BookItem` (renders title and author; the toggle calls its callback) and one for `App` (adding a book shows it, the filter hides it); `check` passes | `#book-model` | `check`, `test` |
| 07 | `effects-and-persistence` | the list disappears on every reload | `$effect` as the escape hatch for side effects; reading initial state from `localStorage`; when **not** to use `$effect` | storing `[object Object]` by writing the array without `JSON.stringify`; using `$effect` to compute a value that should be `$derived`; an effect that writes state it reads and loops; crashing on a missing or corrupt stored value | the list survives a reload; a corrupt `reading-list:v1` value starts an empty list instead of crashing; no `$effect` computes state; `test` and `check` pass | `#persistence-format`, `#book-model`, `#state-ownership` | `check`, `test`, `in-browser` |
| 08 | `shared-state` | passing the list and every callback through each component has become the problem | runes outside components in a `.svelte.ts` module; exporting state without breaking reactivity | exporting `let books = $state([])` and reassigning it, which Svelte refuses; destructuring a reactive object and losing reactivity; keeping two copies of the list, one in the module and one in `App.svelte` | `src/lib/books.svelte.ts` owns the list and its operations; components import it instead of receiving list callbacks; persistence still works; every test from lesson 06 still passes, updated only where a component's props changed | `#state-ownership`, `#persistence-format`, `#runes-only` | `check`, `test`, `in-browser` |
| 09 | `polish-and-ship` | make it feel finished and produce something deployable | `class:` and dynamic classes; `transition:` and why transitions are local by default; `npm run build` and `npm run preview` | a transition that does not play when the whole list first appears, because transitions are local; opening `dist/index.html` straight from disk and getting a blank page, then learning why `preview` exists | read books are styled with `class:`; adding and removing books animate; `build` passes; the learner runs `npm run preview` and the built app behaves like the dev one; `test` and `check` pass | `#state-ownership` | `check`, `test`, `build`, `in-browser` |

## Chapters and milestones

| Chapter | Lessons | What it is |
|---|---|---|
| 1. A component that reacts | 01, 02, 03 | from an empty project to a working list in one file |
| 2. Structure and correctness | 04, 05, 06 | components, derived state, and tests that hold it in place |
| 3. A real app | 07, 08, 09 | persistence, shared state, and a production build |

## Teaching stance

```yaml
style: [project-driven, interactive]
workspace_kind: new-repository
tutor_owned:    [tutorial/**]
learner_owned:  [src/**, index.html, package.json, package-lock.json, vite.config.ts, svelte.config.js, "tsconfig*.json"]
ownership_policy: tutor-must-not-edit-learner-owned

validators:
  node-present: { kind: command, command: [node, -e, "process.exit(+process.versions.node.split('.')[0] >= 20 ? 0 : 1)"] }
  scaffolded:   { kind: file-exists, path: svelte.config.js }
  check:        { kind: command, command: [npm, run, check] }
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
`tsc`). `in-browser` is the learner describing or showing what the running app does; it is
the only way to confirm a visual result, and it is never the only validator after lesson 01.

## Supplied files

**none.** Decided in the interview: the learner scaffolds the project themselves in lesson
01 with `npm create vite@latest`, and installs the test tooling themselves in lesson 06.
Both need the network, so the bundle could not ship their results.

## Durable decisions

### book-model

`interface Book { id: string; title: string; author: string; read: boolean }`, with `id`
from `crypto.randomUUID()`. Introduced in lesson 03. Lessons 03 to 09 key the `{#each}`,
toggle, filter, test and persist by these four fields. A lesson that adds a field, or keys
by index or by title, breaks removal (lesson 03), the tests (06) and old saved data (07).
Resolved.

### runes-only

Svelte 5 runes mode only: `$state`, `$derived`, `$effect`, `$props`, event attributes
(`onclick`), snippets where needed. No `export let`, no `$:`, no `on:` directives, no
`svelte/store`. Most search results and many AI answers still show Svelte 4; the tutor
names the difference when a learner brings one in rather than accepting it. A lesson that
accepted legacy syntax would leave the learner with two mental models and a component that
cannot mix them. Resolved.

### state-ownership

In lessons 02 to 07 the list lives in `App.svelte` and travels down as props, with changes
coming back up through callback props. Lesson 08 moves it into
`src/lib/books.svelte.ts`. This is deliberate: lesson 08 needs the learner to have felt
the cost of passing the list down before it offers the alternative. A lesson before 08 that
introduces a module-level store removes the problem lesson 08 solves. Resolved.

### persistence-format

`localStorage` key `reading-list:v1`, holding a JSON array of `Book`. A missing or
unparseable value means an empty list, never a crash. The `v1` is there so a learner who
later changes the model has an obvious place to version it; the course does not teach a
migration. A lesson that changes the key or the shape silently loses every saved list.
Resolved.

### visual-design

**Open, deliberately.** Layout, colours and CSS approach are the learner's choice. Lessons
require only what a behaviour needs (scoped styles in 01, a `class:` for read books in 09).
The tutor does not grade appearance.

## Coverage

**The course owes the learner:** components, `.svelte` file structure, scoped styles,
runes, `$state`, deep reactivity, `$derived`, `$effect` vs `$derived`, event handling,
`bind:value`, keyed each blocks, `{#if}` blocks, typed props, callback props, TypeScript
interfaces, `svelte-check`, component testing, `@testing-library/svelte`, `localStorage`
persistence, `.svelte.ts` modules, shared state, `class:` directive, transitions,
production build, Svelte 4 vs Svelte 5 syntax.

**Deliberately not taught:** SvelteKit, routing, server-side rendering, load functions and
form actions, `svelte/store`, legacy Svelte 4 syntax (recognised, never written),
snippets beyond what a component needs, context (`setContext`/`getContext`), accessibility
beyond querying by role, CSS frameworks, deployment to a host.

## Proposed manifest fields

```yaml
bundle_format: 1
id: svelte-beginners-guide
version: "1.0"
title: "A Beginner's Guide to Svelte: Build a Reading List"
description: >
  Learn Svelte 5 and TypeScript by building a small reading-list app, from an empty
  Vite project to tested components and a production build.
subjects: [svelte, typescript, frontend, web]
aliases: [svelte 5, runes, sveltejs, javascript framework, reactive ui]
level: beginner
style: [project-driven, interactive]
covers: one entry per coverage topic above that the course teaches from first principles
assumes: [javascript, html, css], each at a working level; npm and a terminal at a basic level
```

## Open questions

None.
