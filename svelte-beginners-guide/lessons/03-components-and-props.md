---
id: 03-components-and-props
title: Components and props
design_refs: [book-model, state-ownership, runes-only]
validators: [check, in-browser]
---

## Purpose

Split an `App.svelte` that has grown too big to read into typed components that receive data as props and report back through callback props.

At the end of `02-lists-and-conditionals` one file holds the form, the list, every row's
markup and every handler. It works, and it is already hard to see where one concern ends
and the next begins. This lesson gives the form and the list row components of their own,
while the list itself stays exactly where it is.

## Prerequisites

`00-first-component`, `01-state-and-events` and `02-lists-and-conditionals` are complete.
`svelte.config.js` forces runes mode (`runes-forced` passed in `00-first-component`).
`App.svelte` holds the book list as `$state`, renders it with a `{#each}` keyed by
`book.id`, can add, toggle and remove a book, styles read books with `class:`, and shows an
empty-state message. `check` passes with 0 errors and 0 warnings.

## Learning objectives

- Extract a piece of markup and its logic into its own `.svelte` file and use it from a
  parent
- Type a component's props by annotating the destructuring of `$props()`, and explain why
  `$props<Props>()` is rejected
- Pass data down as props and send changes back up through callback props whose signatures
  carry domain values (an id, a title), not DOM events
- Say which component owns the list, and why a child must not mutate a prop the parent owns
  even though the mutation appears to work
- Read a TypeScript error that `svelte-check` reports on a component's usage site and trace
  it to the child's `Props` type
- Recognise `export let` and `createEventDispatcher` as Svelte 4 and write the runes form

## Theory

### A component is a file, and its props are its parameters

Every `.svelte` file is a component. Importing it gives you something you use like an
element, with a capitalised name:

```svelte
<script lang="ts">
  import BookItem from './lib/BookItem.svelte';
</script>
```

Anything a component needs from outside comes in through **props**. In runes mode a
component declares its props by destructuring the `$props()` rune, and TypeScript types
them the way it types any destructuring: with an annotation on the pattern.

```ts
type Props = { label: string; count?: number };
let { label, count = 0 }: Props = $props();
```

A default value in the pattern is the prop's fallback. An optional property in `Props`
(`count?:`) is what tells callers they may leave it out.

There is one shape that looks reasonable to a TypeScript developer and is wrong:
`let { label } = $props<Props>()`. `$props` is a compiler keyword, not a generic function,
and `svelte-check` says so: `Expected 0 type arguments, but got 1. (ts)` (measured). The
type goes on the destructuring, never in angle brackets after the rune.

The Svelte 4 form, `export let label: string;`, is the one most search results show. With
runes forced it is a compile error, ``Cannot use `export let` in runes mode``, whose
message goes on to say to use `$props()` instead (`legacy_export_invalid`, measured). That message is the tutor's cue
to name it as Svelte 4 (`#runes-only`).

### Data goes down, events come back up as functions

A child cannot reach into its parent's variables. When something happens in the child -
the checkbox was ticked, the form was submitted - it tells the parent by **calling a
function the parent passed in**. That function is just another prop: a **callback prop**.

```ts
type Props = { onAction: (id: string) => void };
```

The parent decides what the callback does; the child decides when to call it and with
what. Two consequences matter here:

- **The signature is part of the child's contract, and it should speak the domain.** A
  `BookItem` that calls `onToggle(book.id)` tells the parent which book; one that forwards
  the raw `Event` makes the parent dig through DOM objects to find out.
- **Svelte 4's `createEventDispatcher` and `on:something` on a component are gone.** A
  callback prop replaces both (`#runes-only`).

### A callback prop is not a DOM event

Svelte 5 spells DOM event handlers as attributes, `onclick` and `onchange`, and the
recommended name for a callback prop also starts with `on`. They look alike and are
entirely different things. A DOM event attribute on an *element* attaches a listener to a
real DOM node. A prop on a *component* is a value handed to the child's script; a component
has no DOM node of its own, so nothing fires it unless the child's code calls it.

Three mistakes come from mixing them up, and `svelte-check` reports all three once the
props are typed (all measured on a probe of this app):

- **The parent passes a DOM-event name to a component**, expecting a click anywhere in the
  row to fire it: `<BookItem ... onclick={...} />`. The child never declared it:
  `Object literal may only specify known properties, and '"onclick"' does not exist in
  type 'Props'. (ts)`.
- **The child names its callback after a DOM event and hands it straight to an element**,
  for example a prop `onchange: (id: string) => void` passed as `{onchange}` to the
  checkbox. The element calls it with an `Event`, not an id: `Type '(id: string) => void'
  is not assignable to type 'ChangeEventHandler<HTMLInputElement>'`.
- **The parent uses the Svelte 4 directive on a component**: `<BookItem on:toggle={...} />`.
  That gives `Argument of type '"toggle"' is not assignable to parameter of type 'never'.
  (ts)` - the component has no events to listen to.

The cure is the same each time: give the callback a name that says what happened in the
domain (`onToggle`, `onRemove`, `onAdd`, as `#state-ownership` names them), give it a
domain signature, and call it yourself from the element's own event handler.

### Who owns the list

`#state-ownership` fixes it: until `07-shared-state`, the list lives in `App.svelte`. The
children receive what they need as props and ask `App.svelte` to change the list through
callbacks. `App.svelte` is the only component that writes to the list.

The tempting shortcut breaks that rule without breaking anything visible. A `BookItem` that
receives `book` as a prop can write `book.read = !book.read` in its own checkbox handler,
and the row updates. It updates because the `book` it received is part of the parent's
deeply reactive `$state` proxy (`02-lists-and-conditionals`), so the child has just reached
into the parent's state and changed it from a place the parent cannot see. The Svelte docs
are blunt: "you should not mutate props unless they are bindable", and for a reactive proxy
"mutations will have an effect but you will see an `ownership_invalid_mutation` warning"
(svelte.dev/docs/svelte/$props, "Updating props"). For a plain object the same mutation does
nothing at all.

The important detail is **where** that warning appears. `svelte-check` is silent: it is a
**runtime** warning, printed in the browser's developer console in dev mode when the
mutation happens (measured):

```
[svelte] ownership_invalid_mutation
Mutating unbound props (`book`, at src/lib/BookItem.svelte:7:70) is strongly discouraged.
Consider using `bind:book={...}` in src/App.svelte (or using a callback) instead
```

The warning offers two ways out. In this course the answer is the callback: the parent owns
the list, the child asks. `bind:` on a component prop arrives in `04-derived-state` for a
case where the parent genuinely wants to share one value with a child, and the list is not
that case.

Props themselves may be *reassigned* locally (`book = other`) without touching the parent;
that is a different operation from mutating a property of the object the prop points to,
and neither is something these components need.

### Where shared types live

Both new components need `Book`. A type declared in `App.svelte`'s instance script is
private to that component, so the type moves to a plain `.ts` module under `src/lib/` that
every component imports with `import type`. The shape is
fixed by `#book-model`; moving it is not changing it.

## Concepts to teach

Components as files, imported and used with a capitalised tag. `$props()` and typing it by
annotating the destructuring; why `$props<Props>()` is rejected (a rune is not a generic
function). Prop fallbacks and optional props. Callback props as the way a child reports
upward, with domain signatures. The difference between a DOM event attribute on an element
and a prop on a component, and the three `svelte-check` errors that come from confusing
them. State ownership (`#state-ownership`): the parent owns the list, children never mutate
what they were given, and the `ownership_invalid_mutation` runtime warning that catches it
in the browser console but not in `check`. Shared types in a `.ts` module and `import type`.
Svelte 4 equivalents to recognise and translate: `export let` to `$props()`,
`createEventDispatcher` and `on:event` on a component to callback props (`#runes-only`).

## Constraints

- Create `src/lib/BookItem.svelte` (one row of the list) and `src/lib/BookForm.svelte` (the
  title and author inputs and the Add button). Further components are the learner's choice.
- The list stays in `App.svelte` as `$state`, and the `{#each}` keyed by `book.id` stays in
  `App.svelte` too (`#state-ownership`). No module-level store, no `.svelte.ts` file, no
  context. A learner who reaches for one is told it is `07-shared-state`'s subject and why
  it waits.
- Props are typed on the destructuring of `$props()`. No `export let`, no `$props<...>()`,
  no untyped props, no `any`.
- Children change nothing they were given. `BookItem` reports a toggle and a removal through
  callback props; `BookForm` reports a new book's title and author through a callback prop.
  Only `App.svelte` writes to the list.
- `BookForm` may own its own input state (`$state` for the two fields); that state is local
  and belongs to the form.
- `Book` keeps exactly the fields in `#book-model`. If it moves to a module, it moves
  unchanged.
- No `createEventDispatcher`, no `on:` directives (`#runes-only`).
- Behaviour is unchanged: adding, toggling, removing, the read style and the empty state all
  work as they did at the end of `02-lists-and-conditionals`.

## Suggested progression

Start by having the learner read `App.svelte` and mark the two pieces that are each about
one thing: the form, and the markup of one row. Ask what each piece reads and what it
changes; that list becomes each component's props.

Move `Book` into a module under `src/lib/` first, if it is not already in one, and have
`App.svelte` import it with `import type`. `check` must stay clean before anything else
moves.

Extract `BookItem` first: it has the most to say about ownership. Have the learner write
its `Props` type before the markup. If they write `$props<Props>()`, let `check` reject it
and have them read the message: zero type arguments expected. That is the point at which to
say that `$props` is a rune, not a function, and where the annotation goes instead. If they
reach for `export let`, name it as Svelte 4 and have them read the `legacy_export_invalid`
error.

When they wire the checkbox, watch for the shortcut. A learner who writes
`book.read = !book.read` inside `BookItem` will see the row update and believe they are
done. Do not stop them in advance. Have them open the browser's developer console, tick a
checkbox, and read what appears; `check` will not have said anything, and that contrast is
the lesson. Then have them replace the mutation with an `onToggle` callback that `App.svelte`
implements, and confirm the warning no longer appears. Removal goes the same way through
`onRemove`.

Watch the callback names. If the learner names a prop `onchange` or `onclick`, or passes
`onclick` to `<BookItem>` expecting it to fire, or writes `on:toggle` from a Svelte 4
example, `check` reports one of the three errors in Theory. Have them read it and say which
of the two things - element attribute or component prop - they were writing. The fix is a
domain name and a domain signature, called from the element's own handler. If none of these
errors has come up by the time `BookItem` is wired, have the learner pass `onclick={...}` to
`<BookItem>` once and ask them to predict what `check` will say, then let them run it. Have
them read the error at the usage site in `App.svelte`, say which part of `BookItem`'s
`Props` produced it, and remove the attribute again.

Extract `BookForm` second. It owns its two input fields; on submit it calls `onAdd` with the
title and author, and the decision of how to build a `Book` (including the id from
`crypto.randomUUID()`, `#book-model`) stays with the list's owner in `App.svelte`. Whether
the form clears its fields after a submit is the learner's decision; have them say where
that state lives either way.

Finish by having the learner read `App.svelte` again and compare it with where they
started: it should now read as "the list, the operations on it, and where its pieces go".

## Completion conditions

- `check` passes with 0 errors and 0 warnings.
- `src/lib/BookItem.svelte` and `src/lib/BookForm.svelte` exist, and `App.svelte` uses both.
  Read from the code: each declares a `Props` type (or an inline type) on the destructuring
  of `$props()`; there is no `export let`, no `$props<...>()`, no `any`, no `on:` directive
  and no `createEventDispatcher` anywhere under `src/`.
- Read from the code: the list is declared as `$state` in `App.svelte`, the keyed `{#each}`
  is in `App.svelte`, and no file other than `App.svelte` assigns to the list or to a
  property of a book. `BookItem` reports through callback props (for example `onToggle`,
  `onRemove`) taking a book id; `BookForm` reports through a callback prop (for example
  `onAdd`).
- `in-browser`: the learner shows or describes adding a book, toggling it read and back,
  and removing it, with the read style and the empty-state message behaving as before; and
  with the developer console open while they do it, no `ownership_invalid_mutation` warning
  (and no other Svelte warning) appears.
- The learner can explain why `$props<Props>()` is rejected and where the type goes instead.
- The learner can explain why `book.read = !book.read` in `BookItem` appears to work, why it
  is still wrong under `#state-ownership`, and why `check` did not catch it.
- The learner can say the difference between `onclick` on a `<button>` and `onToggle` on
  `<BookItem>`.
- The learner can trace a `check` error at a `<BookItem>` usage site to the `Props` type that
  produced it.

## On completion, persist

Record in the instance's `STATE.md` that `BookItem.svelte` and `BookForm.svelte` exist in
`src/lib/`, the exact names and signatures of their callback props, and the module `Book`
now lives in; `05-testing-components` writes tests against those props and
`07-shared-state` changes them. Note whether `BookForm` clears its fields after a submit. If
the learner met `ownership_invalid_mutation`, record that they did and that it was fixed with
a callback. Record in `DESIGN.md` any component the learner added beyond the two required.

## Optional deeper paths

`ComponentProps<typeof BookItem>` from `svelte`: the type of a component's props, derived
from the component itself. `05-testing-components` uses it to type test props; a learner who
is curious can try it in a `.ts` file now and hover the result.

Rest props: `let { book, ...rest }: Props = $props()` and spreading `{...rest}` onto an
element, which is the deliberate way to let a parent pass DOM attributes such as `class` or
`onclick` through a component to its root element. Type it with the element's attribute
types from `svelte/elements` (for example `HTMLAttributes<HTMLLIElement>`).

`$props.id()`: a per-instance id, useful for pairing a `<label for>` with an `<input id>`
inside a component that is used many times.

Why a fallback value is not made reactive: the docs' note that the fallback of a
non-bindable prop "is left untouched", and what that means for a child that mutates a prop
whose parent passed nothing.
