---
id: 00-first-component
title: First component
design_refs: [runes-only]
validators: [scaffolded, runes-forced, check, in-browser]
---

## Purpose

Get a Svelte 5 + TypeScript project running in this workspace and make its first component your own.

There is no app yet, only a workspace that holds the course in `tutorial/`. By the end of
this lesson there is a Vite project around it, the compiler is locked into Svelte 5 runes
mode, and `src/App.svelte` shows a heading and one book that you wrote. Everything later in
the course changes this project; nothing is handed to you finished.

## Prerequisites

None from earlier lessons; this is the first. The setup check `node-present` has passed,
so Node.js 20 or newer is on the PATH. The workspace is the directory that contains
`tutorial/`, and the learner's terminal is open in it (not inside `tutorial/`).

## Learning objectives

- Scaffold a Vite project with the `svelte-ts` template into the current, non-empty
  directory without losing `tutorial/`, and say why "Ignore files and continue" is the only
  safe answer
- Install dependencies and run the three scripts the course leans on: `npm run dev`,
  `npm run check` and (later) `npm run build`
- Say what a `.svelte` file is: one component, made of a script block, markup and a style
  block
- Explain what legacy mode and runes mode are, and why this project forces runes mode in
  `svelte.config.js`
- Write markup that shows TypeScript values with `{expressions}` from a
  `<script lang="ts">` block
- Explain why a style rule on `body` inside `App.svelte` has no effect, and where
  page-wide styles belong instead

## Theory

### What Vite and the template give you

Svelte is a **compiler**. A `.svelte` file is not shipped to the browser as it is; it is
turned into plain JavaScript (and CSS) at build time. Vite is the build tool and dev server
that runs that compiler for you: `npm run dev` serves the app with instant reload while you
edit, `npm run build` writes an optimised copy to `dist/`.

`create-vite` writes a starter project from a template. There are two Svelte templates that
matter here, and they differ in exactly the way this course cares about:

| Template | What you get |
|---|---|
| `svelte-ts` | `.ts` files, `tsconfig*.json`, and a `check` script: `svelte-check --tsconfig ./tsconfig.app.json && tsc -p tsconfig.node.json` |
| `svelte` | plain JavaScript, `jsconfig.json`, `main.js`, `vite.config.js`, and **no** `check` script |

`npm run check` is how the learner checks their work. On the JavaScript template it fails
with npm's "Missing script" error, because the script does not exist. The course's own
`check` validator runs the `svelte-check` half of that script with `--fail-on-warnings`,
so a warning fails it; on the JavaScript template it fails too, because there is no
`tsconfig.app.json`. If you pick the
template interactively, the framework is "Svelte" and the variant is "TypeScript". Passing
`--template svelte-ts` on the command line skips that question altogether.

### Scaffolding into a directory that is not empty

The project goes into **this** directory, next to `tutorial/`, so the command names `.` as
the target:

```
npm create vite@latest . -- --template svelte-ts
```

Because the directory already holds `tutorial/`, `create-vite` stops and asks:

```
Current directory is not empty. Please choose how to proceed:
  Cancel operation
  Remove existing files and continue
  Ignore files and continue
```

**Choose "Ignore files and continue".** It is the only safe answer:

- **"Remove existing files and continue" deletes everything in the directory except
  `.git`**, including `tutorial/`, which is this course: its state, its notes and your
  progress. It does not ask twice.
- `--overwrite` on the command line means the same thing as "Remove".
- "Cancel operation" and `--no-interactive` (which, in a non-empty directory, cancels)
  leave you with no project.

"Ignore" writes the template's files beside what is already there. The template has no
`tutorial/` directory, so the course is untouched.

`create-vite` 9.4 then asks two more questions. To "Add Vite DevTools?" answer **No**, so the
project matches what this course was measured against. "Install with npm and start now?":
either answer works; if you say No, you run `npm install` yourself before anything else.

### `npm install` is a separate step

The scaffold writes `package.json`, which only *lists* the tools: `vite`, `svelte`,
`svelte-check`, `typescript`. They are not on disk until `npm install` downloads them into
`node_modules/`. Skip it and `npm run dev` fails with the shell saying it cannot find
`vite` (on Linux, `sh: 1: vite: not found`); `npm run check` fails the same way for
`svelte-check`. The fix is not in your code.

### What a `.svelte` file is

One file is one component. It has up to three parts, each optional:

```svelte
<script lang="ts">
  const greeting: string = 'Hello';
</script>

<h1>{greeting}, reader</h1>

<style>
  h1 { color: darkslateblue; }
</style>
```

- `<script lang="ts">` holds the component's TypeScript. Without `lang="ts"` the block is
  JavaScript, and a type annotation in it is a syntax error. The template's own
  `src/App.svelte` starts with a bare `<script>`, so it is JavaScript until you add
  `lang="ts"`.
- The markup is HTML, with `{...}` wherever you want the value of a TypeScript expression:
  `{greeting}`, `{title.toUpperCase()}`, `{2 + 2}`. Text in curly braces is escaped, so it
  is shown, never run as HTML.
- `<style>` holds CSS for **this component only** (next section).

`src/main.ts` mounts the root component, `App.svelte`, into the `<div id="app">` in
`index.html`. It also imports `src/app.css`, the template's page-wide stylesheet.

### Styles are scoped

The compiler rewrites every rule in a component's `<style>` block so that it only matches
elements written in **that component's markup**. It does this by adding a generated class
(something like `svelte-1x2y3z`) to those elements and to the selectors. A rule on `h1` in
`App.svelte` styles the `h1` in `App.svelte`, and no `h1` anywhere else.

That is why this does nothing:

```svelte
<style>
  body { background: lavender; }
</style>
```

`<body>` is not written in `App.svelte`'s markup; it is in `index.html`. The scoped
selector matches nothing, so the compiler drops the rule and `svelte-check` says so:
`Warn: Unused CSS selector "body"` (`css_unused_selector`). Page-wide styles go in a global
stylesheet such as `src/app.css`, or, when they really must live in a component, inside
`:global(...)`, as in `:global(body)`. Scoping is the default because it means a component's
styles cannot break the rest of the page.

### Legacy mode and runes mode

Svelte 5 can compile a component in two modes. **Runes mode** is modern Svelte: reactivity
is declared explicitly with *runes*, `$`-prefixed compiler keywords such as `$state` and
`$props` (lesson `01-state-and-events` starts using them). **Legacy mode** is Svelte 4
behaviour, kept so old components still compile: there, a plain top-level `let` is
reactive by itself, `export let` declares a prop and `$:` marks reactive statements.

By default Svelte chooses per component: a component that uses a rune is compiled in runes
mode, and one that uses no rune is compiled in legacy mode. That default hides exactly the
mistakes this course teaches from. Measured on a fresh `svelte-ts` scaffold: a component with
`let count = 0` and a button doing `count++` updates on screen, and `svelte-check` is silent,
because with no rune in it the component is legacy. With runes forced, the same code produces
the warning `` `count` is updated, but is not declared with `$state(...)` `` and the screen
does not update. So this project turns the choice off, for every component, in
`svelte.config.js`:

```js
compilerOptions: { runes: true }
```

The fresh `svelte.config.js` exports an empty object (`export default {}`); the learner adds
the option to it. From then on, Svelte 4 syntax in any component is reported instead of
silently working (`#runes-only`).

## Concepts to teach

Vite as dev server and build tool; Svelte as a compiler. The `svelte-ts` template versus the
`svelte` template, and how to tell which one you got. Scaffolding into the current directory
with `.`; the non-empty-directory prompt and what each answer does, with "Remove" and
`--overwrite` deleting `tutorial/`. `package.json` versus `node_modules/`, and `npm install`.
The scripts `dev`, `check` and `build`; `npm run check` as `svelte-check` plus `tsc`. The
three parts of a `.svelte` file; `<script lang="ts">`; `{expression}` in markup and that it is
escaped. How `main.ts` mounts `App.svelte` and imports `app.css`. Scoped styles, the
generated class, the unused-selector warning, and `app.css` or `:global(...)` for page-wide
styles. Legacy mode versus runes mode, the per-component default, and forcing runes mode
with `compilerOptions.runes` (`#runes-only`).

## Constraints

- The project lives in the workspace root, beside `tutorial/`. Not in a subdirectory, and
  `tutorial/` must still exist and be unchanged after scaffolding.
- Use the `svelte-ts` template.
- `svelte.config.js` sets `compilerOptions: { runes: true }`, and keeps it for the whole
  course.
- `src/App.svelte` uses `<script lang="ts">`, and its heading and book are written by the
  learner, from values in that script block shown with `{...}`. The template's demo content
  (the logos, the hero image, the `Counter` component and the "next steps" section) may be
  deleted; `src/lib/Counter.svelte` may be deleted too. `App.svelte` is the learner's from
  here on.
- The book is hard-coded: a title and an author as constants. No state, no events, no `Book`
  interface yet; those are lessons `01-state-and-events` and `02-lists-and-conditionals`.
- At least one style rule lives in `App.svelte`'s `<style>` block and visibly applies (the
  heading is enough).
- No Svelte 4 syntax, ever (`#runes-only`).
- The tutor does not run the scaffold command or edit any file under `src/` or the config
  files; they are learner-owned. The tutor explains, and the learner types.

## Suggested progression

1. **Before scaffolding**, make sure the learner knows what the non-empty prompt will ask
   and which answer to give. State it plainly before they press Enter, not after: choose
   **"Ignore files and continue"**; "Remove existing files" deletes `tutorial/`, which is the
   course itself. If the learner has typed `--overwrite` anywhere in their command, stop them
   before they run it. If `tutorial/` vanishes anyway, there is nothing the tutor can restore
   from the workspace; say so honestly, and help the learner start the course again.
2. The learner runs `npm create vite@latest . -- --template svelte-ts`, answers the prompts,
   and lists the directory. Confirm `tutorial/` is still there and `svelte.config.js` exists
   (`scaffolded`).
   - **If they scaffolded interactively and picked the JavaScript variant** (recognise it by
     `jsconfig.json`, `src/main.js`, `vite.config.js`, or `npm run check` saying the script
     is missing): the cheapest fix is for the learner to delete exactly the files the
     scaffold wrote, never `tutorial/`, and scaffold again with `--template svelte-ts`.
   - **If they scaffolded into a new subdirectory** (they typed a project name instead of
     `.`): the project is in the wrong place for the course's checks. Have them move its
     contents up, or remove it and scaffold again with `.`.
3. `npm install`, then `npm run dev`, and open the URL it prints. The template's demo page
   appears. If `dev` or `check` says `vite` or `svelte-check` is not found, the install was
   skipped: point at `node_modules/`, not at the code.
4. Run `npm run check` on the untouched scaffold and read its last line together. It should
   say 0 errors and 0 warnings; that summary line is what every later lesson reads.
5. Theory on legacy mode and runes mode, then the learner adds `compilerOptions: { runes: true }`
   to `svelte.config.js` and restarts the dev server so the setting is picked up. `runes-forced`
   passes; `check` is still clean.
6. Theory on the `.svelte` file. The learner reads `src/main.ts` and says in their own words
   how `App.svelte` reaches the page.
7. The learner makes `App.svelte` theirs: `lang="ts"` on the script tag, the demo content
   removed (and `Counter.svelte` if they like), a heading, and one hard-coded book whose title
   and author come from constants in the script and appear through `{...}`. Run `check`.
   If they delete `src/app.css` as well, `main.ts` still imports it and the build breaks;
   the import goes too.
8. Style the heading from `App.svelte`'s `<style>` and watch it apply. Then ask them to give
   the whole page a background colour from the same `<style>` block, with a `body` rule.
   **This is the expected failure:** nothing changes on screen, and `check` reports
   `Unused CSS selector "body"`. Let them see both before explaining. Recognise it when the
   learner says the style "isn't working" or "the page didn't change", or asks whether the
   dev server needs restarting. Then the theory on scoping, and the learner either moves the
   rule to `src/app.css` or wraps it in `:global(body)`. Either is acceptable; the warning
   must be gone.
9. Run `check` once more and read the summary line.

## Completion conditions

- `scaffolded` passes: `svelte.config.js` exists in the workspace root.
- `runes-forced` passes: `svelte.config.js` contains `runes: true`, inside `compilerOptions`
  (read the file; the pattern skips a line commented out with `//` or `*`, but not every way
  of disabling it).
- `check` passes, and its summary line reads `svelte-check found 0 errors and 0 warnings`.
  `npm run check` exits 0 even when there are warnings, so the learner reads the line; the
  `check` validator itself fails on any warning.
- `tutorial/` is still present in the workspace.
- The learner can say what "Remove existing files and continue" (or `--overwrite`) would have
  done to `tutorial/`.
- `in-browser`: with `npm run dev` running, the learner describes or shows a page with a
  styled heading and one book (title and author) that come from `App.svelte`, not the
  template's demo page.
- `src/App.svelte` starts with `<script lang="ts">` and shows the book through `{...}`
  expressions over values declared in that script (read the file).
- The learner can say why the `body` rule in `App.svelte` did not apply, naming scoping, and
  where a page-wide style belongs instead.
- The learner can say in a sentence what legacy mode is and why the project forces runes
  mode.

## On completion, persist

In `STATE.md`: the project is scaffolded in the workspace root with the `svelte-ts` template,
dependencies are installed, `svelte.config.js` forces runes mode, and `check` was clean at the
end of the lesson. Record whether the learner deleted `Counter.svelte` and `app.css`, and
where they put the page-wide `body` style (`app.css` or `:global(body)`). Note any Svelte 4
syntax the learner brought in from elsewhere, so later lessons can watch for it.

## Optional deeper paths

- Look at what the compiler makes of a component: the Svelte playground at svelte.dev shows
  the generated JavaScript and CSS side by side, including the generated scoping class.
- Open the browser's developer tools on the running page and find the `svelte-...` class on
  the heading, and the rewritten selector in the stylesheet.
- What `npm run build` puts in `dist/` (lesson `08-polish-and-ship` covers it properly).
- `svelte-check` versus `tsc`: why the `check` script runs both, and which files each one
  covers (`tsconfig.app.json` for `src/`, `tsconfig.node.json` for `vite.config.ts`).
- The `<svelte:options runes />` element forces runes mode for one component; this project
  uses the project-wide setting instead, so every component is covered.
