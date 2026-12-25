# Component audit: Comet UI against shadcn/ui

Checked on 25 December 2026 against the [official shadcn/ui components](https://ui.shadcn.com/docs/components), default style. Common components were measured in the browser on their documentation pages. The rest were read from the published component source. [shadcndashboard.dev](https://shadcndashboard.dev/components) was used as a cross-check.

## What was wrong

- **Too big.** Buttons and inputs were 40px where shadcn uses 32px. Dialogs had 32px of padding instead of 16px, code boxes were 48 × 56px instead of 32 × 32px, and the page header was 72px.
- **Uneven.** Menu items were about 40px high in one menu and 37px in another. Close buttons, day cells and page numbers each had their own size.
- **Missing sizes.** There was no icon-only button, no extra small button and no small avatar.
- **Odd details.** Buttons jumped up on hover, and some labels were in capitals.

## The rules

1. **Four control heights:** 24, 28, 32 and 36px. 32px is the default for anything you click or type in. It comes from one token, `--cu-h-btn`.
2. **Two text sizes in controls:** 14px, and 12px for labels, badges and hints. Weight 500 marks a title or a control, 400 everything else.
3. **Icons are 16px** in controls, 14px in small buttons and 12px in extra small buttons and badges.
4. **Panels have 16px inside.** Menus have 4px around the list, and each item is 28px high.
5. **Gaps:** 6px between an icon and its text, 8px inside a group, 16px between groups.
6. **Radius follows the brand.** Small parts use 0.6 to 0.8 of it, controls use it as is, panels use 1.4 times.
7. **Press, not lift.** A button moves down 1px while pressed. Only `.cu-card-interactive` lifts on hover.

## Where Comet UI differs on purpose

- **Input text is 16px below 48rem.** At 14px, iOS zooms the page when the field gets focus.
- **Badges, buttons and inputs keep a visible border.** Comet's neutral brand needs it for contrast.
- **Table cells have 12px at the sides** instead of 8px, because Comet tables sit inside a bordered box.
- **The switch thumb is 14px, not 16px,** to keep an even 2px gap.
- **Colours stay Comet's.** Only size, spacing and type follow shadcn.

## Existing components

| Component | Before | Now | shadcn |
|---|---|---|---|
| Button | 40px, 16px sides | 32px, 10px sides | 32px, 10px |
| Button, small | 32px | 28px | 28px |
| Button, large | 48px, 24px sides | 36px, 14px sides | 36px, 10px |
| Button, extra small / icon / link | none | 24px / square / link | same |
| Input, select, combobox | 40px | 32px | 32px |
| Textarea | 100px minimum | 64px minimum | 64px |
| Label | grey, 8px below | text colour, 8px below | text colour, 8px |
| Checkbox | 18px | 16px | 16px |
| Radio | 16px | 16px | 16px |
| Switch | 40 × 22px | 32 × 18px | 32 × 18px |
| Badge | by padding | 20px | 20px |
| Avatar | 40px | 32px, plus 24 and 40px | 32, 24, 40px |
| Kbd | 24px | 20px | 20px |
| Progress | 8px | 4px, plus 2 and 8px | 4px |
| Spinner | 20px | 16px | 16px |
| Tooltip | 8px 12px | 6px 12px, also on focus | 6px 12px |
| Accordion row | 16px above and below | 10px | 10px |
| Alert | 16px padding, 16px gap | 8px 10px, 8px gap | 8px 10px, 8px |
| Breadcrumb gap | 4px plus margins | 6px | 6px |
| Card | 24px | 16px, small 12px | 16px, small 12px |
| Menu item | about 40px | 28px | 28px |
| Datepicker day | about 36px | 28px | 28px |
| Empty state | 48px padding, 48px icon | 24px, 32px icon | 24px, 32px |
| Code input (OTP) | 48 × 56px | 32 × 32px | 32 × 32px |
| Quantity input | 40px | 32px | no equivalent |
| Radio card | 16px | 10px | 10px |
| Segmented control | 4px track | 3px track | 3px |
| Pagination | 32px, 4px gap | 32px, 2px gap | 32px, 2px |
| Tabs | 8px 16px | 6px 10px, pills 32px high | 32px high |
| Table head / cell | 12px 16px | 40px high / 8px 12px | 40px / 8px |
| Dialog | 448px wide, 32px padding | 384px, 16px | 384px, 16px |
| Drawer | 416px, 24px padding | 384px, 16px | 384px, 16px |
| Toast | 16px | 12px | 16px |
| Sidebar | 280px, links about 37px | 256px, links 32px | 256px, links 32px |
| Page header | 72px | 56px | no fixed size |

## New components

| Component | Notes |
|---|---|
| Popover | Native popover, so a card or table never cuts it off. Flips when there is no room |
| Hover card | No script. Opens after a short delay |
| Context menu, Menubar | Share one menu surface and the dropdown items |
| Command | Search with arrows and Enter, opens with Ctrl+K or ⌘K |
| Alert dialog | A dialog variant that ignores clicks outside |
| Slider | A native range input |
| Toggle, Toggle group | Single or multiple choice, 28, 32 or 36px, optionally joined |
| Item | One row of media, text and actions |
| Collapsible | Native `<details>` |
| Scroll area | Native scrolling with a thin scrollbar |
| Stepper | Not in shadcn. Includes small segments for a table cell |
| Chart | Columns, donut and legend in plain HTML. Five colours checked for colour blindness in both themes. `.cu-chart` gives the same colours to TanStack Charts, which is optional |
| Navigation menu | 32px triggers, wide panels |
| Carousel | CSS scroll snap, 32px buttons |
| Resizable | Drag or arrow keys |
| Calendar, Code block | Inline datepicker; code with a copy button |
| Split button | Not in shadcn as its own component. Two buttons of the same variant, with the shared menu |
| Chip | Not in shadcn. 28px high, small 24px |
| Media card | Not in shadcn. 14px title, 12px details, actions on hover or focus |
| Masonry grid | Not in shadcn. Keeps the HTML order |
| Chat set | Bubble, message, attachment, marker, trace, message scroller, questionnaire |

Existing components also gained parts: card header, title, action and footer, a brand card, avatar sizes and groups, soft warning and danger badges, a menu label and shortcut, and a sidebar that collapses to icons.

## Where these came from

The branch `shadcn-parity` had its own versions of most new components. The two sets were combined on 26 December 2026. Popover, hover card, context menu, toggle, menubar, navigation menu, carousel, resizable, calendar, code block, the chat set, the TanStack Charts wrapper and right-to-left support come from that branch, resized to the rules above. The rest was kept from the audit.
