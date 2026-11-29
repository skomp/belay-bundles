---
id: 01-state-and-events
title: State and events
design_refs: [runes-only]
validators: [check, in-browser]
---

## Purpose

Make the page respond to the learner: typed input, a button, and a book on screen that changes when they act.

After `00-first-component` the page shows one book, but it is a constant: nothing the
learner does can change it. This lesson gives the component its first **state**, values
that change while the app runs, and the two ways the user changes them: an event handler
on a button, and an input bound to a value.

## Prerequisites

`00-first-component` is complete. The project is scaffolded in the workspace root,
`svelte.config.js` forces runes mode (`runes-forced` passes), `npm run dev` serves a page with
a heading and one hard-coded book from `src/App.svelte`, and `npm run check` reports 0 errors
and 0 warnings.

## Learning objectives

- Define **reactive** in their own words, and say how it differs from **responsive**
- Declare state with `$state`, and say what TypeScript infers for it and when to give it a
  type argument
- Explain why a plain `let` that is reassigned does not update the page in runes mode, and
  read the `non_reactive_update` warning that says so
- Handle a click with the `onclick` attribute, and recognise `on:click` as Svelte 4
- Bind an input to state with `bind:value`, and say which direction each change flows in
- Treat a `check` warning as a finding: the course's bar is 0 errors and 0 warnings

## Theory

### Reactive is not responsive

Two words that sound alike and mean unrelated things:

- **Reactive** means that when a value changes, everything that depends on it updates
  automatically. A spreadsheet is reactive: change cell A1, and every formula that reads A1
  recalculates without anyone asking. In Svelte, a piece of state and every part of the page
  that shows it work the same way: change the value, and the text on screen that reads it is
  updated for you.
- **Responsive** means a layout that adapts to the size of the screen. That is CSS (media
  queries and the like), and this course does not teach it.

This lesson is about the first word only. When the tutor or the docs say "reactive", read
"updates what depends on it", never "fits on a phone".

### `$state` declares a value Svelte watches

In runes mode, a variable is reactive only if you say so:

```svelte
<script lang="ts">
  let count = $state(0);
</script>

<button onclick={() => count++}>Clicked {count} times</button>
```

`$state` is a **rune**: it looks like a function call, but it is a keyword the compiler
recognises (there is nothing to import). The compiler turns `count` into a value it tracks:
reading `count` in the markup subscribes that bit of the page to it, and assigning to `count`
updates exactly that bit. You still read and assign `count` like an ordinary variable.

**Types.** `$state` is typed like an identity function over its initial value, so the usual
inference applies: `$state(0)` gives a `number`, `$state('')` a `string`, and assigning
a `number` to the string one is a `check` error. When the initial value does not say enough,
give a type argument or annotate the variable:

```ts
let status = $state<'idle' | 'saving'>('idle');
let note: string | null = $state(null);
```

Without one of those, `$state(null)` would type the variable as `null` forever.
(`$state<T>()` is a type argument on `$state`. That is allowed; `$props` is a different rune
with a different rule, which lesson `03-components-and-props` covers.)

### Why a plain `let` does not update the page

Write the same counter with a plain `let count = 0` and the button does nothing visible:
`count` goes up in memory, but nothing on the page was told to re-read it. Only `$state`
values are tracked.

`svelte-check` catches it:

```
Warn: `count` is updated, but is not declared with `$state(...)`. Changing its value will not correctly trigger updates
https://svelte.dev/e/non_reactive_update
```

This is why `00-first-component` forced runes mode. In legacy mode (Svelte 4 behaviour) a
plain `let` **is** reactive, and in a component with no rune in it the same code would have
worked and the warning would never have appeared. Old tutorials rely on that; this project
does not allow it (`#runes-only`).

The fix is never to silence the warning. A value that changes and is shown is state: declare
it with `$state`. A value that never changes after the component starts can stay a plain
`const` or `let`.

### Events are attributes

An event handler in Svelte 5 is an ordinary attribute whose name is `on` plus the event
name, and whose value is a function:

```svelte
<button onclick={addBook}>Add</button>
<button onclick={() => (count = 0)}>Reset</button>
```

Pass the function itself, or an arrow function that calls it. Writing `onclick={addBook()}`
calls `addBook` once, while the page renders, and hands its return value to `onclick`.

Most search results and many AI answers show Svelte 4's directive form instead,
`on:click={handler}`, often with modifiers such as `on:click|preventDefault`. In this
project's runes mode it is reported, in two different ways depending on what else is in the
component:

- **On its own**, `on:click` is a **warning**: ``Using `on:click` to listen to the click event is deprecated. Use the event attribute `onclick` instead`` (`event_directive_deprecated`).
  The app still works, which is what makes the warning easy to ignore, and under this
  course's zero-warning rule it is a `check` failure.
- **In a component that also uses an event attribute** such as `onclick`, it is an
  **error**: `Mixing old (on:click) and new syntaxes for event handling is not allowed. Use only the onclick syntax`
  (`mixed_event_handler_syntaxes`). Pasting one Svelte 4 snippet into a Svelte 5 component
  usually produces this one.

Either way the fix is the same: write `onclick`. Modifiers do not exist for event
attributes; where Svelte 4 wrote `|preventDefault`, call `event.preventDefault()` inside the
handler.

### `bind:value` keeps an input and a state in step

An input shows a value, and the user changes it. You could wire both directions by hand,
`value={title}` for state to input and an `oninput` handler for input to state, but Svelte
has a directive for the pair:

```svelte
<input bind:value={title} />
```

Now the flow runs both ways: typing updates `title`, and assigning `title = ''` in code
clears the box. The bound variable must be `$state`; binding a plain `let` produces the same
`non_reactive_update` warning as above. `bind:` is a directive that Svelte 5 keeps; it is not
Svelte 4 syntax, unlike `on:`.

### Reading `check` output

`npm run check` ends with a summary line such as
`svelte-check found 0 errors and 1 warning in 1 file`. It **exits 0 when there are only
warnings**, so a green exit code is not enough. From this lesson on, the bar is the summary
line saying 0 errors and 0 warnings. A warning names a real problem: both failures in this
lesson arrive as warnings.

## Concepts to teach

Reactive versus responsive, with the spreadsheet picture. Runes as compiler keywords.
`$state` for values that change and are shown; reads subscribe, assignments update. Type
inference for `$state`, and `$state<T>(...)` or an annotation when the initial value is too
narrow. The plain-`let` failure in runes mode and the `non_reactive_update` warning, and why
legacy mode would have hidden it. Event attributes (`onclick`); passing a function rather
than calling one. `on:click` as Svelte 4: a deprecation warning alone, a
`mixed_event_handler_syntaxes` error beside `onclick`; no event modifiers. `bind:value` as
two-way binding, and that the bound value must be `$state`. Reading `check`'s summary line
rather than its exit code (`#runes-only`).

## Constraints

- All state lives in `src/App.svelte`. No other component, no `.svelte.ts` module, no store.
- A title input and an author input, each bound with `bind:value` to its own `$state`
  string.
- An "Add" button with an `onclick` handler. Pressing it makes the typed title and author
  the book shown on the page (replacing the hard-coded one from `00-first-component`), and
  clears both inputs.
- The shown book is `$state` too, since it changes. The learner decides its shape (two
  strings or one object). Do **not** introduce the `Book` interface, an `id`, or a list:
  those are `02-lists-and-conditionals`.
- Every value that changes and is shown is `$state`; nothing that changes is a plain `let`.
- No `on:` directives, no event modifiers, no `$:` and no `export let` (`#runes-only`).
- What the button does with an empty title is the learner's call for now; lesson
  `02-lists-and-conditionals` revisits it.

## Suggested progression

1. Ask the learner what they think "reactive" means before teaching it. If the answer is
   about screen sizes or layout, that is the responsive confusion: settle the two words now,
   with the spreadsheet picture, before any code.
2. A warm-up the learner writes and then throws away: a click counter in `App.svelte`.
   Ask them to write it with a plain `let count = 0` first, as they would in TypeScript.
   **This is the first expected failure:** the number on the button never changes. Let them
   click it, see nothing, and then run `check` and read the `non_reactive_update` warning
   themselves. Recognise it when the learner says the button "does nothing", asks whether the
   handler is wired, or adds a `console.log` that shows the value going up while the page does
   not. Then teach `$state`, and they fix it with one change.
3. Ask how they would have seen this in a component with no rune and without the setting
   from `00-first-component`. The answer (it would have worked, silently) is the reason for
   `runes-forced`.
4. Types: have them hover or reason about the type of `$state(0)`, and give one state a
   union type with a type argument. Then delete the counter.
5. The form: two inputs with `bind:value`, and a line under them that shows what is being
   typed as it is typed. This line is the visible proof of reactivity: nothing but the binding
   updates it.
6. The "Add" button. **The second expected failure tends to arrive here**, from outside the
   course: a learner who searches "svelte button click" or asks an assistant often comes back
   with `on:click`, or `on:click|preventDefault` on a form. If they write it next to an
   existing `onclick`, `check` reports the `mixed_event_handler_syntaxes` error; on its own it
   is the `event_directive_deprecated` warning and the button still works. Recognise either
   message, or any `on:` in their code, and name it as Svelte 4; the learner rewrites it as
   `onclick`. If the learner does not bring it in, show them the Svelte 4 form and ask them
   to predict what `check` will say about it, then let them try it.
7. Pressing "Add" shows the new book and clears the inputs. If the inputs do not clear, ask
   which direction of `bind:value` that needs.
8. Run `check` and read the summary line: 0 errors and 0 warnings.

## Completion conditions

- `check` passes and its summary line reads `svelte-check found 0 errors and 0 warnings`
  (`npm run check` exits 0 on warnings, so read the line).
- `src/App.svelte` declares the two input values and the shown book with `$state`, binds
  both inputs with `bind:value`, and handles the button with `onclick`; it contains no `on:`
  directive (read the file).
- `in-browser`: the learner shows or describes typing a title and an author, seeing the typed
  text echoed live, pressing "Add", and seeing the page's book change to what they typed with
  both inputs cleared.
- The learner can define "reactive" without mentioning layout or screen size, and can say
  that "responsive" is the layout word.
- The learner can explain why the plain-`let` counter did not update, quoting or paraphrasing
  the `non_reactive_update` warning, and why legacy mode would have hidden it.
- The learner can say what `on:click` is and what replaces it.

## On completion, persist

In `STATE.md`: state is in `App.svelte` as `$state`; the inputs use `bind:value`; the button
uses `onclick`; `check` was at 0 errors and 0 warnings. Record the shape the learner chose for
the shown book (two strings or an object) and what they decided an "Add" with an empty title
does, because `02-lists-and-conditionals` replaces both. If the learner brought in Svelte 4
syntax from a search or an assistant, record which, so the tutor can recognise the habit
later.

## Optional deeper paths

- `$inspect(value)` logs a state value every time it changes, in development only. A useful
  debugging tool, and the next lesson's proxy confusion makes it more so.
- Other bindings: `bind:checked` on a checkbox (used in `02-lists-and-conditionals`),
  `bind:group` for radios, and `bind:value` on a `<select>`.
- A real `<form>` with `onsubmit`: why the handler must call `event.preventDefault()`, and
  what pressing Enter in an input does that clicking a button does not.
- How the compiler tracks reads: paste the counter into the Svelte playground at svelte.dev
  and read the generated JavaScript for `$state`.
