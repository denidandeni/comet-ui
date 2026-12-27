# Changelog

Versions follow semantic versioning. A deprecated name stays as an alias for at least one minor release before it is removed, and every release gets an entry here.

## Unreleased

Sizes now follow shadcn/ui. The rules and every old and new size are in `docs/component-audit.md`.

### Added
- **Components:** Popover, Hover card, Context menu, Command palette, Alert dialog, Slider, Toggle and Toggle group, Item, Collapsible, Scroll area, Stepper, Chart (columns, donut, legend), Code block, Calendar (inline datepicker), Menubar, Navigation menu, Carousel, Resizable panels.
- **Chat components:** Bubble, Message, Attachment, Marker, Trace, Message scroller (`CometUI.scroller()`) and Questionnaire.
- **TanStack Charts:** `.cu-chart` themes `@tanstack/charts`, an optional peer dependency that is never bundled.
- **Right-to-left:** set `dir="rtl"` on any element. Arrow keys in tabs, carousel, menubar and resizable follow it.
- **Utilities:** `.cu-shimmer`, `.cu-scroll-fade`, `.cu-scroll-fade-x`.
- **Button:** `cu-btn-xs`, `cu-btn-icon`, `cu-btn-link`.
- **Card:** `cu-card-header`, `-title`, `-description`, `-action`, `-footer`, `cu-card-sm`, `cu-card-brand`.
- **Others:** avatar sizes and `cu-avatar-group`, `cu-badge-warning`, `cu-badge-danger`, `cu-dropdown-label`, `cu-dropdown-shortcut`, `cu-dialog-title`, `cu-dialog-description`, `cu-dialog-lg`, `cu-tooltip-end`.
- **App shell:** `cu-app-shell-inset` puts the content on a raised panel, and `data-cu-shell-collapse` shrinks the sidebar to icons.
- **Templates:** `cu-shell-glass` (floating frosted glass sidebar + flat rounded content panel with collapsible icon rail and user role footer) and `dashboard.css` (`cu-page-header`, `cu-period-bar`, interactive `cu-kpi-card`, flat `cu-table-flat`, `cu-status-inline`, `cu-activity-list`, floating seamless `cu-sidesheet`, and vertical `cu-dialog-seamless`), plus a live interactive example at `docs/examples/dashboard-modern.html`.
- **Segmented control:** `.cu-segmented-btn` supports `<button role="tab">` items alongside radio inputs at uniform 14px (`--cu-text-sm`) typography.
- **Tokens:** `--cu-chart-1` to `--cu-chart-5`, checked for contrast and colour blindness in light and dark.
- **comet.js:** popover placement, menu keyboard navigation, `data-cu-copy`, `data-cu-hotkey`, and the events `cu:toggle`, `cu:select`, `cu:command`, `cu:slide`, `cu:resize`, `cu:copy`, `cu:question`, `cu:questionnaire`.
- **Docs site:** `npm run deploy:docs` publishes it to Cloudflare (`wrangler.jsonc`).
- **Docs:** Sizing page, a shadcn/ui coverage page, a section for each new component and a Sertifika dashboard example.
- **Docs:** optional example `docs/examples/tanstack-table.html` showing `@tanstack/table-core` (sorting, global filter, pagination) rendered with Comet table markup. The package stays out of the core, which keeps no dependencies.
- **Typeset:** `cu-typeset` styles plain HTML and rendered markdown inside one container, modelled on shadcn/typeset. Three values tune it (`--cu-typeset-size`, `--cu-typeset-leading`, `--cu-typeset-flow`), with presets `-docs`, `-chat`, `-compact`, `-reading`, plus `cu-typeset-scroll` for wide tables and `cu-not-typeset` to opt out.

### Changed
- **Sizes, visible in every project:** `--cu-h-btn` is 32px (was 40px), `--cu-h-header` 56px (was 72px), `--cu-w-sidebar` 256px (was 280px). Padding is smaller in cards, dialogs, drawers, menus, tables, alerts and fields. To keep the old control height, set `--cu-h-btn: 2.5rem`.
- **Large radius** is 1.4 times the brand radius (was 1.6).
- **Buttons** no longer lift on hover. They move down 1px while pressed.
- **Tooltip** also opens on keyboard focus.
- **Button:** text is 14px, medium weight, 20px line height in every size (was 16px bold; 12px small, 18px large).
- **Headings and text:** sizes now match shadcn. `cu-h1` 28px (was 32px), `cu-h2` 20px (was 24px), `cu-h3` 18px, all weight 600 with normal letter spacing (were 800 and 700). `cu-paragraph` line height is 1.75.
- **Component text:** sizes and weights now match shadcn: 14px for controls, menus, accordions, table headers and hints; weight 500 for labels, tabs, badges and titles inside components, 600 for drawer titles and stat values. Badges and sidebar group labels are no longer uppercase. Input, select and textarea text is 16px below 48rem, which stops iOS zooming in on focus.

- **CSS directions:** `margin-left`, `padding-right` and the like are now logical properties in every component. Nothing changes in left-to-right pages.

### Fixed
- **Password toggle** also swaps a Lucide eye icon, and sets `aria-pressed` and its label.
- **Docs icons:** the pages used Lucide icon names but never loaded Lucide, so no icon was drawn.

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
