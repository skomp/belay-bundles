---
id: 02-lists-and-conditionals
title: Lists and conditionals
design_refs: [book-model, runes-only, state-ownership]
validators: [check, in-browser]
---

## Purpose

Turn one book into a reading list: added books appear in a keyed list, can be marked read and removed, and an empty list says so.

After `01-state-and-events` the "Add" button replaces the one book on the page. A reading
list needs many books, each one marked read or not and each one removable, which means an
array in state, a block that repeats markup for each element, and a block that shows
something else when there is nothing to repeat. This lesson ends chapter 1 with a working
reading list in a single component.

## Prerequisites

`00-first-component` and `01-state-and-events` are complete. `src/App.svelte` has a title
input and an author input bound with `bind:value` to `$state`, an "Add" button with an
`onclick` handler that shows the typed book and clears the inputs, and `npm run check` reports
0 errors and 0 warnings.

## Learning objectives

- Hold the list as a typed `$state` array of `Book`, exactly as `#book-model` defines it
- Explain deep reactivity: why `books.push(...)` and `book.read = true` update the page
  without reassigning anything
- Say what a `$state` proxy is, why logging one looks strange, and use `$state.snapshot` to
  get a plain copy
- Render the list with a keyed `{#each}`, and explain from what they saw what goes wrong
  without the key
- Show an empty-state message with `{#if}` / `{:else}`
- Style a read book with a `class:` directive

## Theory

### The book model

From this lesson on, a book has the shape `#book-model` fixes for the whole course:

```ts
interface Book {
  id: string;      // crypto.randomUUID()
  title: string;
  author: string;
  read: boolean;
}
```

Later lessons key, toggle, test and persist by exactly these fields, so the learner writes
this interface as it is: no extra field, no renamed one. `id` comes from
`crypto.randomUUID()`, which every current browser provides, when the book is added. It is
the one thing that tells two books apart: two books can share a title.

### Deep reactivity, and why `push` is enough

```ts
let books = $state<Book[]>([]);
```

The type argument matters: `$state([])` alone infers `never[]`, and `check` then refuses
every `push`.

When `$state` is given an array or a plain object, it does not just track the variable. It
wraps the value in a **proxy**, a JavaScript object that stands in for the real array and
sees every read and write made through it. So all of these update the page:

```ts
books.push(newBook);          // a new element
books[0].read = true;         // a property of an element
books.splice(index, 1);       // a removal
books = books.filter(keep);   // a reassignment, also fine
```

This is **deep reactivity**: changes anywhere inside the structure are tracked, including
through array methods. Svelte 4 did not work this way. There, only an assignment to the
variable itself was noticed, so `push` changed the array without updating the page, and
tutorials taught `books = [...books, newBook]` or the odd-looking `books = books` after a
mutation. In Svelte 5 that advice is out of date: reassigning still works, but it is never
needed to make a change show up. A learner who reassigns "because the tutorial said so" has
brought a Svelte 4 rule into a Svelte 5 app (`#runes-only`).

### The proxy, and `$state.snapshot`

Because `books` is a proxy, logging it does not look like logging an array. In development,
`console.log(books)` prints a `Proxy` object (in Chrome, `Proxy(Array)` with `[[Handler]]` and
`[[Target]]` inside). Svelte's development build also adds two lines of its own: a warning,

```
[svelte] console_log_state
Your `console.log` contained `$state` proxies. Consider using `$inspect(...)` or `$state.snapshot(...)` instead
```

followed by a `[snapshot]` line with the plain values. Learners who expect an array are
usually confused by the first line and miss the other two.

`$state.snapshot(books)` returns a plain, non-reactive copy of the current value: real arrays
and objects with no proxy in them. Use it when something outside Svelte needs the data and
not the proxy: logging, handing it to a library, or comparing values in a test.
`$inspect(books)` is the development-only alternative that logs again on every change.

### `{#each}`, and why it is keyed

`{#each}` repeats a block of markup for every element of an array:

```svelte
{#each items as item (item.id)}
  <li>{item.label}</li>
{/each}
```

The part in parentheses is the **key**. Without it, Svelte matches rows to elements **by
position**: the first DOM row belongs to whatever is at index 0, the second to index 1. Remove
the element at index 0 and Svelte does not remove the first row. It updates every row to show
the element now at its index, and removes the **last** row. Whatever Svelte controls in a
row, such as text and bound values, is rewritten and looks right. Anything else that lives in
the DOM row and not in the data stays where it was, so it now appears to belong to the next
book.

This was measured on this course's toolchain (Svelte 5.59) with three books and a checkbox per
row. Tick the first book, then remove it:

| Checkbox | Unkeyed `{#each}` after the removal | Keyed `(book.id)` |
|---|---|---|
| `bind:checked={book.read}` | correct | correct |
| unbound `<input type="checkbox">` | **the second book now shows as ticked** | correct |

With a key, each row is tied to one book's `id`: removing a book removes **its** row, and a
row's DOM state goes with it. The key must be unique and stable, which is why it is the `id`
and never the title (two books can share one; a duplicate key is a runtime error,
`each_key_duplicate`) or the index (which is what "unkeyed" already means, so it adds
nothing). `#book-model` fixes the key as `book.id` for the rest of the course. With the
checkbox bound, the unkeyed bug is hidden today, not gone: as soon as a row holds something
that is not in `Book` (a component's own state in `03-components-and-props`, a transition in
`08-polish-and-ship`), the wrong row gets it.

### `{#if}` and `{:else}`

```svelte
{#if items.length === 0}
  <p>Nothing here yet.</p>
{:else}
  <ul>...</ul>
{/if}
```

The condition is any TypeScript expression; `{:else if ...}` chains more branches. An
`{#each}` block can also take its own `{:else}` branch, shown when the array is empty. Either
form is acceptable for the empty state.

### `class:` for a conditional class

```svelte
<li class:done={item.done}>...</li>
```

`class:name={condition}` adds the class `name` while the condition is true and removes it
when it is false. When the class and the variable share a name, `class:read` alone is
shorthand for `class:read={read}`. The rule for `.read` goes in the component's `<style>` and
is scoped like any other (`00-first-component`). Since Svelte 5.16 the `class` attribute
itself also accepts an object (`class={{ read: book.read }}`) and the docs now prefer that
form; this lesson uses `class:` because the course asks for it, and either one is modern
Svelte, not Svelte 4.

## Concepts to teach

The `Book` interface, written exactly as `#book-model` states it; `crypto.randomUUID()` for
`id`. `$state` on an array: the type argument, and `never[]` without it. Deep reactivity:
`push`, `splice`, and property assignment all update the page; reassignment works but is not
required; the Svelte 4 "reassign to update" rule and why it is obsolete. The `$state` proxy,
what logging it prints in development, the `console_log_state` warning, `$state.snapshot` and
`$inspect`. `{#each}`, matching by position versus by key, what an unkeyed list does on
removal and why a bound checkbox hides it; unique, stable keys (`id`, not title or index) and
`each_key_duplicate`. `{#if}` / `{:else}` and `{#each}`'s own `{:else}`. `bind:checked` for
the read toggle. `class:` and its shorthand, scoped styles for the class, and the newer
object form of `class`. The list lives in `App.svelte` (`#state-ownership`).

## Constraints

- The list is `let books = $state<Book[]>(...)` (or an equivalent annotation) in
  `src/App.svelte`. `#state-ownership`: no new component, no `.svelte.ts` module, no store.
  Splitting the file is `03-components-and-props`; shared state is `07-shared-state`.
- `Book` is exactly `#book-model`'s interface. No added or renamed field; `id` comes from
  `crypto.randomUUID()`.
- "Add" now appends a new book to the list and clears the inputs. The single "shown book"
  state from `01-state-and-events` is gone.
- The `{#each}` that renders the list is keyed by `book.id`.
- Each row shows title and author, has a checkbox that marks the book read (bound to
  `book.read`), and a remove button that removes that book by `id`.
- A read book is styled with a `class:` directive. The look is the learner's choice
  (the course leaves visual design open); the tutor checks only that it is visibly different.
- An empty-state message shows when the list is empty, and only then.
- No `$state.snapshot` or `console.log` left in the finished code unless it does a job.
- No Svelte 4 syntax: no `books = books`, no `on:` (`#runes-only`).

## Suggested progression

1. Write the `Book` interface from `#book-model`, and change the state to a typed array. If
   the learner writes `$state([])` without a type, let `check` show them the `never[]` error
   at the first `push`; it is quick and it sticks.
2. "Add" pushes a new book with a fresh `id`. Before they run it, ask whether `push` will
   update the page. **This is where the reassignment belief shows up:** a learner who has read
   a Svelte 4 tutorial, or asked an assistant, may write `books = [...books, book]` or add
   `books = books` after the push, or predict that `push` alone will not work. Recognise it in
   the code or in the prediction. Have them try `push` alone and watch it work, then teach
   deep reactivity and name the old rule as Svelte 4.
3. Render the list with `{#each}`, **unkeyed for now** (most learners write it that way first;
   if they key it straight away, ask them to take the key out for the next two steps).
4. Add a remove button per row and a checkbox bound with `bind:checked={book.read}`. Add three
   books, tick the first, remove it. It looks right. Ask why it looks right without a key.
5. **The unkeyed failure, made visible:** have the learner temporarily remove the binding from
   the checkbox (a bare `<input type="checkbox">`), add three books, tick the first and remove
   it. The tick now sits on the book that moved up into its place. Recognise it when the
   learner reports that "the wrong book is checked" or that removal "unchecked the wrong one".
   Then teach keyed `{#each}`: they add `(book.id)`, repeat the experiment, and the tick leaves
   with its row. Then they restore the binding and keep the key. Make sure they can say why the
   bound version hid the bug and why the key stays anyway.
6. Ask them to log the list from inside the "Add" handler to check what is in it. **The proxy
   confusion arrives here:** `Proxy(Array)`, a `console_log_state` warning and a `[snapshot]`
   line. Recognise it when the learner asks what `Proxy` or `[[Target]]` is, or says the array
   "looks wrong". Teach the proxy and `$state.snapshot`, have them log the snapshot, and then
   remove the logging.
7. The empty state with `{#if}` / `{:else}` (or `{#each}`'s `{:else}`). Remove every book and
   watch it appear.
8. `class:` for read books, with the style rule in `App.svelte`'s `<style>`. Toggle a book and
   watch its row change.
9. `check`, then the whole flow in the browser once more: add, toggle, remove the middle book,
   remove the rest.

## Completion conditions

- `check` passes and its summary line reads `svelte-check found 0 errors and 0 warnings`
  (`npm run check` exits 0 on warnings, so read the line).
- `src/App.svelte` (read the file) has a `Book` interface identical in fields and types to
  `#book-model`, the list as a typed `$state` array, `id`s from `crypto.randomUUID()`, an
  `{#each}` keyed by `book.id`, a checkbox bound to `book.read`, a `class:` directive tied to
  `book.read`, and an `{#if}`/`{:else}` or `{#each}`/`{:else}` empty state. No other component
  or module holds the list.
- `in-browser`: the learner shows or describes adding at least three books and seeing each
  appear; marking one read and seeing its row styled differently; removing the **middle** book
  and seeing exactly that book disappear, with the others' read states unchanged; removing the
  rest and seeing the empty-state message.
- The learner can explain, from the unbound-checkbox experiment, what an unkeyed `{#each}` does
  on removal, why the bound checkbox hid it, and why the key is `id`.
- The learner can say why `push` updates the page in Svelte 5 when Svelte 4 tutorials say to
  reassign.
- The learner can say what `console.log` showed for the list and what `$state.snapshot`
  returns instead.

## On completion, persist

In `STATE.md`: chapter 1 is complete; the reading list works in one component, keyed by
`book.id`, with a read toggle, removal, a `class:` style for read books and an empty state.
Record how the learner removes a book (`splice` by index found from `id`, or reassignment with
`filter`), and what "Add" does with an empty title, since `03-components-and-props` moves the
form into its own component and lesson `05-testing-components` tests it. In `DESIGN.md`,
append that `Book` is now in the code exactly as `#book-model` states, and where the interface
is declared (in `App.svelte`'s script, or a `.ts` file such as `src/lib/types.ts`), because
`03-components-and-props` needs to import it from more than one component.

## Optional deeper paths

- `$state.raw`: state that is not proxied and can only be reassigned, never mutated. When a
  large array is replaced wholesale and never edited in place, it is cheaper. Contrast with
  what this lesson's `push` and `book.read = true` rely on.
- Destructuring a proxy (`const { title } = book`) copies the value at that moment; the
  local is not reactive. Lesson `07-shared-state` meets this properly.
- `{#each books as book, i (book.id)}`: the index is still available in a keyed block, for
  display (`1.`, `2.`) but never as the key.
- Svelte's `animate:flip` directive, which only works in a keyed `{#each}` and makes the
  key's effect visible as motion.
- Open the Svelte playground and compare the generated code for a keyed and an unkeyed
  `{#each}`.
