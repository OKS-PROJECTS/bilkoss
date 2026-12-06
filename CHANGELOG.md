# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> Requires oks-ui ^1.7.0

## [Unreleased]

## [1.1.4] — 2026-12-06

### Changed

- Updated to oks-ui `^1.7.0` (from `^1.6.0`).

## [1.1.3] — 2026-11-10

### Changed

- Updated to oks-ui `^1.6.0` (from `^1.3.2`).

## [1.1.2] — 2026-10-04

### Changed

- **Updated to oks-ui 1.3.2.** Brings the WCAG-AA colour work from 1.2 and the 1.3.2 contrast fix for muted text.
- The dark theme now mirrors the blue, green, amber and red ramps, as oks-ui 1.2+ expects, so solid buttons,
  avatars and chips keep readable labels in dark mode.

### Fixed

- **Text contrast meets 4.5:1 in both themes** (axe: 2,261 failures in light and 1,395 in dark across 153
  screens, now none outside oks-ui's own demo output). Muted and subtle text, the sidebar's section headings, the
  status colours and the primary colour used as text were all lifted.
- Standalone pages (sign in, sign up, errors, maintenance) have a `<main>` landmark; the sidebar and the header
  quick links are named navigation landmarks.
- Card titles are `h2`, so heading order under each page title is no longer skipped.
- The PIN field has a label, the chat thread can be scrolled with the keyboard, and the gallery labels are readable.

## [1.1.1] — 2026-09-01

### Changed

- Bumped oks-ui `^1.1.1` → `^1.1.2`.

### Removed

- The last CSS override — the `Button variant="bordered"/"ghost"` default-tone
  contrast patch. oks-ui 1.1.2 lifts the low-emphasis default tone to
  `--oks-color-default-700` in both themes, so `src/styles/theme.css` now carries
  only design bridges (`.oksCard` shadow, `.oksChart` frame reset, the header
  search pill), no bug patches.

### Fixed

- The dark-mode brand-ramp override in `theme.css` is back to a plain `:root`
  selector — oks-ui 1.1.2 wraps its own token blocks in `:where()` (zero
  specificity), so consumer overrides win in both themes without the widened
  selector.
- Upstream in oks-ui 1.1.2 (no template change): `SwitchField` no longer emits a
  React controlled/uncontrolled `console.error`; clicking a `Table` sort header
  on a wide horizontally-scrolling table no longer scroll-jumps the container.

## [1.1.0] — 2026-09-01

### Changed

- Adopted the data-display, navigation and layout components that shipped in
  oks-ui 1.1. The `src/Components/ui/` layer now delegates to the real
  primitives — `Surface`→`Card`, `DataTable`→`Table`, `Pagination`→`Pagination`,
  `StatGroup`→`StatGroup`, `Accordion`→`Accordion`, `Timeline`→`Timeline`,
  `BoardView`→`Board`, `SegmentedControl`→`SegmentedControl`,
  `MeterList`/`Meter`→`Progress`, `Skeleton`→`Skeleton`, `EmptyState`→`EmptyState`,
  `Breadcrumbs`→`Breadcrumbs` — keeping every wrapper's props, so no page changed.
- `DonutCard` moved back onto `<Chart type="donut">` (with `pie.renderCenter` for
  the centre label) now that the chart stage-width bug is fixed upstream.
- `ChartCard` hides the Y axis with the documented `{ hide: true }`.

### Added

- Component Gallery: live examples of `Card` / `Stat` / `Progress` /
  `CircularProgress` / `Skeleton` / `EmptyState`, `Breadcrumbs` /
  `SegmentedControl` / `Accordion` / `Timeline` / `Nav` / `CommandPalette` (⌘K),
  and `Calendar` / `SplitLayout` / `Message` / a donut `Chart`.

### Fixed

- Dark mode: brand palette ramps for the `secondary` / `success` / `warning` /
  `danger` / `info` roles now hold in dark (oks-ui re-declares its palette under
  `:root[data-theme="dark"]` at a specificity that beat the plain-`:root`
  overrides — the overrides now match that specificity). Progress bars, chips and
  chart series render in brand colours in both themes.

### Removed

- The `Tabs variant="solid"` dark-track CSS patch (real `SegmentedControl` now).
- The `.donut-no-center` CSS patch (real `pie.renderCenter` slot now).

## [1.0.0] — 2026-08-29

### Added

- Vite + React 19 scaffold, Tailwind v4 (layout only), react-router-dom v7, oxlint.
- Design-token layer (`src/styles/theme.css`) — brand ramp, semantic roles, the
  `--app-*` semantic layer, full light + dark themes, and the global oks-ui patches.
- App shell — recursive collapsible sidebar, header control cluster, inner layout
  frame with a mobile drawer and scroll-to-top on navigation.
- `src/Components/ui/` composition layer, built entirely from oks-ui primitives:
  Surface / CardHeader / Panel, DataTable, Pagination, TableToolbar, SearchInput,
  Stat / StatGroup / KpiCard, StatusChip / TrendChip, EntityCell, ChartCard,
  DonutCard, SegmentedControl, Accordion, Timeline / ActivityFeed, MeterList,
  BoardView, EmptyState, Skeleton, PageHeader / Breadcrumbs.
- Config-driven archetypes: ListPage, FormPage, DetailPage, SettingsPage,
  BoardPage, ReportPage — one config object per screen.
- Five dashboards (eCommerce, Analytics, CRM, Finance, Projects).
- Deep app pages: Chat, Email (3-pane), Calendar, Contacts, File Manager,
  Projects (grid / list / kanban / team board / activity), Tasks, Blog, Forum,
  Social feed, AI assistant, Todo, Pin board, Permissions matrix.
- Component gallery + kitchen sink covering the full oks-ui surface.
- Content pages: Pricing, FAQ, Timeline, Gallery, About, Contact, Privacy,
  Terms, Sitemap, Search results, Profile, Empty page.
- Split-screen authentication (Sign in / up, Reset / New password, 2FA, Lock,
  Success, PIN) and standalone error pages (400 / 401 / 403 / 404 / 408 / 500 /
  Maintenance).
- Every `NAV_ROUTES` entry resolves to a real, working page.
