# AGENTS.md

This file provides guidance to AI coding agents when working with code
in this repository.

## Project Overview

This is boilerplate used for starting a new project targeting the browser.
It uses pnpm, Typescript, Vite, and ESlint with opinionated rules.

## Development Commands

Ensure the project compiles, lint checks, and unit tests pass when making
changes:
- Check compilation: `pnpm run typecheck`
- Check linting: `pnpm run lint`
- Run tests: `pnpm run test`
- Check all three: `pnpm run check`
- Build project: `pnpm run build`

## Visual Validation (Screenshots / Prints)

To inspect the rendered UI (light/dark mode, mobile layout, general layout),
capture a screenshot and view the resulting PNG. To inspect print layout,
capture a print-formatted PDF or PNG. Uses Playwright (Chromium). Each
capture starts a private temporary Vite server on an automatically allocated
port and stops it afterwards. Use `--url` to explicitly target an existing server.

Chromium is not downloaded by `pnpm install`. The screenshot script and the e2e
tests install Playwright's Chromium on first use, or use the one preinstalled at
`/opt/pw-browsers/chromium` in cloud containers (`scripts/chromium.ts`).

- Capture a screenshot: `pnpm screenshot [options]`
  - `--path <p>` route to capture (default `/`)
  - `--out <file>` output path (default `screenshots/screenshot.png`, or
    `screenshots/screenshot.pdf` with `--print` unless `--png` is set)
  - `--theme <light|dark>` color scheme (default `light`)
  - `--device <name>` Playwright device, e.g. `"iPhone 15"`, `"Pixel 7"`
  - `--width <n>` / `--height <n>` viewport size (ignored with `--device`)
  - `--full-page` capture the full scrollable page
  - `--print` output a US Letter print-formatted PDF instead of a PNG
  - `--png` output a PNG when used with `--print`
  - `--pages <range>` PDF page ranges, e.g. `"1-5, 8"` (requires `--print`)
  - `--wait <selector>` wait for a CSS selector before capturing
  - `--delay <ms>` extra settle delay before capturing
  - `--url <base>` target an explicit base URL (disables auto-start)

  Examples:
  ```sh
  pnpm screenshot --theme dark --out screenshots/dark.png
  pnpm screenshot --device "iPhone 15" --out screenshots/mobile.png
  pnpm screenshot --print --pages "1-2,4" --out screenshots/print.pdf
  pnpm screenshot --print --png --out screenshots/print.png
  ```

  Output goes to `screenshots/` (gitignored). After capturing, read the PNG or
  PDF to inspect the layout.

### End-to-end tests

Functional Playwright tests live in `e2e/*.e2e.ts` (separate from the Vitest
unit tests in `tests/`) and run on desktop + mobile viewports. They assert
behaviour/structure, not pixels, so they are stable across platforms and need
no committed baseline images. For visual checks, use `pnpm screenshot` above.

- Run e2e tests: `pnpm test:e2e`
- Interactive UI mode: `pnpm test:e2e:ui`

### Port ownership

Multiple unrelated Vite or Playwright servers may be running concurrently,
including servers for other projects or checkouts. Use the listening URL reported
by the command; never assume a default port belongs to this instance. Screenshots
and E2E tests start private servers. Only stop servers started by your own task;
never kill a process just to free a port. For parallel runs in the same checkout,
use distinct screenshot `--out` paths and Playwright `--output` directories.

## Coding Conventions

- **Types & Interfaces**: PascalCase
- **Variables & Functions**: camelCase
- **Constants**: UPPER_SNAKE_CASE

### TypeScript Patterns

- **Use `interface`** for object shapes, especially extensible ones
- **Use `type`** for type aliases, unions, and tuples
- **Avoid enums** - prefer string literal unions with constants for type safety without runtime overhead
- **Use discriminated unions** with a `type` property for variant types
- **Import types separately** using `import type { ... }` for type-only imports

### Documentation

- **JSDoc required** on all exported interfaces, types, and functions
- **JSDoc encouraged** on complex internal functions and non-obvious logic
- **Property documentation** - use JSDoc `/** description */` above each interface property
- **Section headers** - use visual comment blocks for major sections in long files
  ```ts
  /* ========================================================= *\
   *  Half-edge data model                                     *
  \* ========================================================= */
  ```

### Function Declarations

- **Arrow functions** for internal/helper functions and factory functions. Lint rules
  require parens for all arrow functions.
- **Function keyword** for exported utility functions

### General Style

- **Avoid emoji** in code (comments, strings, etc.) unless explicitly required by the domain
- **Explicit return types** on exported functions
- **Readonly where appropriate** - use `readonly` modifier for immutable arrays/tuples
- **Callback naming** - use `on<Event>` pattern for callbacks (`onChange`, `onPuzzleChanged`)
- **Optional chaining** - prefer `?.` for potentially null/undefined values, enforced by lint rule
- **Nullish coalescing** - prefer `??` over `||` when dealing with null/undefined, enforced by lint rule

## Commit attribution

When you create commits, attribute the work to the agent that produced it rather than the human operator.

| Agent       | Identity                               |
|-------------|----------------------------------------|
| Antigravity | `Antigravity <antigravity@google.com>` |
| Codex       | `Codex <codex@openai.com>`             |
| Claude      | `Claude <noreply@anthropic.com>`       |
| Grok        | `Grok <grok@x.ai>`                     |

1. Commit with `git commit --author="{identity}"` (or the equivalent environment variables) so the Author field is the agent.
2. End the commit message with exactly one `Co-authored-by:` trailer, as a final paragraph after a blank line: `Co-authored-by: {identity}`. Replace any automatically generated co-author attribution rather than adding a duplicate.
3. Leave the committer as the existing human/system git identity unless explicitly told otherwise.

## Pull request attribution

When you open a pull request, note the agent that produced the changes in the PR description at the bottom:

- Include a short line such as `Generated by Codex`, `Generated with Claude Code`, or the equivalent for the agent in use.
- Prefer a form that matches the commit attribution identity when practical.
- Do not open pull requests unless explicitly asked.

## Important Notes

- The package manager is **pnpm** (version pinned via `packageManager` field)
- TypeScript strict mode is enabled
- ESLint is configured with `@stylistic/eslint-plugin` for code style
