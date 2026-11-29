---
id: 07-shared-state
title: Shared state
design_refs: [state-ownership, persistence-format, runes-only]
validators: [check, check-config, test, in-browser]
---

## Purpose

Move the book list, its counts and its operations out of `App.svelte` into one class instance exported from a `.svelte.ts` module, so components import the state instead of having it passed through them.

Since `03-components-and-props` the list has lived in `App.svelte` and every change has come
back up through a callback prop. That was deliberate (`#state-ownership`), and by now the
cost is visible: `App.svelte` is mostly plumbing, and a component that only needs the
unread count still has to be handed it by a parent that does not care. This lesson offers
the alternative - and the four ways it goes wrong, none of which `check` reports.

## Prerequisites

`06-effects-and-persistence` is complete. The list is `$state` in `App.svelte`, filters and
counts are `$derived`, the list persists to `reading-list:v1` through one `$effect` and is
read back through a type guard. `check` passes with 0 errors and 0 warnings and `test`
passes, including the loader's unit tests and tests that reset `localStorage`.

## Learning objectives

- Use runes outside a component, in a `.svelte.ts` module, and say why the file name
  matters
- Write a class whose fields are `$state` and `$derived` and whose methods are the list's
  operations, and export one instance of it
- Explain why exported state may be mutated but not reassigned, and read
  `state_invalid_export` - knowing it comes from the dev server and the build, not from
  `check`
- Explain why destructuring a field out of the instance loses reactivity, and keep reading
  through the instance
- Explain why a method passed as a callback loses `this`, and fix it with an arrow-function
  field or a wrapping arrow
- Keep exactly one owner of the list, and say where `$effect` may and may not be created
- Keep the component tests independent now that they share a module-level instance

## Theory

### Runes outside components

Runes are compiler instructions, not functions. Svelte compiles `.svelte` files, and it also
compiles modules whose name ends in `.svelte.ts` (or `.svelte.js`). In those, `$state`,
`$derived` and `$effect` mean what they mean in a component. A plain `.ts` file is not
touched by the Svelte compiler at all, so a rune in it is not transformed. The name
`src/lib/books.svelte.ts` is therefore not a convention; it is the switch. It is imported
without the `.ts`: `import { ... } from './lib/books.svelte'`.

### The first thing everyone tries: exporting the variable

```ts
export let books = $state<Book[]>([]);
export function clear() { books = []; }
```

`$state` is a compile-time transformation of a **variable**: the compiler rewrites every
read and write of `books` inside this module into a signal access (a signal is Svelte's internal reactive cell). An importing module sees
an ordinary binding. Mutation through the proxy (`books.push(...)`) is visible everywhere,
because everyone holds the same proxy; reassignment replaces the module's own signal value
and cannot reach the importers. Svelte refuses to compile it:

> Cannot export state from a module if it is reassigned. Either export a function returning
> the state value or only mutate the state value's properties (`state_invalid_export`)

**Measured on this course's toolchain: `check` passes this code with 0 errors.** The error
comes from the Svelte compiler when Vite compiles the module - the dev server fails to
serve the module and reports it (in the terminal, and in the browser as an error overlay
or console error), and `npm run build` fails with it. A learner who runs
only `check` will believe it works. Tutor: do not expect `check` to catch it; ask for the
dev server's output.

### A class with rune fields

The shape `#state-ownership` asks for is a class whose fields are runes:

```ts
class Counter {
  count = $state(0);
  doubled = $derived(this.count * 2);
}
```

Svelte compiles each rune field into a private signal behind a getter and setter on the
class, so `counter.count = 5` from anywhere is a tracked write and `counter.doubled` from
anywhere is a tracked read. The class owns the list (`$state`), the counts (`$derived`) and
the operations (methods). The module exports one instance of it, a `const` that is never
reassigned - which is why `state_invalid_export` does not apply: what changes is a
property of the instance, never the export.

### Destructuring takes a snapshot

```ts
const { readCount } = store;
```

reads the getter **once** and copies the number into a local `const`. The local never
changes again; the component shows the count from page load forever (measured: after
adding and toggling a book, the destructured value still read `0` while `store.readCount`
read `1`). The same holds for `let { books } = store`: the local holds today's array, and
the next operation that reassigns `this.books` (a `filter` in `remove`, say) leaves it
pointing at a stale one. `check` is silent about all of this. Read through the instance  - 
`store.readCount` - at the point of use.

### Methods lose `this`

A method is a function on the prototype; `this` is whatever it is called on. In
`store.toggle(id)` it is `store`. Pass the method itself  - 

```svelte
<BookItem onToggle={store.toggle} ... />
```

 -  and `BookItem` later calls `onToggle(id)` with nothing before the dot. Class bodies are
strict mode, so `this` is `undefined`, and the first `this.books` throws: measured, `TypeError:
Cannot read properties of undefined (reading 'find')`, at click time, in the browser
console or the test output. `check` reports nothing: TypeScript does not track `this`
binding through a callback prop. Passed straight to `onclick={store.toggle}` instead, `this`
is the button element, and the failure is stranger.

Three fixes, all correct: declare the operations as arrow-function fields (`toggle = (id:
string) => { ... }`), which close over the instance; bind them in the constructor; or pass
a wrapping arrow at the call site (`onToggle={(id) => store.toggle(id)}`). The first fixes
it once for every caller.

### One owner, and where effects may live

Moving the list is a move, not a copy. A learner who keeps `let books = $state(...)` in
`App.svelte` "for now" and also creates the store has two lists that agree only until one of
them is changed. The symptom is a component that updates and a count that does not, or a
reload that restores the wrong one.

Persistence comes along, and here a measured rule bites: **`$effect` can only be created
while a component (or another effect) is being set up.** A `$effect` in the class
constructor runs when the module is first imported, outside any component, and throws
`effect_orphan` - "`$effect` can only be used inside an effect (e.g. during component
initialisation)". Reading the initial list in the field initialiser is fine (it is a plain
function call). Saving needs an effect that some component creates - either a `$effect` in
`App.svelte` that reads the store, or a store method that `App.svelte` calls during its own
initialisation. (`$effect.root` exists for effects with no component; it is an optional
path.)

### Tests now share an instance

The instance is created when the module is first imported, and within one test file every
test imports the same one (measured: a book added in one test was still in the store at the
start of the next). By default Vitest isolates test files from each other, not tests within
a file. Each `App` test must start from a known store state as well as from cleared
`localStorage`.

## Concepts to teach

Runes in `.svelte.ts` modules and why a plain `.ts` does not work. Exported state:
mutation versus reassignment; `state_invalid_export`, and that it surfaces in the dev
server and the build, not in `check`. Classes with `$state` and `$derived` fields; rune
fields as getter/setter pairs; one exported instance as the store. Destructuring as a
one-time read. Method `this` and callback props; arrow-function fields versus bound methods
versus wrapping arrows. One owner of the list (`#state-ownership`). `$effect` needs a
component context; `effect_orphan`. Persistence unchanged in key, shape and validation
(`#persistence-format`). No `svelte/store` and no `setContext`/`getContext`
(`#runes-only`; context is out of scope). Test isolation with a module singleton.

## Constraints

- `src/lib/books.svelte.ts` exports **one instance** of a class that owns the list (a
  `$state` field), its derived counts (`$derived` fields), and its operations (add, toggle,
  remove). It exports no reassigned `$state` variable.
- No list or count remains in `App.svelte` or any other component. The filter selection
  may stay in `App.svelte`: it is UI state, not the list's.
- Components that change the list call the store instead of receiving list callbacks. A
  presentational component that is also tested in isolation (for example `BookItem`) may
  keep its callback props; the parent then wires them to the store. Both are acceptable;
  the learner should be able to say which they chose and why.
- No `svelte/store`, no `writable`, no context API (`#runes-only`).
- Persistence keeps `reading-list:v1`, the same shape, and the same runtime check
  (`#persistence-format`). The type guard and loader from `06-effects-and-persistence` are
  reused, not rewritten.
- `check` passes with 0 errors and 0 warnings.

## Suggested progression

Start by measuring the problem: count how many props and callback props `App.svelte`
passes down, and which components receive values they only forward. That number is what the
lesson removes.

Let the learner try the shortest version first: a `books.svelte.ts` that exports the list
as a `$state` variable plus functions that operate on it. If their `remove` reassigns
(`books = books.filter(...)`), `check` passes and the dev server stops with
`state_invalid_export`. This is the most likely first hit; recognise it by the learner
saying "check is green but the page is blank or shows an error", or by the message text. Discuss the two
escapes the message names, then move to the class, which is what `#state-ownership` asks
for.

Write the class with the list as a `$state` field, the counts as `$derived` fields, and the
operations as ordinary methods - ordinary methods first, because that is what a TypeScript
developer writes by default. Export one instance. Move the initial load into the field
initialiser, reusing the loader from `06-effects-and-persistence`.

Rewire one component at a time, starting with the ones that only read (the count, the
filter bar's totals). If the learner destructures from the store at the top of a
component's script, the count freezes; recognise it by "the number never changes after
load". Have them explain why before fixing it.

Then the components that change the list. Wherever an operation is passed as a callback
(`onToggle={store.toggle}`), clicking throws `TypeError: Cannot read properties of
undefined` from inside the method. Let it happen and read the stack together: the
throwing line is `this.books`, and the question is what `this` is. Have them pick a fix
and say why it works; arrow-function fields are the usual end point.

Move persistence. If they put `$effect` in the constructor, the app fails at import with
`effect_orphan`; that is the moment to explain component context. Settle on an effect
created from `App.svelte`.

Delete the old list and its callbacks from `App.svelte`, then look for a second copy: any
`$state` holding books outside the store. Run the tests. Expect `App` tests to leak state
into each other through the shared instance; have the learner give each test a known
starting point (a reset in `beforeEach`, alongside clearing `localStorage`) rather than
reordering tests. Change a test only where it must: because a component's props changed,
or to reset the shared state.

## Completion conditions

- `check` passes with 0 errors and 0 warnings.
- `test` passes. The tests from `05-testing-components` and `06-effects-and-persistence`
  still exist and pass; each change is explained by a changed prop list or by the reset of
  shared state, and the tests pass in any order.
- `in-browser`: the dev server starts with no error overlay; adding, toggling, removing and
  filtering work as before; the counts are right after each; a reload restores the list.
- Read from the code: `src/lib/books.svelte.ts` exports exactly one class instance and no
  reassigned `$state`; no list or count lives in any component; no component destructures
  a reactive field out of the store; no store method is passed as a callback in a way that
  loses `this`; persistence uses the same key, shape and type guard.
- The learner can say why `export let books = $state(...)` with reassignment is refused, and
  that `check` did not catch it; why destructuring freezes a value; and why
  `onToggle={store.toggle}` throws unless `toggle` is an arrow-function field or bound.

## On completion, persist

Record in the instance's `STATE.md` that the list now lives in `src/lib/books.svelte.ts`,
the class and instance names, which operations are arrow-function fields or bound, where
the persistence effect is created, and how the tests reset shared state. Note in
`DESIGN.md` the learner's decision on which components import the store directly and which
keep callback props, because `08-polish-and-ship` builds a generic list component on top of
that split.

## Optional deeper paths

`$effect.root`: creating effects outside any component, and the cleanup function it returns
that someone then has to call.

Private rune fields (`#books = $state(...)`) with a public getter, so that only the class's
own methods may reassign the list.

Context (`setContext`/`getContext`) as the alternative to a module singleton when two
instances of the app must not share one store, for example under server rendering. Out of
scope for this course; worth knowing why a singleton is fine in a client-only SPA.

`svelte/store` (`writable`, `$store` auto-subscriptions): what Svelte 4 code used for the
same job. Recognise it in old answers; do not write it (`#runes-only`).
