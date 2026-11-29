---
id: 05-testing-components
title: Testing components
design_refs: [book-model]
validators: [check, check-config, test]
---

## Purpose

Prove the app works without clicking through it, by installing Vitest with Testing Library and writing component tests that render `BookItem` and `App` and drive them as a user would.

Every lesson so far has ended with the learner clicking through add, toggle, remove and
three filters to see that nothing broke. That takes longer each time, and
`06-effects-and-persistence` and `07-shared-state` are about to change a great deal of code.
This lesson sets up the tests that will tell them, in seconds, whether those changes kept
the app working.

## Prerequisites

`04-derived-state` is complete. `src/lib/BookItem.svelte` reports through callback props
taking a book id, `src/lib/BookForm.svelte` reports a new title and author, and
`src/lib/FilterBar.svelte` is a generic component bound to `App.svelte`'s `Filter` state.
The visible list and the read count are `$derived`. `check` passes with 0 errors and 0
warnings. The learner has network access: this lesson installs packages.

## Learning objectives

- Install Vitest, `@testing-library/svelte`, `@testing-library/user-event`,
  `@testing-library/jest-dom` and jsdom, and configure Vitest in the existing
  `vite.config.ts`
- Diagnose the `lifecycle_function_unavailable` error from its message: explain what "not
  available on the server" means for a test running in Node, and fix the configuration
- Render a component in a test with props typed as `ComponentProps<typeof BookItem>`, and
  check a callback prop with a mock function
- Query the rendered output by role, label and text as a user would perceive it, and say why
  a query by CSS class is the wrong default
- Simulate a user with `user-event`, awaiting each interaction
- Show that each test can fail: break the component on purpose and watch the test go red
- Keep `check` at 0 errors and 0 warnings with test files under `src/`

## Theory

### What a component test is

A component test mounts a real component into a DOM, interacts with it, and asserts on what
the DOM then shows. Three pieces make that work outside a browser:

- **Vitest** is the test runner. It reuses the project's Vite configuration, so `.svelte`
  files are compiled by the same `svelte()` plugin the dev server uses. Its configuration is
  a `test` key in `vite.config.ts`. `npx vitest run` runs every file named `*.test.ts` once
  and exits; plain `npx vitest` stays in watch mode.
- **jsdom** is an implementation of the DOM in JavaScript, so a component has a `document`
  to mount into while Node runs the test. Vitest uses it when `test.environment` is
  `'jsdom'`.
- **Testing Library** is a set of helpers built around one idea: test what the user sees and
  does, not how the component is built. `@testing-library/svelte` provides `render` and
  `screen`; `@testing-library/user-event` types and clicks the way a user would, firing the
  whole sequence of events a real interaction causes; `@testing-library/jest-dom` adds
  matchers such as `toBeInTheDocument()` and `toBeChecked()`.

The install command (measured: vitest 5.1, @testing-library/svelte 5.4, jsdom 31):

```
npm install -D vitest @testing-library/svelte @testing-library/user-event @testing-library/jest-dom jsdom
```

Tests live beside the code they test, under `src/` - `src/lib/BookItem.test.ts`,
`src/App.test.ts`. That has a consequence: `tsconfig.app.json` includes `src/**/*.ts`, so
`check` type-checks the tests too. A test is code, and a type error in it is a `check`
failure like any other.

### The instructive failure: Svelte's server build

The Svelte package ships more than one build of itself. A browser build can mount components
into a DOM. A server build renders components to HTML strings for server-side rendering, and
has no `mount` at all. Which one an `import ... from 'svelte'` resolves to is decided by
**resolve conditions**: entries in Svelte's `package.json` that say "under the `browser`
condition use this file, otherwise use that one".

Vite's dev server and build target the browser, so they resolve the browser build. Vitest
runs in Node, so by default it resolves the server build - and setting `environment:
'jsdom'` does not change that, because jsdom provides a `document`, not a resolve condition.
With only `test: { environment: 'jsdom' }` configured, the first `render()` fails (measured):

```
Svelte error: lifecycle_function_unavailable
`mount(...)` is not available on the server
```

The message names the problem exactly, if read literally: the code that ran was the server
build. The fix is to make the test run resolve the `browser` condition. There are two ways,
and both are documented:

- **The Svelte docs' form** (svelte.dev/docs/svelte/testing) adds `resolve: { conditions:
  ['browser'] }` when `process.env.VITEST` is set. Measured on a probe of this app: it fixes
  the `mount` error, and then a file with two tests that each render `BookItem` fails on the
  second one with `Found multiple elements with the role "checkbox"`. The first test's
  component was never unmounted, so the second test's `screen` sees both.
- **Testing Library's plugin**, `svelteTesting()` from `@testing-library/svelte/vite`, added
  to `plugins` beside `svelte()`. Per its setup docs (testing-library.com, "Svelte Testing
  Library" setup) it does two things: it adds `browser` to `resolve.conditions`, and it adds
  an automatic cleanup that unmounts what each test rendered. Measured: with it, the same
  two tests pass.

Either way the learner ends up with a `vite.config.ts` that they changed themselves; the
lesson's job is that they know why.

### `check` covers `vite.config.ts` too

The `check` script runs `svelte-check` over `src/` and then `tsc -p tsconfig.node.json`,
which type-checks `vite.config.ts`. Vite's own config type has no `test` key, so adding one
makes the second half fail although the tests run (measured):

```
vite.config.ts(...): error TS2769: No overload matches this call.
  ... 'test' does not exist in type 'UserConfigExport'.
```

The `svelte-check` line just above it still says `0 ERRORS`, which is easy to misread as a
pass; the command's exit status is what counts. The fix is to tell TypeScript about Vitest's
additions to the config type with `/// <reference types="vitest/config" />` at the top of
`vite.config.ts`. Measured: with it, `check` is clean.

### jest-dom's matchers, and their types

`@testing-library/jest-dom/vitest` registers the matchers with Vitest's `expect` and
augments its types. It can be imported at the top of each test file, or once in a setup file
listed in `test.setupFiles`. Measured: a setup file at `src/vitest-setup.ts` containing only
that import, listed in `setupFiles`, makes the matchers available and correctly typed in every
test file, and `check` stays clean, because the setup file is under `src/` and therefore in the
program `svelte-check` checks. (Testing Library's docs also suggest adding the jest-dom types
to `tsconfig.json`; in this layout it was not needed.)

### Typing a component's props in a test

`render(Component, props)` mounts a component with the given props. To type those props
without restating `BookItem`'s `Props`, use the type Svelte derives from the component:

```ts
import type { ComponentProps } from 'svelte';
type ItemProps = ComponentProps<typeof SomeComponent>;
```

If `BookItem`'s props change in `07-shared-state`, a test built on `ComponentProps` fails to
type-check at exactly the line that needs to change. A callback prop is passed a mock
function (`vi.fn()` from `vitest`), and the test asserts on how it was called - that the
toggle reported this book's id, not merely that something happened.

### Query as the user sees it

Testing Library's queries have a priority order: by **role** (with an accessible name)
first, then by **label**, then by **text**; test ids and CSS selectors are a last resort.
`screen.getByRole('checkbox')`, `screen.getByRole('button', { name: 'Remove' })`,
`screen.getByLabelText('Title')`. A query by role asserts something a user depends on: that
there is a button and that it is called "Remove". A query by class -
`container.querySelector('.read')` - asserts how the component is styled. It breaks when the
learner renames a class and keeps passing when the button is replaced by an unlabelled `<div>`
that nobody can operate with a keyboard. Because this course leaves styling to the learner,
a test that depends on a class is testing the one thing the course says is free to change.

`getBy...` throws if there is no match (or more than one), so it is itself an assertion.
`queryBy...` returns `null` instead, which is what to use with
`expect(...).not.toBeInTheDocument()` when asserting that something is gone.

`user-event` interactions return promises. Each `await user.click(...)` and
`await user.type(...)` must be awaited, or the assertion after it runs before the interaction
has finished.

### A test that cannot fail is not a test

A test passes when it throws nothing. So a test can pass while checking nothing: one that
renders and never asserts; one that writes `expect(screen.queryByText('Dune'))` with no matcher
after it; one that asserts a book is absent after filtering, when the book was never added in
the first place. All are green, and all would stay green if the feature broke.

The defence is a habit, not a tool: **watch every test fail once.** After a test passes, break
the thing it is supposed to protect - make `BookItem` call `onToggle` with the wrong id, or
make the Read filter show everything - run the tests, see this test go red for the reason you
expect, then undo the break.

## Concepts to teach

Component testing and what it verifies. Vitest configured through the `test` key in
`vite.config.ts`; `npx vitest run` versus watch mode. jsdom as the DOM environment. Resolve
conditions and Svelte's browser and server builds; the `lifecycle_function_unavailable` error
and what "on the server" means; the `browser` condition; `svelteTesting()` adding that
condition and automatic cleanup, and the multiple-elements failure without cleanup. The
`/// <reference types="vitest/config" />` line and why `check` needs it. jest-dom matchers and
a setup file. `render`, `screen` and `ComponentProps<typeof Component>` for typed test props;
`vi.fn()` for callback props. Testing Library's query priority (role, label, text) and why
not CSS classes; `getBy` versus `queryBy`. `user-event` and awaiting interactions. Tests that
assert nothing, and the habit of watching each test fail once. Tests keyed by the fields of
`#book-model`.

## Constraints

- The learner installs the packages and edits `vite.config.ts` themselves; they are
  learner-owned. The tutor does not hand over a finished config before the learner has met
  the `mount` error and read it.
- Test files live under `src/`, beside what they test: at least `src/lib/BookItem.test.ts`
  and `src/App.test.ts`. A setup file, if used, also lives under `src/`.
- The `BookItem` test's props are typed with `ComponentProps<typeof BookItem>`, not a
  hand-written copy of its `Props`, and not `any`.
- Queries are by role, label or text. No `querySelector`, no class or tag selectors, no
  `data-testid`.
- Every `user-event` interaction is awaited, and every test contains at least one assertion
  that would fail if the behaviour it names broke.
- Test data uses `Book` exactly as `#book-model` defines it. No field is added to `Book` for
  the tests' convenience, and no test depends on an index or a title being unique in place of
  `id`.
- No component is changed to make it easier to test, beyond giving an input a label or a
  button an accessible name it should have had anyway.
- `check` stays at 0 errors and 0 warnings with the tests included.

## Suggested progression

Start by having the learner install the five packages with the command in Theory, and read
what was added to `package.json`. Then ask them to configure Vitest in `vite.config.ts` from
what they know so far: a `test` key with `environment: 'jsdom'`. Do not add more yet.

Have them write the first test, for `BookItem`: render it with one book and check that the
title and author are on screen. Run `npx vitest run`. It fails with
`lifecycle_function_unavailable` / `` `mount(...)` is not available on the server ``. Recognise
the failure by that message; it appears on the first `render`, for every component. Do not
explain it. Ask the learner what "on the server" could mean for code running under Node, and
point them, if they need it, at the idea that a package can publish different files for
different environments. Let them find the `browser` resolve condition, in the Svelte testing
docs or Testing Library's setup page. If they take the Svelte docs' `resolve.conditions`
route, the `mount` error goes away; have them write a second test in the same file and meet
the `Found multiple elements` failure, then ask what the first test left behind. Either fix
is acceptable once they can say what it does; `svelteTesting()` is the shorter path to both.

Now run `check`. If they have not added the `vitest/config` reference, the `tsc` half fails on
the `test` key even though the tests pass. Have them read past the `svelte-check` summary line
to the error, and find the fix in Vitest's docs.

Add the jest-dom matchers, in each file or through a setup file under `src/`, and confirm
`check` is still clean.

Then the second `BookItem` test: the toggle calls its callback with the book's id. Have the
learner type the props with `ComponentProps<typeof BookItem>` and pass `vi.fn()` for the
callbacks. Watch the query they choose for the checkbox: a learner who reaches for a class or
`querySelector` is asked what a user would use to find it, and directed to `getByRole`. Make
them assert on the argument, not just that the mock was called.

Then the `App` test: type a title and author into the form, submit, and check the book is
shown; select the Read filter and check it is gone. Watch for missing `await`s, and for the
absence assertion: a learner who uses `getByText` to assert something is gone will see it
throw; that is the moment to introduce `queryBy`.

Finally, for each test, have the learner break the behaviour it protects and watch it fail.
If a test stays green, it is one of the asserts-nothing shapes in Theory; have them find which
and fix the test, not the component.

## Completion conditions

- `test` passes (`npx vitest run` exits 0) with at least these tests:
  - in `src/lib/BookItem.test.ts`: `BookItem` renders a book's title and author; ticking its
    checkbox calls the toggle callback with that book's `id` (asserted on the argument). The
    test's props are typed `ComponentProps<typeof BookItem>`.
  - in `src/App.test.ts`: filling in the form and submitting it shows the new book; selecting
    the Read filter then hides that (unread) book.
- `check` passes with 0 errors and 0 warnings, with the test files and any setup file under
  `src/` included in what `svelte-check` checks, and `vite.config.ts` passing `tsc`.
- Read from the code: queries are by role, label or text, with no `querySelector`, class
  selector or test id; every `user-event` call is awaited; every test has an assertion that
  depends on the behaviour it names.
- Demonstrated: for at least one `BookItem` test and the `App` test, the learner broke the
  component on purpose, showed the test failing for the expected reason, and restored it.
- The learner can explain the `lifecycle_function_unavailable` error: that Vitest under Node
  resolved Svelte's server build, which has no `mount`, and what their configuration changed.
  If they used `svelteTesting()`, they can name the two things it adds.
- The learner can say why a query by role is preferred to a query by class.

## On completion, persist

Record in the instance's `STATE.md` that Vitest, Testing Library, user-event, jest-dom and
jsdom are installed; how `vite.config.ts` was configured (`svelteTesting()` or
`resolve.conditions` with manual cleanup) and whether a setup file is used and where; the test
files and what each test covers. `06-effects-and-persistence` adds `localStorage`, which jsdom
keeps between tests in a file, so the `App` test's assumptions about starting from an empty list
need to be visible there, and `07-shared-state` must keep these tests passing while props change.
Note which instructive failures the learner met themselves (the `mount` error, the multiple
elements failure, the `vitest/config` reference, an asserts-nothing test).

## Optional deeper paths

A `test` script in `package.json` (`"test": "vitest run"`), so `npm test` works. The course's
`test` check calls `npx vitest run` directly, so this is a convenience, not a requirement.

Vitest browser mode, which runs component tests in a real browser instead of jsdom: what it
gains (real layout, real events) and what it costs (a browser to install and start).

Testing `FilterBar` on its own: a `.ts` test file has no `bind:` syntax, so the usual approach
is a small wrapper component under `src/` that binds a `$state` to `FilterBar` and displays it;
the test renders the wrapper, clicks an option, and checks the displayed value.

`screen.debug()`, which prints the current DOM, and `logRoles(container)`, which prints the
roles Testing Library sees in it: the fastest way to find out why a role query did not match.

Coverage with `npx vitest run --coverage` (it asks to install a coverage provider) and what a
coverage number does and does not tell you about the asserts-nothing problem.
