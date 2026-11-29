# Design decisions

Durable decisions about the reading-list app that later lessons depend on. The tutor loads
only the sections a lesson names in `design_refs`, and appends the decisions the learner
makes during the course.

## Book model {#book-model}

```ts
interface Book {
  id: string;      // crypto.randomUUID()
  title: string;
  author: string;
  read: boolean;
}

type Filter = 'all' | 'unread' | 'read';
```

`Book` arrives in lesson 02 and `Filter` in lesson 04. Every later lesson keys, toggles,
filters, tests and persists by these fields.

What breaks if a lesson contradicts it: keying `{#each}` by index or title breaks removal
(lesson 02); a new or renamed field breaks the tests (lesson 05) and every saved list
(lesson 06). A learner who wants another field may add it after the course; inside it, the
model is fixed. Resolved.

## Runes only {#runes-only}

Svelte 5 runes mode only, forced for the whole project by `compilerOptions: { runes: true }` in `svelte.config.js` (lesson 00). Without it, a component that uses no rune compiles in legacy mode, where a plain `let` is reactive and `export let` works, which hides exactly the mistakes this course teaches from. Runes: `$state`, `$derived`, `$effect`, `$props`, `$bindable`, event
attributes (`onclick`), snippets and `{@render}`.

Not written in this course: `export let`, `$:`, `on:` directives, `<slot>`,
`createEventDispatcher`, `svelte/store`. Most search results and many AI answers still show
Svelte 4. When a learner brings one in, name it as Svelte 4, show the runes form, and have
the learner write that. Do not accept the legacy form "because it works": a component that
uses one rune cannot use legacy syntax, and two mental models are worse than one.

Resolved.

## State ownership {#state-ownership}

Lessons 01 to 06: the book list lives in `App.svelte` as `$state`. It travels down to child
components as props, and changes come back up through callback props (`onToggle`,
`onRemove`, `onAdd`).

Lesson 07: the list moves into one class instance exported from `src/lib/books.svelte.ts`,
with the list as a `$state` field, the counts as `$derived` fields, and the operations as
methods. Components import the instance.

This order is deliberate. Lesson 07 has to start from the cost of passing the list and
every callback down by hand. A learner who reaches for a module-level store before lesson
07 has removed the problem lesson 07 solves: say so, and keep the state in `App.svelte`
until then. Resolved.

## Persistence format {#persistence-format}

`localStorage` key `reading-list:v1`, holding a JSON array of `Book`.

The stored value is untrusted input. It is parsed and checked when read: a missing value,
a value that does not parse, or a value that is not an array of well-formed `Book`s gives an
empty list, never a crash. A type assertion on `JSON.parse` is not a check.

The `v1` gives a learner who later changes the model an obvious place to version it. The
course does not teach a migration. A lesson that changes the key or the shape silently
loses every saved list. Resolved.

## Visual design {#visual-design}

**Open, deliberately.** Layout, colours and CSS approach are the learner's choice. Lessons
require only what a behaviour needs: a scoped style in lesson 00, a `class:` for read books
in lesson 02, a transition in lesson 08. Do not grade appearance.
