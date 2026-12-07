# Conventions

The rules this codebase follows. Most of them are checked by `pnpm lint`; the rest are listed so people and
AI agents don't have to guess. When a rule and the code disagree, fix the code or update the rule here.

## Before committing

| Command         | What it checks                                                      |
| :-------------- | :------------------------------------------------------------------ |
| `pnpm format`   | Fixes formatting (Prettier), blank lines (ESLint) and SCSS issues   |
| `pnpm lint`     | Prettier, ESLint and Stylelint, without changing files              |
| `pnpm test`     | Unit tests for the pure modules (`tests/unit`)                      |
| `pnpm build`    | Type check (`astro check`), then the production build               |
| `pnpm test:e2e` | Builds, then runs the browser and accessibility tests (`tests/e2e`) |

CI (`.github/workflows/ci.yml`) runs all of them on every push to `master` and on every pull request.

Dependabot's minor and patch updates merge themselves (`.github/workflows/dependabot-auto-merge.yml`): the
workflow turns on auto-merge, and GitHub merges once the checks that `master`'s ruleset requires (CI's
`check` and the `Vercel` deployment) pass. Major updates, including grouped PRs with a major inside, wait for
a manual merge; if a group PR becomes major after auto-merge was turned on, the workflow turns it off again.

A merge made with `GITHUB_TOKEN` doesn't start CI on `master`, so the ruleset also requires branches to be up
to date before merging: every Dependabot PR has passed CI against the current `master` before it lands.

## Naming

- **Full words, no abbreviations.** `breakpoint()`, not `bp()`; `button`, not `btn` in new code. Names are
  at least three characters. The only exceptions are coordinates and SVG attributes (`x`, `y`, `cx`, `cy`),
  `id`, and `_` for an unused parameter. ESLint (`id-length`) and Stylelint (function, mixin and variable
  patterns) enforce this.
- **One feature, one name.** A component, its script and its partial share the name: `WarnBar.astro`,
  `scripts/effects/warn-bar.ts`, `styles/components/_warn-bar.scss`, class `.warn-bar`, hook `data-warn-bar`.
- **Components** are PascalCase (`BackToTop.astro`); scripts, partials and other files are kebab-case.
- **Constants** are `SCREAMING_SNAKE_CASE`. Related values are grouped in one `as const` object
  (`TIMING.enterDuration`, `METEOR.flight`).
- **Booleans** read as a question: `isVisible`, `hasBooted`, `crossesSecretTheme`.

## No magic numbers or strings

- Every number with a meaning gets a named constant at the top of its module; units go in the name
  (`TAP_WINDOW_MS`, `FOOTER_TEXT_CLEARANCE`).
- **Shared values live in one place:**

  | Value                       | Source                                                                                                  |
  | :-------------------------- | :------------------------------------------------------------------------------------------------------ |
  | Colours in scripts and SVG  | `src/lib/palette.ts` (mirrors `styles/abstracts/_colors.scss`; a unit test keeps the shared ones equal) |
  | Colours in styles           | Theme tokens (`var(--peach)`) or the palette in `_colors.scss`                                          |
  | State classes (`is-*`)      | `STATE_CLASS` in `src/scripts/lib/state-classes.ts`                                                     |
  | Media queries in scripts    | `MEDIA` in `src/scripts/lib/media.ts`                                                                   |
  | Themes, storage key, events | `src/lib/themes.ts`                                                                                     |
  | Site name, email, links     | `src/data/site.ts`                                                                                      |
  | Boot timeout, loader hook   | `src/scripts/lib/boot.ts`                                                                               |

- Inline scripts in `.astro` files (`is:inline`) cannot import, so they receive constants through
  `define:vars` instead of repeating them (see `Loader.astro`).

## TypeScript

- Modern syntax: `const`/`let`, arrow functions for small helpers and callbacks, `function` declarations
  for exported top-level functions, classes with `#private` fields for stateful effects.
- `import type` for type-only imports (ESLint enforces it).
- **Validate instead of casting.** Use a type guard (`isTheme(value)`) rather than `value as Theme`, and
  avoid `!` non-null assertions; handle the missing case.
- A function that adds listeners or observers returns a function that removes them (`onThemeChange`,
  `onVisibilityChange`).
- A promise that is intentionally not awaited is marked with `void` (`void initLoader();`).
- A ternary is only `condition ? a : b`; nesting one fails lint (`no-nested-ternary`). When several
  branches compare one value, use an object lookup instead of an `if`/`else` chain (`KEY_DIRECTIONS` in
  `scripts/theme/switch.ts`).
- `console.info` only, and only on purpose (the easter-egg hint).

## Styles

See [Styles](styles.md) for the folder map. The rules:

- **BEM classes** (`.block__element--modifier`), `is-*` for states, `data-*` attributes for script hooks.
  Stylelint checks the class pattern.
- **Mobile first:** phone styles first, wider screens through `@include breakpoint-up(md)`.
- **Font sizes** come from `font-size(step)`, or a named variable for fluid and one-off sizes. Never `px`
  (Stylelint checks it).
- **Font weights** come from `font-weight(name)`, never a raw number (Stylelint checks it). A size and
  weight pair that repeats becomes a mixin (`headline`, `lede`, `display-heading`, `mono-readout`).
- **Line heights, letter spacing and transition durations** come from `line-height()`, `letter-spacing()`
  and `duration()` when the value is shared. One-offs get a named variable in their partial.
- **Spacing:** layout spacing (section padding, gaps between blocks) uses `space(step)`. Small optical
  adjustments and component geometry (a 6px nudge, an icon's size) may stay in `px`; give them a name when
  they repeat.
- **z-index** always through `z-index(layer)`, never a raw number (Stylelint checks it).
- **No raw colours** outside `abstracts/_colors.scss` and the theme files.
- **Order inside a rule:** `$variables`, then `--custom-properties`, then `@include`s, then declarations
  (Stylelint checks it and `pnpm format` fixes it). Mixins come first so the rule's own declarations win.

## Files

Each file does one job. Split it when it grows or starts doing a second thing:

- Pure logic (calculations, decisions, formatting) goes in `src/lib` or `src/scripts/lib`, not inside an
  effect or component, so it can be unit-tested with plain inputs.
- A script that runs several separate pieces gets each piece as its own module, wired together by one
  `index.ts` (as `scripts/motion/hero/` does).
- Past roughly 150 lines, or when one flow means scrolling between distant parts, look for a seam to split
  along.
- Don't split a small piece that only makes sense inside its parent, and don't build a shared abstraction
  for a pattern with one user.
- Each new module gets its line in `docs/`.

## Comments

No comments by default: names and named constants carry the meaning, and explanations belong in `docs/`.
The only exceptions are TODOs and a one-line warning where changing the code's odd shape would break
something (for example `clip`, not `hidden`, so `position: sticky` still works).

## Content

Text, links and project data live in `src/data`, not in components or scripts.

## Tests

- Pure modules in `src/lib` and the helpers in `src/scripts/lib` get unit tests in `tests/unit`.
- User-facing behaviour (layout at phone widths, the theme switch, the easter egg, back-to-top) and an axe
  accessibility scan run in `tests/e2e` against the built site.
- When you fix a bug that a test could have caught, add that test.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/) with a short, lowercase, imperative summary:

```text
feat: add a project filter
fix: keep the sun clear of the hero copy on short phones
refactor: move skyline colours into the palette
docs | test | chore | ci | deps: …
```
