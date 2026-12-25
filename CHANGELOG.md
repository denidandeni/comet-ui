# Changelog

Versions follow semantic versioning. A deprecated name stays as an alias for at least one minor release before it is removed, and every release gets an entry here.

## Unreleased

### Added
- **Docs:** optional example `docs/examples/tanstack-table.html` showing `@tanstack/table-core` (sorting, global filter, pagination) rendered with Comet table markup. The package stays out of the core, which keeps no dependencies.
- **Typeset:** `cu-typeset` styles plain HTML and rendered markdown inside one container, modelled on shadcn/typeset. Three values tune it (`--cu-typeset-size`, `--cu-typeset-leading`, `--cu-typeset-flow`), with presets `-docs`, `-chat`, `-compact`, `-reading`, plus `cu-typeset-scroll` for wide tables and `cu-not-typeset` to opt out.

### Changed
- **Button:** text is 14px, medium weight, 20px line height in every size (was 16px bold; 12px small, 18px large). Small buttons have 12px side padding.
- **Headings and text:** sizes now match shadcn. `cu-h1` 28px (was 32px), `cu-h2` 20px (was 24px), `cu-h3` 18px, all weight 600 with normal letter spacing (were 800 and 700). `cu-paragraph` line height is 1.75.
- **Component text:** sizes and weights now match shadcn: 14px for controls, menus, accordions, table headers and hints; weight 500 for labels, tabs, badges and titles inside components, 600 for drawer titles and stat values. Badges and sidebar group labels are no longer uppercase. Input, select and textarea text is 16px below 48rem, which stops iOS zooming in on focus.

## 1.2.0

### Added
- **Templates:** `cu-app-shell` (sidebar, header, content; sidebar becomes off-canvas below 48rem), `cu-auth`, `cu-settings`.
- **Components:** Tabs, Sidebar, Field, Kbd.
- **comet.js:** tabs (arrow keys, Home, End, roving tabindex), OTP input (auto-advance, backspace, paste), app shell toggle.
- **Build:** `npm run build` writes `dist/` (`comet.css`, `comet.min.css`, `core.min.css`, `components.min.css`, `brands/*.css`, `comet.js`, `comet.min.js`). The foundation file has a 30 kB budget checked by `npm test`.
- **CLI:** `comet-ui brand create` and `comet-ui brand build` make a new brand from one colour, with contrast checks.
- **Package:** `exports` map with subpaths, `bin`, `llms.txt` generated from the tokens and component headers.
- **Docs:** every example has Preview and Code tabs with a Copy button. KAI Fuelguard dashboard, auth and settings example pages.

### Changed
- `docs/` auth example replaced by the `cu-auth` template page.
- Brand CSS generation and contrast checks are shared between the build, the lint script and the CLI.

## 1.1.0

### Added
- Three-tier design tokens (primitive, semantic with light and dark, brand) generated from `tokens/*.json`; brands `neutral` (default, black and white), `comet`, `ocean`.
- Tailwind v4 preset (`tailwind.css`) and Figma variables JSON, generated from the same tokens.
- CSS layers (`cu.tokens`, `cu.base`, `cu.components`, `cu.utilities`); atomic folders `src/atoms`, `src/molecules`, `src/organisms`.
- Components: Checkbox, Spinner, Skeleton, Progress, Searchbar, Quantity input, File upload, Datepicker, Alert, Empty state, Stats card, Drawer, Toast, Data table (sort, filter, paginate).
- `comet.js` behaviour layer (no dependencies). Dialog and Drawer use native `<dialog>`; toasts use the popover API.
- Focus-visible, disabled and invalid states; mobile topbar; mobile-first responsive utilities.
- Lint scripts: undefined CSS variables and classes, brand key parity, WCAG contrast per brand and theme.

### Deprecated
- `src/legacy.css` and the v1.0.0 token names (`--cu-neutral-*`, `--cu-bdr`, `--cu-danger`...). They follow the active theme. Removal is planned for 2.0.0.

## 1.0.0
- First release: plain CSS components and a documentation page.
