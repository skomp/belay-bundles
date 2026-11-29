---
id: 04-derived-state
title: Derived state
design_refs: [book-model, state-ownership]
validators: [check, in-browser]
---

## Purpose

Add All / Unread / Read filters and an "n of m read" count that are right after every change, by deriving them from the list instead of keeping them in sync by hand.

Filtering and counting look like new state. They are not: both are functions of the list
and the chosen filter, and the moment they are stored separately they can disagree with the
list they describe. This lesson also builds the first generic component, a `FilterBar`
whose bound value is typed by the `Filter` union, and finds out what it takes for that type
to actually catch a mistake.

## Prerequisites

`03-components-and-props` is complete. The list lives in `App.svelte` as `$state` and is
rendered through `src/lib/BookItem.svelte`; new books come from `src/lib/BookForm.svelte`;
children report through callback props and mutate nothing they receive. `Book` lives in a
`.ts` module under `src/lib/`. `check` passes with 0 errors and 0 warnings.

## Learning objectives

- Declare a value computed from state with `$derived`, and a value that needs statements
  with `$derived.by`
- Explain why a derived value is never assigned or synchronised by hand, and name the change
  that made a hand-synced copy go stale
- Read the `state_referenced_locally` warning and say what it is telling them
- Write a generic component with `generics="T extends string"` and a `$bindable` prop, and
  bind a parent's `$state` to it with `bind:value`
- Show that a `string`-typed filter component lets a misspelt filter value compile, and make
  the generic component reject one, explaining where TypeScript infers `T` from
- Explain why `bind:` on a prop that is not `$bindable` is rejected, and when `bind:` is the
  right tool and when a callback prop is

## Theory

### A value that depends on state is derived, not stored

Two new things appear on the page: the list as filtered by the current filter, and a count
of read books against the total. Neither is new information. Each is a function of state
that already exists - the list, and which filter is chosen. Svelte has a rune that says
exactly that:

```ts
let n = $state(1);
const doubled = $derived(n * 2);
```

`$derived` takes an expression. Svelte tracks which state the expression read, and
recomputes it when any of that state changes - including a deep change, such as one book's
`read` flipping inside the list's proxy. A derived value is read-only in spirit: you never
assign to it to "update" it, because there is nothing to update; it is always current.

When the computation needs statements (a `switch`, a few local variables, an early
return), use `$derived.by`, which takes a function:

```ts
const label = $derived.by(() => {
  if (n === 0) return 'none';
  return n === 1 ? 'one' : 'many';
});
```

Which one to use is a matter of shape, not of power. A filtered list over three possible
filters is a natural `$derived.by`; a count is a natural `$derived`.

### The instructive mistake: a second copy of the list

The instinct from imperative UI code is to keep the visible list in its own variable and
update it whenever something changes: after an add, after a removal, after the filter
changes. It works for every case the learner thought of. Then they toggle a book while the
"Unread" filter is showing, and the book stays on screen, ticked, under a heading that says
it lists unread books - because toggling was the one place nobody remembered to re-filter.
The count drifts the same way.

This is not a slip that care fixes. Every new operation on the list adds another place the
copy must be re-synchronised, and the failure is silent. The cure is structural: don't keep
the copy.

Sometimes the compiler notices part of it. A learner who initialises the copy from the list,
`let visible = $state(books.filter(...))`, in a component where `books` is reassigned
somewhere, gets a warning from `svelte-check` (measured):

```
This reference only captures the initial value of `books`. Did you mean to reference it
inside a derived instead?
https://svelte.dev/e/state_referenced_locally
```

That warning is a `check` failure in this course, and it says precisely what is wrong. But
it is not a safety net: in the same probe, when `books` was only mutated (`push`, `splice`)
and never reassigned, the identical declaration produced **no** warning, and a copy declared
empty and filled in by each handler never warns at all. The rule has to be the learner's,
not the compiler's: **if it can be computed from state, it is `$derived`, not `$state`.**

### A generic component

`FilterBar` shows a set of options and lets the user pick one. Nothing about that is
specific to filters, and a TypeScript developer will want its types to follow the options it
is given. A Svelte component declares type parameters with the `generics` attribute on its
script tag, and they are in scope for the props type:

```svelte
<script lang="ts" generics="T extends string">
  let { choices, picked }: { choices: readonly T[]; picked: T } = $props();
</script>
```

The attribute's contents are what you would write between `<` and `>` on a generic function,
constraints included. The parent never writes the type argument; it is inferred from the
props it passes.

### `$bindable` and `bind:` on a component

The parent owns the current filter as `$state`; `FilterBar` needs to read it and change it.
One option is a callback prop, as in `03-components-and-props`. The other is a two-way
binding: the parent writes `bind:value={filter}`, and an assignment to `value` inside the
child writes through to the parent's `filter`. That is the right tool here, because the
filter is one value that parent and child genuinely share, and the child's whole job is to
set it.

A child has to opt in. A prop is bindable only if the child declares it with the
`$bindable()` rune as its default:

```ts
let { picked = $bindable() }: { picked: string } = $props();
```

Binding to a prop that is not declared this way is a `check` error, with the fix in the
message (measured, on a probe whose child declared `book` without `$bindable`):

```
Cannot use 'bind:' with this property. It is declared as non-bindable inside the component.
To mark a property as bindable: 'let { book = $bindable() } = $props()'
```

The opt-in is the point: a component's author decides which of its props a parent may write
through. The list remains a callback-prop affair (`#state-ownership`); `bind:` is for the
filter only.

### What the generic buys, and the inference trap

`#book-model` fixes `type Filter = 'all' | 'unread' | 'read'`. The goal is that a misspelt
filter - `'unred'` in the options passed to `FilterBar` - is a `check` error. Three
versions, all measured on a probe of this app:

1. **`FilterBar` typed with `string`** (`options: readonly string[]; value: string`). The
   parent passes `options={['all', 'unred', 'read']}` and `bind:value={filter}`. `check`
   passes. The child can now write any string into the parent's `Filter`, and the misspelt
   button silently filters for a value nothing matches.
2. **`FilterBar` generic, `options: readonly T[]; value: T`.** Surprisingly, `check` *still*
   passes. `T` has two inference sites, the options array and the bound value, and
   TypeScript widens `T` to cover both candidates rather than rejecting one. The generic is
   there, and it is checking nothing.
3. **`FilterBar` generic with `options: readonly NoInfer<T>[]; value: T`.** `NoInfer`
   (TypeScript 5.4 and later; the scaffold has TypeScript 6.0) removes the options array as an
   inference site, so `T` comes only from the bound value: `Filter`. Now the same parent line
   fails `check`: `Type '"unred"' is not assignable to type 'Filter'. Did you mean
   '"unread"'? (ts)`. The correct options pass.

The learner is expected to reach version 3 by experiment, not to be handed it. Writing the
naive generic, misspelling an option on purpose, and watching `check` stay green is the
moment that teaches more about generic components than the syntax does: a type parameter
only protects you if it is inferred from the value you mean it to be inferred from.

(Declaring the options array in the parent as `readonly Filter[]` also catches the typo - in
the parent, by ordinary TypeScript. That is worth doing, but it is not the component's
doing, and the lesson's question is what the component's own signature guarantees for every
caller.)

## Concepts to teach

`$derived` for expressions and `$derived.by` for computations with statements; dependency
tracking, including deep changes inside a `$state` proxy. Deriving instead of
synchronising: why a second `$state` copy of the list drifts, and that the drift appears on
the operation nobody re-synced (here, a toggle under a filter). The `state_referenced_locally`
warning, what it means, and that its silence proves nothing. `Filter` from `#book-model` as
the type of the current filter, held as `$state` in `App.svelte` (`#state-ownership`).
Generic components with the `generics` attribute; `T extends string`; inference from props
and the two-inference-site trap; `NoInfer<T>`. `$bindable`, `bind:` on a component prop, the
error for binding a non-bindable prop, and when `bind:` is appropriate versus a callback
prop.

## Constraints

- The visible list and the read count are `$derived` (or `$derived.by`) values. No filtered
  list, visible list or count is held in `$state`, and nothing assigns to a derived value.
- The current filter is `$state` in `App.svelte`, typed `Filter` exactly as `#book-model`
  declares it. `Filter` lives in the same module as `Book`. No new field on `Book`; read
  status is `book.read`.
- `src/lib/FilterBar.svelte` is generic: `<script lang="ts" generics="T extends string">`,
  with a `$bindable` prop for the chosen value of type `T` and a prop for the options. It
  contains no mention of `Filter`, `Book` or the three filter names.
- `App.svelte` binds its filter with `bind:value` (or whatever the learner names the prop)
  to `FilterBar`, and a misspelt option in the options `App.svelte` passes is a `check`
  error because of `FilterBar`'s signature, not only because of a type annotation in
  `App.svelte`.
- The list itself still changes only through `App.svelte`'s operations and the callback
  props from `03-components-and-props`. `bind:` is used for the filter, not for the list or a
  book.
- No `$effect` in this lesson. A learner who reaches for one to keep the filtered list in
  step is told that this is the exact case `$derived` exists for; `$effect` is
  `06-effects-and-persistence`'s subject.
- The empty-state message still appears when there is nothing to show; whether "no books
  at all" and "no books match this filter" say different things is the learner's choice.

## Suggested progression

Start with the count. Ask the learner how they would show "n of m read", and let them write
it. A `$derived` here is short and usually right first time; have them add, toggle and
remove and watch it stay correct, and ask them what told Svelte to recompute it after a
toggle, which changed a property deep inside the list.

Then the filter, in `App.svelte` first with three plain buttons, before any component
exists. Add the `Filter` type to the `Book` module and hold the current filter as `$state`.
For the visible list, do not suggest `$derived` up front. Many learners will keep a second
`$state` array and update it in each handler. Let them. Then have them choose "Unread", add
two books, and tick one: it stays on screen. Ask them which handler forgot, and how many
handlers a fourth operation would add to the list of places that must remember. If they
initialised the copy from the list and `check` printed `state_referenced_locally`, read that
warning with them; if it did not, point out that the compiler was silent and the bug was
there anyway, then show them the warning on purpose. In a scratch component where `books` is
reassigned, have them declare `let visible = $state(books.filter(...))`, ask them to predict
what `check` will say, run it, read the warning and say what it is telling them, and delete
the scratch component. Then rewrite the copy as `$derived.by` and delete every line that kept
it in sync.

Then extract `FilterBar`. Have the learner write it with `string` first, use it from
`App.svelte` with `bind:value`, and confirm the filters work. If they write `bind:value`
before declaring the prop `$bindable`, `check` gives the non-bindable error with its fix;
have them read it rather than paste the fix. Now ask them to misspell one option in the array
`App.svelte` passes and run `check`: it passes. Ask what a filter component's types should
guarantee.

Have them make it generic with `generics="T extends string"`, and repeat the misspelling.
`check` still passes. Do not explain at once; ask where TypeScript gets `T` from in that
usage, and have them hover the component in their editor or reason it through. Guide them
to the fact that `T` is inferred from both the options and the bound value. If they do not
find a way to stop the options being an inference site, point them at `NoInfer` by name and
let them place it. When the misspelling fails `check` with the "Did you mean" message,
correct it and confirm `check` is clean again.

Finish with a pass through every operation under every filter: add, toggle and remove, under
All, Unread and Read, watching the list and the count.

## Completion conditions

- `check` passes with 0 errors and 0 warnings.
- Read from the code: `src/lib/FilterBar.svelte` declares `generics="T extends string"`, has
  a prop of type `T` declared with `$bindable()`, and does not mention `Filter`, `Book` or any
  filter name. `App.svelte` holds the filter as `$state` typed `Filter`, binds it to
  `FilterBar` with `bind:`, and computes the visible list and the read count with `$derived`
  or `$derived.by`. No visible list, filtered list or count is declared with `$state`, and
  nothing assigns to them. There is no `$effect`.
- Demonstrated: the learner misspells one of the options `App.svelte` passes to `FilterBar`,
  `check` reports an error on that line naming `Filter`, and the learner restores it. This
  must hold for `FilterBar`'s signature: it is not enough that a `readonly Filter[]`
  annotation in `App.svelte` catches it.
- `in-browser`: the learner shows or describes All, Unread and Read each showing the right
  books, and the "n of m read" count matching the list after an add, a toggle and a removal,
  including toggling a book while Unread is selected (it disappears from the view and the
  count changes).
- The learner can explain why a filtered list in `$state` drifts and which operation would
  expose it, and why `$derived` cannot drift.
- The learner can say what `state_referenced_locally` is telling them, and why its silence
  does not mean a `$state` copy of other state is safe.
- The learner can explain why the plain generic `FilterBar` accepted the misspelling, and what
  their fix changed about where `T` is inferred from.
- The learner can say why `bind:` needed `$bindable` in the child, and why the filter is
  bound while the list still uses callbacks.

## On completion, persist

Record in the instance's `STATE.md` that `Filter` now exists alongside `Book` and in which
module; that the current filter is `$state` in `App.svelte`; the names of the derived values
for the visible list and the count; and `FilterBar`'s exact prop names and its signature,
including whether it used `NoInfer` or another way to fix `T`'s inference site.
`05-testing-components` writes an `App` test that clicks a filter, and `08-polish-and-ship`
builds another generic component, so both depend on these names. Note whether the learner
hit the drift and `state_referenced_locally` themselves. Record in `DESIGN.md` the learner's
decision on the empty-state wording under a filter.

## Optional deeper paths

Since Svelte 5.25 a `$derived` declared with `let` (not `const`) can be temporarily
overridden by assignment, for example for optimistic UI (svelte.dev/docs/svelte/$derived), which is why "never assign to a derived" is this course's rule rather than
something the compiler always forbids. Not needed here, and worth knowing only so that a
learner who meets it in the docs is not confused.

Push-pull reactivity: a `$derived` is recomputed lazily, when it is next read after a
dependency changed, not eagerly on every change; and if the new value is identical to the old
one, things that depend on it are not updated. A learner can see this with a `console.log`
inside a `$derived.by`.

Other ways to fix `T`'s inference: constraining `T` from a second type parameter, or
deriving the options type from the value with a conditional type. Compare them with
`NoInfer` for readability at the call site.

`bind:value={() => filter, (v) => (filter = v)}`: function bindings (Svelte 5.9 and later),
which let a parent validate or transform a value on its way back through a binding.
