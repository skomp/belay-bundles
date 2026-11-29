---
id: 06-effects-and-persistence
title: Effects and persistence
design_refs: [persistence-format, book-model, state-ownership]
validators: [check, check-config, test, in-browser]
---

## Purpose

Make the reading list survive a reload, by writing it to `localStorage` from an `$effect` and reading it back through a real runtime check.

Every reload so far has thrown the list away. Saving it is the first thing in this course
that is not a function of state: it is a side effect, something the app does to the world
outside itself. Svelte has exactly one rune for that, `$effect`, and it is the rune most
often misused. This lesson uses it once, for the one job it exists for, and spends as much
time on where it does not belong. It also meets the first value in the app that the
compiler cannot vouch for: whatever is sitting in `localStorage` when the page loads.

## Prerequisites

`00-first-component` to `05-testing-components` are complete. The list lives in
`App.svelte` as `$state` and travels down as props, with changes coming back through
callback props (`#state-ownership`). Filters and counts are `$derived` from that list.
`check` passes with 0 errors and 0 warnings, and `test` passes with the `BookItem` and `App`
tests from `05-testing-components`.

## Learning objectives

- Say what `$effect` is for (synchronising state to something outside Svelte) and when it
  runs: after the DOM has updated, and again whenever state it read during its last run
  changes
- Tell an effect from a derivation, and rewrite an effect that computes state as `$derived`
- Explain why an effect that writes state it reads loops, and read the
  `effect_update_depth_exceeded` error
- Treat the stored value as untrusted input: parse it, check its shape at runtime with a
  type guard, and fall back to an empty list on anything else
- Explain why `JSON.parse(raw) as Book[]` is not a check, in terms of what TypeScript
  erases at compile time
- Unit-test the loading function with corrupt and wrongly shaped inputs, and keep the
  component tests independent of each other now that they share `localStorage`

## Theory

### State, derived state, and the rest

Since `01-state-and-events` every value has been one of two things. `$state` is a source:
something the user or the program changes. `$derived` is a consequence: a value computed
from sources, recomputed when they change, never assigned. Between them they describe
everything the page shows.

Saving the list is neither. Nothing on the page depends on it; it changes the world outside
the component. That is a **side effect**, and `$effect` is the rune for it:

```ts
$effect(() => {
  document.title = `${unreadCount} unread`;
});
```

The function runs once after the component is mounted and the DOM is up to date. While it
runs, Svelte records every piece of reactive state it reads, exactly as it does for
`$derived`. When any of that state changes, the effect runs again, after the DOM has updated
again. Dependencies are whatever was read **synchronously** during the last run; a value
read only inside an `await` continuation or a `setTimeout` callback is not tracked.

One consequence matters for this lesson: `JSON.stringify(books)` walks every element and
every field of the `$state` proxy, so an effect that stringifies the list depends on all of
it. Toggling one book's `read` re-runs it, without you listing anything.

### When not to use `$effect`

The Svelte documentation calls `$effect` an escape hatch, and it means it. The common
misuse is to compute a value with it:

```ts
let unread = $state<Book[]>([]);
$effect(() => { unread = books.filter((b) => !b.read); });   // do not
```

This works on the first screen and is wrong in kind. `unread` is a second source of truth
that is only correct after the effect has run; it updates one tick late; and nothing stops
other code from assigning it. It is the same drift `04-derived-state` removed, wearing
different clothes. If a value can be written as an expression of other state, it is
`$derived`. An effect is for things that are **not** values in your app: storage, the
document title, a third-party widget, a timer. No tool catches this misuse - `check` and
the tests are both silent - so the tutor reads for it.

### An effect that writes what it reads

An effect that assigns state it also read schedules itself again by its own write:

```ts
$effect(() => { saves = saves + 1; });
```

Svelte stops the cycle and throws `effect_update_depth_exceeded` - "Maximum update depth
exceeded. This typically indicates that an effect reads and writes the same piece of state"
(measured, svelte 5.59). The page stops updating and the error is in the browser console,
not in `check`. The usual way to get here in this lesson is to "remember when we last
saved" or "normalise the list" inside the saving effect. The fix is never a guard flag: it
is to notice that the written value is either derived (make it `$derived`) or not needed.

### Writing: `localStorage` stores strings

`localStorage.setItem(key, value)` takes a string. TypeScript's DOM types say so, so
`localStorage.setItem('reading-list:v1', books)` is a `check` error: `Argument of type
'Book[]' is not assignable to parameter of type 'string'` (measured). The learner who
silences it with `String(books)` or a template literal stores `[object Object],[object
Object]` instead - which is exactly the kind of corrupt value the reading side must
survive. `JSON.stringify` is the serialiser; the stored value is a JSON array of `Book`
under the key `reading-list:v1` (`#persistence-format`).

### Reading: the stored value is untrusted

`JSON.parse` returns `any`. That is TypeScript being honest: the compiler has no idea what
is in the user's browser. The tempting line

```ts
const books = JSON.parse(raw) as Book[];
```

is not a check. `as` is erased at compile time; at runtime it does nothing at all. It tells
the type checker to stop asking, and the first time the value is something else - a list
saved by an older version of the app, a value edited by hand in DevTools, `[object
Object]` from a bad write, a `null` - the app crashes somewhere far from the cause, usually
in a `.filter` or a `.title.toLowerCase()` deep in a component.

The value has to be checked at runtime, field by field. TypeScript's shape for a check that
also narrows is a **type guard**, a function whose return type is a type predicate:

```ts
function isWidget(x: unknown): x is Widget { /* runtime checks, return boolean */ }
```

Inside the guard, `x` is `unknown`, so the compiler makes you prove each property before
you may read it: that it is an object and not `null`, that each field exists and has the
right `typeof`. After `if (isWidget(x))`, `x` is a `Widget` and the compiler knows it. A
guard is only as good as its body - `return true` type-checks - so it needs tests of its
own.

`#persistence-format` fixes the policy: a missing value, a value that does not parse, or a
value that is not an array of well-formed `Book`s gives an **empty list, never a crash**.
`JSON.parse` throws on malformed input, so the parse itself belongs inside a `try`. Reading
belongs in a plain function - raw string (or `null`) in, `Book[]` out - so it can be
unit-tested without a component.

### Where it runs

This app is a client-only Vite SPA: there is no server rendering, so `localStorage` exists
when `App.svelte`'s script runs and the initial list can be read straight into the
`$state` initialiser. (In SvelteKit that would not be true; it is not in this course.)

### Tests now share a disk

jsdom gives each test file a working `localStorage`, and it persists between the tests in
that file. Once `App` saves, an `App` test that adds a book leaves it behind for the next
test. Tests that passed in `05-testing-components` can start failing depending on their
order. Each test must start from a known storage state.

## Concepts to teach

`$effect` as the escape hatch for side effects; when it runs (after mount and DOM update,
re-run on change of state read synchronously in its last run). Deep dependency tracking
through `JSON.stringify` on a `$state` proxy. Effect versus derived: an effect that
computes state is a bug even when it renders correctly. The read-and-write loop and
`effect_update_depth_exceeded`. `localStorage` as a string store; `JSON.stringify` and
`JSON.parse`; parse throws. The stored value as untrusted input (`#persistence-format`);
`as` as an erased assertion, not a check; type guards with `x is Book` predicates over
`unknown`. The fallback policy (empty list, never a crash) and why the whole value is
discarded rather than repaired. Keeping the key and shape fixed (`reading-list:v1`,
`#book-model`). Test isolation when tests share storage.

## Constraints

- The list stays in `App.svelte` (`#state-ownership`). Do not move it into a module or a
  store; that is `07-shared-state`'s problem.
- Exactly one `$effect` for persistence, and no `$effect` anywhere that assigns state the
  app displays or derives from. Filters and counts stay `$derived`.
- The key is `reading-list:v1` and the value is a JSON array of `Book` with exactly the
  fields in `#book-model`. No extra fields, no wrapper object.
- Reading goes through a runtime check. No `as Book[]`, no `as any`, no non-null `!` on the
  parsed value. A type guard (`(x: unknown) => x is Book`) is the expected shape.
- Missing, unparseable and wrongly shaped values all give an empty list. Nothing thrown
  from loading reaches the component.
- `check` passes with 0 errors and 0 warnings.

## Suggested progression

Start from the problem: add two books, reload, watch them vanish. Ask where the list would
have to go to survive, and what kind of thing writing it there is - not a value the page
shows, so neither `$state` nor `$derived`.

Write the saving `$effect` in `App.svelte`. Expect the learner to try `setItem` with the
array first: `check` reports `Book[]` is not assignable to `string`. Recognise it by that
message; if they reach for `String(...)`, let them, open DevTools' Application tab and
look at what was stored, then fix it with `JSON.stringify`. Confirm in DevTools that adding,
toggling and removing each rewrite the value, and ask why a toggle re-runs the effect when
the effect never mentions `read`.

Now read it back. Let the learner write the obvious version - `JSON.parse(...) as Book[]`  - 
if that is where they go. Then corrupt the value by hand in DevTools (`not json`, `{}`,
`[1,2]`, `[{"title":5}]`, `[object Object]`) and reload. `not json` and `[object Object]`
make `JSON.parse` throw a `SyntaxError`; the others parse "successfully" and then misbehave
or crash later, when a component reads a field or keys the `{#each}` by a missing `id`.
That later failure, far from the parse, is the lesson: point at the `as` and ask what it
did at runtime.

Have them write the reading side as a plain `.ts` function with a type guard for `Book`
and the fallback policy, and wire it into the `$state` initialiser in `App.svelte`. Then
unit-test it in a `.test.ts` file: `null`, malformed JSON, a non-array, an array with one
malformed element, and a valid list. A guard that passes everything should fail these
tests; if the learner's first guard is too loose, the tests are where they find out.

Run the whole suite. If an `App` test now depends on another one's leftovers, that is the
shared-storage problem; have them make each test start from cleared storage rather than
reorder the tests.

If the learner proposes any second effect - tracking a "last saved" time in state,
normalising or sorting the list in an effect, or keeping a filtered list in sync - let
them run it if it loops, read `effect_update_depth_exceeded` together, and replace it with
`$derived` or delete it. If it does not loop but computes state, say plainly that it is the
`04-derived-state` drift again and have them rewrite it; no validator will. If the learner
proposes no second effect, show them the `saves` effect from Theory and ask them to predict
what it will do. Have them add it for one reload, read `effect_update_depth_exceeded` in the
browser console, say why it loops, and delete it.

## Completion conditions

- `check` passes with 0 errors and 0 warnings.
- `test` passes, including unit tests of the loading function that cover at least: a
  missing value, malformed JSON, a non-array JSON value, an array containing a malformed
  book, and a valid list - the first four producing an empty list. The tests from
  `05-testing-components` still pass and do not depend on run order.
- `in-browser`: the learner adds books, toggles one, removes one, reloads, and the list is
  exactly as they left it. They then set `reading-list:v1` to a corrupt value in DevTools,
  reload, and the app starts with an empty list and no console error.
- Read from the code: the parsed value reaches the list only through a runtime check (no
  `as Book[]` or equivalent); there is one persistence `$effect`; no `$effect` assigns state;
  the key and shape match `#persistence-format`.
- The learner can say why `as Book[]` is not a check, and why the unread count is
  `$derived` and the save is `$effect`.
- The learner can say why an effect that writes state it reads loops.

## On completion, persist

Record in the instance's `STATE.md` that persistence is in place: the name and location of
the loading function and the type guard, where the saving `$effect` lives, and how the tests
reset `localStorage`. Note in `DESIGN.md` any choice the learner made beyond
`#persistence-format` - for example, whether a discarded stored value is logged as a
console warning, or overwritten at once - because `07-shared-state` moves this code and must keep the
behaviour. That one malformed element discards the whole list is fixed by
`#persistence-format`, not a learner choice.

## Optional deeper paths

`$effect` teardown: a function returned from the effect runs before the next run and on
unmount. Not needed for `localStorage`; essential for timers and event listeners on
`window`.

`$effect.pre` runs before the DOM updates, and `untrack` reads state without depending on
it. Both are real tools and both are usually a sign that a derivation is hiding somewhere.

The `storage` event: another tab writing the same key. Listening for it from an effect,
with teardown, keeps two tabs in step.

Schema libraries (Zod, Valibot) generate the type and the guard from one definition. Worth
knowing exist; writing the guard by hand once is what makes them legible.

Versioning: what a `reading-list:v2` and a one-way migration from `v1` would look like. The
course deliberately does not teach it (`#persistence-format`).
