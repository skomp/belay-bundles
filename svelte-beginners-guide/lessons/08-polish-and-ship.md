---
id: 08-polish-and-ship
title: Polish and ship
design_refs: [book-model, state-ownership, runes-only]
validators: [check, check-config, test, build, in-browser]
---

## Purpose

Replace the hand-written each-and-empty-state markup with a generic `List<T>` component that takes snippets, animate books in and out, and produce a production build that runs.

The `{#each}` with its `{:else}` empty message has been written by hand since
`02-lists-and-conditionals`, and the app has never left the dev server. This lesson closes
both: a reusable, precisely typed list component built on snippets - Svelte 5's
replacement for slots - a transition that shows exactly what "local" means, and a build
whose output does not work the way most people first try to open it.

## Prerequisites

`07-shared-state` is complete. The list lives in one class instance exported from
`src/lib/books.svelte.ts`; components read it through the instance; persistence works.
`check` passes with 0 errors and 0 warnings and `test` passes in any order. The learner has
written a generic component with `generics="..."` in `04-derived-state`.

## Learning objectives

- Write a snippet with `{#snippet}`, pass it to a component, and render it with `{@render}`
- Type a snippet prop with `Snippet<[T]>` and explain why the argument list is a tuple
- Make a snippet prop optional and render it safely
- Write a generic `List<T>` component whose item snippet is typed by the list it is given,
  and keep its `{#each}` keyed
- Add a `transition:` to list items, and explain why transitions are local by default and
  what that means when the list goes from empty to one book
- Keep the component tests passing when transitions run in jsdom
- Build the app with `npm run build`, explain why `dist/index.html` opened from disk shows
  a blank page, and serve the build with `npm run preview`

## Theory

### Snippets: markup as a value

A snippet is a named piece of markup, declared in a component's template, that can take
parameters:

```svelte
{#snippet badge(label: string)}
  <span class="badge">{label}</span>
{/snippet}

{@render badge('new')}
```

It is a value: it can be passed to a child component as a prop. A snippet declared
**directly inside a component's tags** becomes a prop of that name automatically, so

```svelte
<Panel>
  {#snippet header()}<h2>Title</h2>{/snippet}
</Panel>
```

passes `header` to `Panel`. Inside the child, the prop is rendered with `{@render
header()}`. This is what replaces Svelte 4's `<slot>` and `let:` directives - when an old
answer shows `<slot name="item" {item} />`, it is Svelte 4 (`#runes-only`), and the
snippet is the form to write.

### Typing a snippet: the tuple

The type is `Snippet` from `svelte`. Its type parameter is the **list of parameters**, as a
tuple:

```ts
import type { Snippet } from 'svelte';
let { row }: { row: Snippet<[string, number]> } = $props();   // row(name, index)
```

So a snippet taking one `T` is `Snippet<[T]>`, not `Snippet<T>`. The mistake is natural  - 
`Array<T>`, `Promise<T>` - and `check` reports it, though not in words that say "tuple":
in a generic component, measured: `Type 'T' does not satisfy the constraint 'unknown[]'`
on the prop type, and `Argument of type '[T]' is not assignable to parameter of type
'number extends T["length"] ? never : T'` on the `{@render}`. A TypeScript developer can
read the first one: the parameter is constrained to an array.

`Snippet` with no argument means no parameters (`Snippet<[]>`).

### Optional snippets

An optional snippet prop (`empty?: Snippet`) may be `undefined`, and `{@render empty()}` on
it is a `check` error - measured: `Cannot invoke an object which is possibly 'undefined'`.
Guard it with `{#if empty}` or use optional-call syntax, `{@render empty?.()}`, which the
Svelte docs show for exactly this case. Rendering nothing when the parent gave no empty
state is the correct behaviour.

### A generic list

`04-derived-state` used `generics="T extends string"`. The list needs a different
constraint: its `{#each}` must stay keyed (an unkeyed list re-uses the wrong row on removal,
as `02-lists-and-conditionals` showed), so the component must be able to get a key from a
`T`. Either constrain `T` (for example to something with an `id`) or take a key function
as a prop. With the constraint in the `generics` attribute and the item snippet typed
`Snippet<[T]>`, the parent writes `<List items={store.visible}>` and the snippet's parameter
is inferred as `Book` - measured: a `{#snippet item(b)}` passed to such a list type-checks
`b.title.toUpperCase()` with no annotation. The list knows nothing about books; the parent
knows nothing about keys or empty states.

### Transitions are local

```svelte
<script lang="ts">
  import { fade } from 'svelte/transition';
</script>
{#if visible}<p transition:fade>hello</p>{/if}
```

`transition:` plays when the element enters or leaves the DOM because of a state change.
The Svelte docs: "Transitions are local by default. Local transitions only play when the
block they belong to is created or destroyed, *not* when parent blocks are created or
destroyed." For a list, the block an item belongs to is the `{#each}`.

So: with items in the list, adding one creates an `{#each}` item and it animates. But if
the list is wrapped in an `{#if}` that switches between the list and the empty state  - 
which is the natural way to write `List` - adding the **first** book creates the `{#if}`
branch, which is a parent of the `{#each}`, and the item appears with no animation.
Removing the last book likewise destroys the branch and the item vanishes instantly. Nothing
is broken; it is the rule. `transition:slide|global` makes a transition play when parent
blocks change too; whether the learner wants that, or a structure where the `{#each}` is not
inside a switching block, is their decision.

Measured in a component test with `element.animate` stubbed and counted: with the
`{#each}` inside a switching `{#if}`, adding the first book to an empty list made no
animation call and adding the second did animate; with the `{#each}` not inside a switching
block, both adds animated. Items already present when the component first rendered made no
animation call either way, so books loaded from storage appear without animating.

### Transitions in tests (measured)

Svelte runs transitions with the Web Animations API, `element.animate(...)`. jsdom does not
implement it. Once list items have a transition, an `App` test that adds or removes a book
fails with `TypeError: element.animate is not a function` (measured, svelte 5.59, jsdom
31). The usual fix is a small stub of `Element.prototype.animate` installed before the
tests (a Vitest `setupFiles` entry is the natural place), returning an object with a
settable `onfinish` that is called shortly afterwards, plus `cancel()`.

A second effect follows: an element that is transitioning out stays in the DOM until its
outro finishes. A test that removes a book and asserts its absence on the next line now
fails even with the stub (measured: the removed row was still present), and passes when
the assertion waits - `waitFor` or `waitForElementToBeRemoved` from Testing Library.
Neither change weakens a test; both make it describe what a user sees.

### The production build

`npm run build` runs `vite build` (in this template it does not type-check; `check` is still
its own step). It writes `dist/`: an `index.html` and hashed assets. Measured on this
toolchain, `dist/index.html` references its script as `src="/assets/index-<hash>.js"` - an
**absolute** path. Opened from disk with `file://`, `/assets/...` means the root of the
filesystem, the script is not found, and the page is blank (the console says why). The
build is meant to be served from the root of a web server. `npm run preview` (`vite
preview`) is exactly that: a static server over `dist/`, so the built app can be checked
before anyone deploys it. Deploying to a host is not in this course.

## Concepts to teach

Snippets as values; `{#snippet}` and `{@render}`; snippets declared inside a component's
tags as implicit props; snippets replacing `<slot>` and `let:` (`#runes-only`). The
`Snippet` type and its tuple parameter; reading the `unknown[]` constraint error. Optional
snippet props and guarding them (`{#if}` or `{@render x?.()}`). A generic component with a
constraint that keeps `{#each}` keyed, and inference of the snippet parameter at the call
site. `transition:` with `svelte/transition`; local by default; `|global`; no intro on
first mount. jsdom lacking `element.animate`; stubbing it; waiting for outros in tests. `npm
run build` and what `dist/` contains; absolute asset paths; `npm run preview`. The list
still comes from the store (`#state-ownership`): `List` receives items, it does not own
them.

## Constraints

- One generic component (for example `src/lib/List.svelte`) with `<script lang="ts"
  generics="...">`, an `items` prop typed by `T`, a required `item: Snippet<[T]>`, and an
  optional `empty: Snippet`. The book list renders through it as `List<Book>`.
- `List` keeps its `{#each}` keyed by something stable from the item (for books, the `id`
  from `#book-model`), never by index.
- `List` knows nothing about `Book` and imports nothing from the store; it owns no list
  state (`#state-ownership`).
- No `<slot>`, no `let:`, no `$$slots` (`#runes-only`).
- Adding and removing books animate with a `transition:` from `svelte/transition`.
  Appearance is the learner's choice.
- Test changes are limited to making transitions run in jsdom and to waiting for removal;
  no test is deleted or made to assert less.
- `check` passes with 0 errors and 0 warnings.

## Suggested progression

Point at the duplication: the `{#each}`/`{:else}` pair and its empty message, and ask what a
second list (say, "recently removed") would cost to write. That is the motive for `List`.

Start with snippets in place, before any new component: move the markup for one book into
a `{#snippet}` in the component that renders the list and `{@render}` it inside the existing
`{#each}`. Nothing changes on screen; the learner has seen the syntax work.

Create `List` with `generics`. Expect `item: Snippet<T>` first; `check` reports `'T' does
not satisfy the constraint 'unknown[]'`. Recognise it by that message and ask the learner
what the constraint tells them about the parameter. Then add `empty` as optional and render
it without a guard; `check` reports `possibly 'undefined'`. Expect the learner to forget the
key, or to key by index because `T` has no known fields; that is the moment to decide on the
constraint or the key function, and to recall `02-lists-and-conditionals`.

Switch the book list over to `List<Book>` with an `item` and an `empty` snippet and confirm
nothing changed, by hand and with `test`.

Add `transition:` to the rendered items. Have the learner empty the list, add one book,
then add a second, and say which one animated. If only the second did, ask which block the
item belongs to and which block was created when the first book arrived. Let them choose a
fix or keep the behaviour, and explain the choice.

Run `test`. With a transition in place, `App` tests that add or remove books fail with
`element.animate is not a function`; recognise it by that message. Have the learner stub
`animate` in a setup file, then fix any removal assertion that no longer waits.

Ship it: `npm run build`, then open `dist/index.html` directly in the browser. The blank
page is expected; have the learner open the console and `dist/index.html` and find the
absolute `/assets/...` path themselves. Then `npm run preview`, open the URL it prints, and
go through add, toggle, filter, remove and reload against the built app.

## Completion conditions

- `check` passes with 0 errors and 0 warnings.
- `test` passes, with the transition in place and no test deleted or weakened.
- `build` passes.
- `in-browser`: in the dev server, the book list renders through `List<Book>`, the empty
  state shows when the list is empty, and adding and removing books animate. Under `npm run
  preview`, the built app behaves like the dev one: add, toggle, filter, remove, and a reload
  that restores the list.
- Read from the code: `List` is generic, types `item` as `Snippet<[T]>` and `empty` as an
  optional `Snippet`, guards `empty`, keys its `{#each}` by a stable key, and does not
  import the store or `Book`; no slot syntax anywhere.
- The learner can explain why `Snippet<T>` is wrong; why the first book added to an empty
  list would not animate if the `{#each}` sat inside a switching `{#if}` (local transitions,
  the parent block); and why `dist/index.html` opened from disk is blank and what `preview`
  provides.

## On completion, persist

Record in the instance's `STATE.md` that the course's app is complete: `List` exists with
its generic constraint or key prop, which transition is used and whether it is local or
`|global` and why, how the tests stub `element.animate`, and that `build` and `preview`
were verified. Note in `DESIGN.md` the learner's choice for keying `List` and for the
transition's scope, since anyone extending the app after the course will meet both.

## Optional deeper paths

`animate:flip` on keyed `{#each}` items, so the remaining books slide into place when one is
removed instead of jumping.

`in:` and `out:` as separate directives, and custom transition functions returning `css` or
`tick`.

`base: './'` in `vite.config.ts` makes asset paths relative. Try it and open the file from
disk again: whether the page now works depends on the browser's rules for module scripts
over `file://`, which is another reason `preview` is the honest check.

Snippet props in tests: rendering `List` on its own in a test, with snippets built by
`createRawSnippet` from `svelte`.

Bundle size: read the sizes `vite build` prints, and see what the Svelte runtime costs.
