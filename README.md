# Comet UI ☄️

Comet UI is a modern, high-contrast, and lightweight CSS component library designed for building polished, high-performance web applications. It evolved from a dark-themed foundation into a sophisticated, light-mode-focused "Nebula" aesthetic.

## Features

- **Nebula Design System**: A carefully curated light-mode color palette, typography, and spacing scale.
- **Lightweight & Fast**: Built with pure CSS and zero dependencies.
- **Pre-built Components**: Includes Buttons, Inputs, Dialogs, Dropdowns, Badges, and more.
- **Accessible & Responsive**: Designed with modern best practices in mind.
- **Interactive Documentation**: Comes with a built-in documentation site for exploring components.

## Installation

```bash
npm install git+https://github.com/denidandeni/comet-ui.git
```

## Usage

```html
<link rel="stylesheet" href="node_modules/comet-ui/dist/comet.min.css">
<script src="node_modules/comet-ui/dist/comet.min.js" defer></script>
```

With a bundler: `import 'comet-ui/comet.min.css'; import 'comet-ui/comet.min.js';`

| File | What it is | Size (min / gzip) |
| --- | --- | --- |
| `comet.min.css` | Everything: tokens, components, utilities | 143 kB / 22 kB |
| `core.min.css` | Foundation only: tokens, reset, typography, layout, utilities. Budget 30 kB | 28 kB / 5 kB |
| `components.min.css` | Components and templates only | 103 kB / 16 kB |
| `brands/<name>.css` | One brand each (already inside `comet.min.css`) | 1 kB |
| `comet.min.js` | Behaviour (table, toast, datepicker, tabs...) | 45 kB |
| `tailwind.css` | Tailwind v4 preset: `@import "comet-ui/tailwind.css"` | 3 kB |
| `llms.txt` | Guide for AI agents, generated from the tokens | 39 kB |

`npm run build` creates `dist/`. Source files are plain CSS, so `index.css` also works with no build step.

## Local Development & Documentation

To preview the documentation and components locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/denidandeni/comet-ui.git
   ```
2. Open `docs/index.html` in your browser.
3. Alternatively, use a local server:
   ```bash
   npx serve .
   ```

## Design Tokens

Comet UI uses a robust set of CSS variables (tokens) that you can override to customize your theme:

- `--cu-brand-500`: Primary brand color.
- `--cu-radius-md`: Standard corner radius.
- `--cu-shd-pop`: Elevation shadow for modals and dropdowns.

## Components and behaviour

Most components are CSS only. These need `src/comet.js` (no dependencies, no build step) for behaviour:

```html
<link rel="stylesheet" href="index.css">
<script src="src/comet.js" defer></script>
```

| Component | Hook | What comet.js does |
| --- | --- | --- |
| Table | `data-cu-table` | Sorting, text and column filter, pagination |
| Toast | `CometUI.toast({...})` | Popover region, auto-dismiss, pause on hover |
| Datepicker | `data-cu-datepicker` | Calendar popover, keyboard navigation, min/max |
| Searchbar | `.cu-searchbar` | Clear button, `cu:search` event |
| Quantity input | `data-cu-quantity="dec\|inc"` | Clamps to min/max, honours step |
| File upload | `data-cu-file-upload` | Type, size and count validation, file list |
| Drawer, Dialog | `data-cu-open`, `data-cu-close` | Open and close native `<dialog>` |
| Alert, Toast | `data-cu-dismiss` | Dismiss |
| Popover | `popovertarget`, `data-cu-placement` | Places it by its button and flips it when there is no room |
| Context menu | `data-cu-context-menu` | Opens at the pointer, `cu:select` event |
| Menubar | `data-cu-menubar` | Arrow keys, opens on hover once one menu is open |
| Carousel | `data-cu-carousel` | Buttons, dots, arrow keys, `cu:slide` event |
| Resizable | `data-cu-resizable` | Drag or arrow keys, `cu:resize` event |
| Code block | `data-cu-copy` | Copies the code |
| Calendar | `data-cu-datepicker data-cu-inline` | The datepicker, always open |
| Message scroller | `data-cu-message-scroller` | Follows new messages, `CometUI.scroller(el)` |
| Questionnaire | `data-cu-questionnaire` | One question at a time, `cu:questionnaire` event |
| Command | `data-cu-command`, `data-cu-hotkey` | Filter, arrow keys, `cu:command` event |
| Toggle | `data-cu-toggle`, `data-cu-toggle-group` | `aria-pressed`, `cu:toggle` event |
| Chip | `data-cu-toggle-group`, `data-cu-dismiss` | Choose one or several (`cu:toggle`), or remove (`cu:dismiss`) |
| Media card | `data-cu-toggle` on its link button | Pick a card, `cu:toggle` event |
| Split button | `popovertarget` | Opens a menu, `cu:select` event |
| Masonry grid | `data-cu-masonry` | Packs items, and again when one is added or changes size |
| Slider | `.cu-slider` | Fills the track up to the value |
| App shell | `data-cu-shell-collapse` | Collapses the sidebar to icons |
| Hover card, Collapsible, Item, Scroll area, Stepper, Chart, Checkbox, Spinner, Skeleton, Progress, Empty state, Stats card | none | CSS only |

Call `CometUI.init(container)` after inserting markup dynamically.

## Page grid

```html
<div class="cu-page">
  <div class="cu-page-grid">
    <div class="cu-col-tablet-4 cu-col-desktop-6">Half</div>
    <div class="cu-col-tablet-4 cu-col-desktop-6">Half</div>
  </div>
</div>
```

4 columns on mobile, 8 from 640px and 12 from 1024px, measured on `.cu-page` instead of the window. A size you leave out is full width.

## Compared with shadcn/ui

Comet UI has an equivalent for all 66 components on ui.shadcn.com (checked 10 November 2026), all without React. The full mapping is on the "shadcn/ui coverage" page of the docs.

Small charts are plain HTML. For axes and tooltips, `.cu-chart` themes [TanStack Charts](https://tanstack.com/charts) (optional, `npm install @tanstack/charts`). Direction is the `dir` attribute.

Only in Comet UI: Searchbar, Quantity input, File upload, Stats card, Radio card, Segmented control, Stepper, Split button, Chip, Media card, Masonry grid, and the App shell, Auth and Settings templates.

## Themes and brands

Comet UI has two independent switches, set as attributes on any element (usually `<html>`):

```html
<html data-cu-theme="dark" data-cu-brand="comet">
```

- **Theme** (`light` default, `dark`) swaps the semantic tokens such as `--cu-background` and `--cu-primary`.
- **Brand** swaps the color scale, fonts and corner radius. The default brand is `neutral` (black and white, like shadcn/ui). `comet` (purple) and `ocean` (blue) are included as examples.

Components only use semantic tokens, so no component code changes per brand or theme. Scopes can be nested (a dark card inside a light page).

### Add a brand

Fastest way, from any project that has `comet-ui` installed:

```bash
npx comet-ui brand create acme --primary "#0f766e" --font '"Inter", sans-serif' --radius 0.5rem
npx comet-ui brand build comet-brands/acme.json   # checks contrast, writes comet-brands/acme.css
```

Load `acme.css` after Comet UI and set `data-cu-brand="acme"`. Contrast problems are shown before anything is written.

Inside this repository (so the brand ships with the package):

1. Copy `tokens/brands/_template.json` to `tokens/brands/<name>.json` and change the values. Keep every key.
2. Run `npm run build:tokens`. It writes `src/brands/<name>.css`, `tailwind.css` and `tokens/figma-variables.json`.
3. Run `npm test`. It checks that every brand has the same keys and that text/surface pairs meet WCAG contrast.
4. Use it with `data-cu-brand="<name>"`.

Token sources live in `tokens/*.json`. Never edit the generated files (`src/variables.css`, `src/brands/*.css`, `tailwind.css`).

## License

This project is licensed under the MIT License.
