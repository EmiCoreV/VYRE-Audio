# VYRE Audio — Community Theme SDK v1

Standalone authoring reference for the current VYRE Audio desktop implementation, Theme SDK v1. The manifest, examples, full selector and token catalog, presentation rules and diagnostics are included below.


This guide describes the desktop host's current theme API, not standalone HTML skins. A theme rearranges and styles real host components. It cannot replace the application, add executable UI or change DSP, plugin behavior, official branding text, version or copyright. Changes apply to the host UI; the app icon is independent of the selected theme.

## Contents

- [Installation](#installation)
- [Minimal manifest and stylesheet](#minimal-manifest-and-stylesheet)
- [Manifest and layout field reference](#manifest-and-layout-field-reference)
- [Assets and fonts](#assets-and-fonts)
- [Components, pages and layout](#components-pages-and-layout)
- [Current host surfaces](#current-host-surfaces)
- [Final Curves and calibration interaction](#final-curves-and-calibration-interaction)
- [Design token defaults](#design-token-defaults)
- [Sandboxed layout.js](#sandboxed-layoutjs)
- [CSS and floating/dock layouts](#css-and-floatingdock-layouts)
- [Motion limits](#motion-limits)
- [Selector, semantic-part and token catalog](#selector-semantic-part-and-token-catalog)
- [Theme presentation visibility](#theme-presentation-visibility)
- [Theme presentation validation diagnostics](#theme-presentation-validation-diagnostics)

## Installation

Open **App Settings → Appearance → Open theme folder**, create a direct child folder and put `theme.json` there. The directory is `userData/themes` (normally `~/Library/Application Support/VYRE Audio/themes` on macOS; on Windows use the folder opened by the app). Choose **Refresh themes**, then select the theme in Appearance. Changes require another refresh. The selected theme persists; an invalid or removed theme falls back to Aurora. Neon Mirage is the fresh-install default, while Aurora remains the technical fallback. Do not distribute `node_modules` or require a local server.

## Minimal manifest and stylesheet

`theme.json` (all fields shown here are required):

```json
{
  "format": "vyre-theme",
  "apiVersion": 1,
  "id": "my-theme",
  "name": "My Theme",
  "version": "1.0.0",
  "author": "Example Author",
  "description": "A restrained community theme.",
  "palette": {
    "background": "#10141d",
    "surface": "#1a202a",
    "ink": "#f5efdf",
    "muted": "#b6ad9b",
    "accent": "#e3c07d",
    "secondary": "#b482d6",
    "line": "#766b60"
  },
  "layout": {
    "navigation": "vertical",
    "overviewOrder": ["hero", "summary", "progress"],
    "corners": "round",
    "typeface": "system"
  }
}
```

Optional `style.css`:

```css
.nav { border-radius: 10px; color: #f5efdf; }
.nav:hover { background-color: #2d3745; }
.metric { border-color: #766b60; }
@media (max-width: 1100px) { .metric { padding: 12px; } }
```

IDs are lowercase ASCII letters, digits and hyphens, 1–48 characters and start with a letter or digit. Version must be `major.minor.patch` with an optional prerelease. Name, author and version are nonempty and at most 80 characters; description at most 300; control characters and unknown manifest fields are rejected. Seven palette values must be six-digit hex colors. `ink` must contrast against both `surface` and `background` by at least 3:1; additional live checks apply. `layout` can be supplied in `layout.json` instead of inline.

The complete accepted top-level field set is `format`, `apiVersion`, `id`, `name`, `version`, `author`, `description`, `palette`, `layout`, `fonts`, `roomModels`. The `layout` keys are `navigation`, `overviewOrder`, `corners`, `typeface`, `sidebar`, `cardOrder`, `settingsOrder`, `importPosition`, `regions`, `reorders`, `moves`, `brandingPosition`, `brandingLayout`, `containers`, `navigationGroups`, `pages`, `surfaceGrids`. Unknown keys are rejected. `navigation` is `vertical` or `horizontal`; `corners` is `round` or `square`; `typeface` is `system`, `serif`, `mono` or `custom`; `overviewOrder` is a permutation of `hero`, `summary`, `progress`. `sidebar` is `left`/`right`; `importPosition` is `normal`/`first`; `cardOrder` is a permutation of `receiver`, `measurement`, `target`, `microphone`. `settingsOrder` still parses as a permutation of `measurement`, `target`, `microphone`, `advanced` but does not change the host's fixed calibration-settings order. Defaults and richer complete examples are in `examples/Obsidian Wave` and `examples/Ion Atlas` in the source distribution.

## Manifest and layout field reference

The manifest has exactly `format`, `apiVersion`, `id`, `name`, `version`, `author`, `description`, `palette`, `layout` and optional `fonts` and `roomModels`. `format` is `vyre-theme`, `apiVersion` is `1`. The ID is 1–48 lowercase ASCII letters, digits and hyphens, beginning with a letter or digit. Name, author and version are nonempty strings of at most 80 characters, and description is at most 300. C0 control characters are rejected. Version uses three numeric components and can have a prerelease suffix. The seven palette keys shown above are required and accept six-digit hex colors. Ink must meet 3:1 contrast against both background and surface in manifest validation. Actual controls are checked again after the stylesheet is applied.

| Layout field | Accepted values and defaults |
| --- | --- |
| `navigation`, `corners`, `typeface` | Required. `vertical`/ `horizontal`, `round`/ `square` and `system`/ `serif`/ `mono`/ `custom`, respectively. |
| `overviewOrder` | Required permutation of `hero`, `summary`, `progress`. |
| `sidebar`, `importPosition` | Optional. Vertical sidebar is `left` by default, or `right`. Import placement is `normal` by default, or `first`. |
| `cardOrder` | Optional permutation of `receiver`, `measurement`, `target`, `microphone`. That is also the default order. |
| `settingsOrder` | Accepted legacy permutation of `measurement`, `target`, `microphone`, `advanced`. The current calibration settings keep their native order. |
| `regions` | Explicit nested layout trees for the existing named regions. A missing entry preserves that region; every named slot is mandatory in a provided entry. |
| `pages` or `navigationGroups` | Up to six entries in either alternative, preserving the four required navigation views exactly once; legacy system and export entries are optional. Page IDs use `theme-page-` plus 1–48 lowercase letters, digits or hyphens; labels are nonempty and at most 60 characters. Group/item shape is `{label,items:[{view,label}]}`; page shape is `{id,label,views}`. |
| `containers`, `moves`, `reorders` | Approved container declarations, real-node moves and sibling reorder lists. An explicit `optional:true` move can wait for a dynamic node; an unavailable required move fails. |
| `brandingPosition` or `brandingLayout` | Optional approved placement of the original brand group; see the branding rules below. |

Folder themes may put the layout object in `layout.json` instead of `theme.json`. Use exactly one declaration. For palette-only distribution, name the standalone file exactly `<id>.vyre-theme.json`. There is no theme-supplied scaling setting. Users choose 50%, 75%, 100%, 125%, 150%, 175% or 200% in App Settings. Design responsively at each scale and for both sidebar sides.

### Accessible graph display

Users can enable color-blind friendly graph colors in Appearance. The host sets `data-colorblind` on the root element and supplies a distinct palette and line patterns for Acoustic Studio and generated reports. Keep graph backgrounds sufficiently dark and preserve line visibility; this preference does not change calibration or exported filters.

### Optional startup animation

Folder themes may include a `startup.gif` beside `theme.json`. VYRE displays it once when the application starts; no manifest field is needed. The GIF may be up to 8 MiB, 1920 × 1080 pixels, 150 frames and five seconds long. Its loop extensions are removed by the host, so looping GIFs also play only once. The image is contained within the startup window; include any desired background and text in the GIF itself. Invalid, missing or unsupported GIFs fall back to VYRE's normal startup animation without disabling the theme. Standalone JSON themes do not carry startup media. No scripts, external resources or audio are supported.

## Assets and fonts

Optional folder files are `style.css`, `layout.js`, `assets/` and `fonts/`. Manifest, layout, program, CSS, image and font files are each bounded to 64 MiB (67,108,864 bytes). A standalone declarative `<id>.vyre-theme.json` is also recognized; custom fonts require a folder. At most 128 themes and 3 GiB of encoded theme catalog data are accepted; each theme has a 1536 MiB encoded budget. CSS is also limited to 67,108,864 JavaScript characters. Local asset paths must have the form `assets/name.png`, `.jpg`, `.jpeg`, `.webp` or `.svg` with a simple ASCII filename; no nested asset paths, symlinks or external URLs. There are at most 64 image references and 384 MiB of resolved CSS resources, including embedded image data; the compiled CSS has the same 384 MiB character limit. SVG is restricted to validated static geometric markup; scripts, external references and arbitrary SVG are rejected. Up to eight WOFF2 fonts can be declared, each at most 64 MiB and at most 768 MiB encoded total (the WOFF2 declared uncompressed size is limited to 512 MiB), with distinct weights 100–900 in steps of 100:

```json
{
"fonts": [
  {"file":"fonts/regular.woff2","weight":400},
  {"file":"fonts/bold.woff2","weight":700}
]
}
```

`layout.typeface: "custom"` uses `VyreCommunityFont`. When `typeface` is `custom` and `fonts` is omitted, `fonts/theme.woff2` is required as the weight-400 fallback. Supply appropriate redistribution licenses for any assets and fonts. Symlinks, malformed font data and path traversal fail validation. Validation is not a guarantee against image/font decoder vulnerabilities.

## Components, pages and layout

The component registry exposes existing DOM IDs and `data-vyre-component` identifiers. Dynamic controls use semantic keys where available; anonymous IDs may change when host structure changes, and ambiguous identities cannot be moved individually. Inspect the `api.components` snapshot in a layout program. Core navigation views are `overview`, `calibration`, `target` and `run`; Final Curves remains reachable through the native calibration flow. The System Overview host view is not a sidebar entry. Useful host IDs include `view-overview`, `view-calibration`, `view-target`, `view-system`, `view-run`, `advancedOptions`, `crossoverRangeList`, `peqWorkbench`, `peqImportButton`, and `vyreWorkflowTab-*`. Plugin settings and other dynamic components are registered as they appear; do not assume an unkeyed anonymous ID remains stable.

`layout.navigationGroups` groups and relabels the existing host navigation buttons. Each required view must occur exactly once. Alternatively, `layout.pages` combines complete existing views, and each page's first view supplies the real navigation button. The obsolete `system` and `export` navigation entries remain optional for legacy manifests and are ignored when absent from the current desktop host. These features cannot be combined. Other buttons are hidden only when their entire views remain accessible on a grouped page; arbitrary hiding or duplicate fake buttons is forbidden.

`layout.regions` can arrange the required slots in `row`, `column` and `grid` containers. Region → required slots:

- `overview`: `header`, `hero`, `session-title`, `cards`, `progress`.
- `overview-controls`: `tag`, `headline`, `description`, `import`, `new-project`, `input`, `error`.
- `target`: `header`, `modes`, `status`, `studio`.
- `system`: `header`, `overview`; `results`: `header`, `empty`, `curves`.
- `run`: `header`, `progress`. A legacy `export` region is accepted but ignored because its page was removed.

Each required slot must occur exactly once. Trees allow at most 80 nodes, depth eight, 20 children per container, grid columns 1–4 and gap 0–40 px. Up to 128 containers, 512 moves and 32 reorder lists are accepted; each reorder list contains 2–20 unique IDs. Legacy `calibration` and `export` regions may be accepted in the manifest but are not applied; report actions are in Calibration. Calibration setting cards can instead be arranged with the separately validated `calibration-settings` surface grid described below. `layout.containers` creates empty host-approved containers, `layout.moves` moves real registered nodes, and `layout.reorders` reorders siblings. Example layout fragment:

```json
{
  "containers": [{"id":"theme-system-tools","into":"view-system","direction":"column"}],
  "moves": [{"id":"peqImportButton","into":"theme-system-tools","optional":true}]
}
```

The host restores moved nodes on theme changes and rebinds eligible dynamic replacements. Moves are rejected when they break implicit labels, forms, modal boundaries, event handlers or control reachability; moving a whole functional group is safer. Existing handlers stay host-owned; component IDs and action metadata do not grant an API to invoke host actions. Some event mediation is deliberately conservative and not a full emulation of the original DOM event path.

Official brand, version and copyright are protected host nodes. Approved `brandingLayout` moves the whole brand group plus the existing version and copyright; it cannot rewrite them. Titlebar and window controls stay protected. `brandingPosition` may be `top` or `bottom`. Alternatively, `brandingLayout` has `{into,direction,order}`: `direction` is `row`/`column`; `order` is a permutation of `brand`, `version`, `copyright`; `into` is `rail-top`, `rail-bottom`, `topbar` or an empty theme container directly in `branding-rail`/`branding-topbar`. It cannot be combined with `brandingPosition`. The host checks visibility, overlap and clipping, and restores original nodes on a theme change. In built-in dock layouts, the scrollable workspace ends above the fixed footer branding while the theme background continues behind it to the window edge. The dock and other controls retain their own surfaces. Theme backgrounds should not rely on an opaque full-width footer strip.

### Current desktop navigation compatibility

The manifest requires `overview`, `calibration`, `target` and `run` for `layout.pages` and `layout.navigationGroups`; legacy `system` and `export` declarations remain optional. The current desktop sidebar exposes `overview`, `calibration`, `target` and `run` as its native Calibration entries. Final Curves is reached through the Calibration workflow. When a legacy declaration includes `system` or `export` but the corresponding host navigation button is absent, those entries are omitted at application time; groups or pages left empty are omitted as well. Existing buttons must still all be present in the declaration, and other missing views remain errors. No replacement navigation action is invented. On a host that still supplies those legacy buttons, the original entries continue to apply. CSS, sidebar direction and supported host layouts work independently.

### Start and compatibility layout

The Start page presents three large host-owned cards: Load ADY, Take Measurements and New Project. New Project remains visible but disabled until an ADY or completed measurement is loaded; plugin-owned ADY projects are supported. Busy and import restrictions remain host-controlled. The old workflow strip, Quick Start Guide and Review Final Curves action are not shown on Start. Legacy overview nodes and `overview-controls/new-project` remain present for existing theme layouts; `#newProject` and `#vyreLoadCalibration` remain eligible for compatible sibling `layout.reorders`. Existing slot names, IDs, manifests and reorder validation are unchanged. The session-title and cards are hidden on Start; their live Calibration-page copies are synchronized by the host. Obsidian Wave and Ion Atlas do not require manifest migration.

### Additive visual roles

Use `[data-vyre-theme-role~="name"]` for the additive, space-separated visual roles below. A node may have several roles; its existing exact `[data-vyre-theme-part="…"]` value and component identity remain unchanged. Roles identify styling targets, not new layout slots, move permissions or interactions. Dynamic elements only exist while their host creates them.

| Role | Surface |
| --- | --- |
| `start-action-area` | Start action-card container |
| `start-action-card` | Start action card, including New Project |
| `start-action-icon`, `start-action-description`, `start-action-arrow` | Card icon, description and arrow |
| `start-new-project` | New Project control |
| `start-workflow` | Legacy workflow strip retained hidden; no longer displayed on Start |
| `experience-mode-cards`, `experience-mode-card`, `experience-mode-content` | Experience Mode group, choice and visual content |
| `settings-disclosure`, `settings-disclosure-heading`, `settings-disclosure-status` | Settings disclosure, heading and dynamic status |
| `guided-plugin-settings` | Guided Mode Plugin Settings disclosure |
| `result-actions`, `result-primary-actions`, `result-calibration-actions` | Export panel, AVR/ADY controls and Calibration action row |
| `acoustic-peq-legend`, `acoustic-peq-marker`, `acoustic-peq-count` | PEQ legend, marker and pending count |
| `guided-navigation-target` | Target Curve Studio navigation button |
| `guide-card`, `guide-outline`, `guide-heading`, `guide-title`, `guide-description`, `guide-actions`, `guide-button`, `guide-icon`, `guide-direction` | Guide visual elements; use the restricted guide part selectors below for CSS |

```css
[data-vyre-theme-role~="start-action-card"] { border-radius: 12px; }
[data-vyre-theme-role~="start-new-project"] { border-color: var(--line2); }
[data-vyre-theme-role~="experience-mode-content"] { border-color: var(--line2); }
[data-vyre-theme-role~="settings-disclosure-status"] { color: var(--muted); }
[data-vyre-theme-role~="guided-plugin-settings"] { border-color: var(--line2); }
[data-vyre-theme-role~="result-primary-actions"] { gap: 8px; }
[data-vyre-theme-role~="acoustic-peq-count"] { color: var(--muted); }
[data-vyre-theme-role~="guided-navigation-target"]:disabled { border-color: var(--line2); }
```

Guided Mode disables the Target Curve Studio navigation control and hides selected native settings. Its Plugin Settings section exists only when active plugins contribute suitable settings. Expert Mode restores the normal controls and placements. Style the actual `:disabled` state; do not override visibility or make disabled controls appear actionable. The mode can change without restarting. No internal guide-anchor attributes are public selectors.

The Settings dashboard also exposes reusable `surface-card`, `surface-heading`, `surface-icon`, and `surface-control-group` roles. `settings-dashboard-controls`, `settings-dashboard-profile-content`, and `settings-dashboard-profile-art` identify its control and profile surfaces. These are styling roles, not relocation or event APIs. Theme CSS can set `--vyre-surface-raised`, `--vyre-surface-inset`, `--vyre-surface-border`, `--vyre-accent-primary`, `--vyre-accent-ink`, `--vyre-selected-text`, `--vyre-icon-color`, `--vyre-artwork-secondary`, `--vyre-artwork-foreground`, `--vyre-surface-artwork`, `--vyre-track-background`, `--vyre-slider-fill`, and `--vyre-slider-thumb-border` on a dashboard or individual surface role. They fall back to the active theme palette. Keep selected states, checkboxes, text, and focus indicators distinguishable.

Settings card artwork uses local raster images, not the former outline masks. The integrated themes each provide their own category scenes. Folder themes may supply individual images for `settings-artwork-project`, `settings-artwork-presets`, `settings-artwork-target`, `settings-artwork-spatial`, `settings-artwork-advanced`, `settings-artwork-bass-shaker`, `settings-artwork-crossovers`, `settings-artwork-boost`, `settings-artwork-room-mode`, `settings-artwork-peq`, and `settings-artwork-plugins`. Set `--vyre-settings-card-art` to a local PNG or WebP `url(assets/name.png)`, and optionally set `--vyre-settings-card-art-size`, `--vyre-settings-card-art-position`, and `--vyre-settings-card-art-opacity`. The host caps opacity at 0.75 and fades the image toward the content for readability. Custom themes without artwork retain their own background and show no unrelated built-in image. The additive `checkbox` role covers host and plugin checkbox inputs on the supported theme surfaces, including dialogs; the existing `settings-checkbox` role remains available. Both use `--vyre-checkbox-border`, `--vyre-checkbox-background`, `--vyre-checkbox-mark`, `--vyre-checkbox-checked-border`, `--vyre-checkbox-checked-background`, `--vyre-checkbox-hover-border`, and `--vyre-checkbox-focus`. The host supplies the active theme’s checked symbol (including its original Heartbeat and Neon Mirage designs) and supports indeterminate, disabled, focus, reduced-motion and forced-colors states. Theme checkbox color tokens remain supported. Preserve visible contrast for checked, unchecked, focus, hover, and disabled states. The `settings-peq-graph` role supports `--vyre-peq-background`, `--vyre-peq-axis`, `--vyre-peq-grid`, `--vyre-peq-zero`, and `--vyre-peq-curve`; defaults follow the active palette and update when the theme changes.

```css
[data-vyre-theme-role~="settings-dashboard"] { --vyre-accent-primary: var(--cyan); }
[data-vyre-theme-role~="surface-card"] { --vyre-surface-raised: var(--surface); --vyre-surface-border: var(--line2); }
[data-vyre-theme-role~="settings-artwork-target"] { --vyre-settings-card-art: url("assets/target.png"); --vyre-settings-card-art-size: cover; --vyre-settings-card-art-position: center; }
[data-vyre-theme-role~="settings-peq-graph"] { --vyre-peq-curve: var(--cyan); --vyre-peq-grid: var(--line2); }
[data-vyre-theme-role~="settings-checkbox"] { --vyre-checkbox-mark: var(--ink); --vyre-checkbox-checked-border: var(--cyan); }
```

### Guided Experience layer

The guide is an explicitly scoped host-owned overlay, not a general body or portal CSS grant. The only guide selectors accepted for the guide layer are the exact singular selectors `[data-vyre-theme-part="guide-card"]`, `guide-outline`, `guide-heading`, `guide-title`, `guide-description`, `guide-actions`, `guide-button`, `guide-icon` and `guide-direction` (each written in the same complete attribute-selector form). They may have `:hover`, `:focus-visible` or `:disabled`. Ordinary theme CSS, including generic button rules and `data-vyre-theme-role` selectors, does not style the guide overlay. Guide nodes are style-only and cannot be moved or invoked by layouts.

Allowed declarations are `color`, `background-color`, `border-color` and individual side border colors, `border-radius`, `box-shadow`, `font-family`, `font-size`, `font-style`, `font-weight`, `line-height`, `letter-spacing`, `fill` and `stroke`. `guide-outline` accepts only `color`, border colors, `border-radius` and `box-shadow`. Existing CSS validation still applies. Geometry, positioning, transforms, visibility, pointer handling, animation, focus outline and other declarations are not released on these selectors. The host positions the card and outlines and retains interaction, focus and reduced-motion behavior. Custom, serif and mono community typefaces also apply to the guide.

```css
[data-vyre-theme-part="guide-card"] { background-color: #1a202a; border-color: #766b60; color: #f5efdf; }
[data-vyre-theme-part="guide-outline"] { border-color: #e3c07d; box-shadow: 0 0 12px #e3c07d; }
[data-vyre-theme-part="guide-button"]:focus-visible { border-color: #e3c07d; }
```

The host keeps its visible keyboard focus outline and enforces `prefers-reduced-motion`. Maintain readable contrast and do not obscure controls. These guide selectors add styling only; existing theme selectors and safety rules remain in force.

## Component snapshot

`layout.js` receives `{apiVersion:1,layout,components}`. Each row includes `id`, uppercase `type`, `view`, `label`, `state`, `interactions`, `hostAction`, `dependencies`, `required` and `protected`. New rows can also contain `part` and `styleOnly`; duplicate identities have `ambiguous:true`. A `view` is a calibration page, `navigation`, `app-settings`, `report`, `plugin`, `host`, `avr-suite`, `measurement` or `avr-upload`. The host accepts at most 4096 rows.

`state.hidden` and `state.disabled` describe the native node. Optional state includes checked/pressed/selected/expanded/busy flags, `current:"page"|"step"` and approved `status` strings. Some original controls also expose bounded `value` and `options` fields. Style-only receiver, wizard, upload and dropdown rows omit their live field values, labels and action metadata. `hostAction` metadata and interaction names describe existing controls, such as activation, change, file choice or pointer/keyboard input. They cannot invoke actions. Rows with `styleOnly`, `protected`, or uncertain identity are not safe move targets. See the [complete part catalog](#registry-parts).

## Final Curves and calibration interaction

Final Curves may offer **Coherent Sum (Phase-Aware)** for compatible measured channels. It is an optional model prediction, not a measured AVR response; unavailable cases show a reason. The automatic EQ phase is modeled and the receiver's actual filter phase is not established by the theme or preview. The existing power-sum trace remains separate. These calculations do not introduce new Theme SDK permissions or allow a theme to change DSP values.

The native plot uses `.final-trace-controls` for curve toggles and `svg[data-final-plot="response"]` for the plot; the coherent toggle has `data-trace="coherent"`. Supported speaker views may also display `.crossover-preview-controls`, including the calculated and selected crossover and the host Reset button. The draggable graph target `.crossover-drag-target` is an intentionally transparent interaction area: do not make it opaque, remove its pointer access, or obscure the graph. Changes are preview-only and do not alter calibration results or receiver exports. A report may show the coherent trace and model notes, but the live crossover drag and reset are part of the application view, not a promised report interaction.

Acoustic Studio uses `.acoustic-graph-tools`, `.acoustic-modes` and `[data-mode]` for the Response, Target Deviation and Correction controls. `[data-response-controls]`, `[data-correction-controls]` and `.final-trace-controls` contain the available curve or channel legend entries. Zoom, panning and crosshair placement use pointer interaction; retain graph hit targets and keyboard focus. `[data-graph-note]` reports clipped values in the Studio; model explanations remain in the report.

The settings gear uses `.acoustic-menu-trigger` and opens the grouped `.acoustic-menu-panel` overlay, which the host moves outside the graph card while open. Its placement, scrolling, focus and UI scaling are host-controlled. Maximize temporarily moves the same graph into `.acoustic-maximized`; it is not a separate result. Keep the graph, controls, crosshair and overlay legible without covering interaction targets. Offline reports retain their own graph controls.

Existing manual filters use `[data-peq-point]`; optional recommendations use `[data-peq-suggestion]`. `.acoustic-peq-popover` edits an existing filter. Users create PEQs in Acoustic Studio by selecting recommendations; free manual creation remains in Calibration Settings. Recommendation and filter markers must remain visually distinct and interactive. FIR preview legend labels can expose `data-preview-state="loading"`, `"ready"` or `"unavailable"`; preserve unavailable explanations and disabled states. The modeled preview is not a new calibration or a measured response.

The all-speakers overview uses `.acoustic-overview` and one graph with separately selectable channel curves on a common relative SPL reference. Its Response, Target Deviation and Correction views do not sum channels. The single-channel view retains the PEQ markers and live preview. `.acoustic-studio-status`, `#acousticCalibrationState`, `#acousticRecalculate` and `#acousticPeqPending` communicate current, pending and recalculating states. A previous calibration may remain visible after settings change, but its export and upload remain unavailable until recalculation succeeds. Do not hide, obscure or disable these host controls or their status.

Acoustic Studio uses separate host-provided trace colors for original, target, final, power sum and coherent sum. Their semantic `--acoustic-original`, `--acoustic-target`, `--acoustic-final`, `--acoustic-power` and `--acoustic-coherent` tokens incorporate the active theme; the coherent trace also uses a dashed stroke. Themes that override these tokens or graph styles must retain contrast and keep traces, labels and controls distinguishable. Display smoothing defaults to 1/24 octave; 1/48, 1/20 and psychoacoustic smoothing are also available, and a previously saved choice is retained. The HTML report uses the selected display smoothing. This display preference does not change the calibration.

Keep curve controls, graph labels, status messages and the report's diagnostic tables readable at all UI scales. Preserve existing theme validation, focus, contrast and scrolling requirements. During calibration the host blocks normal user interactions while keeping status and logs visible and scrollable; the existing `#desktopCancelNative` remains the cancellation control. Theme layouts and CSS must not hide, cover or replace it. The lock does not grant themes access to native solver state or plugin data.

## Community links and Changelog

VYRE provides two host-owned community buttons for AVS Forum and GitHub at the lower right of the application, as well as a copy inside App Settings. They use the active palette's `--surface`, `--line2`, `--ink` and `--cyan` colors. The buttons retain their host-owned destinations and accessible labels; themes must not conceal them or obstruct focus or pointer access.

The settings copy can be styled within the existing App Settings CSS scope using `.vyre-community-links`, `[data-community-link="forum"]` and `[data-community-link="github"]`. The main application copy currently lives outside the theme CSS scope, so custom CSS selectors do not directly target that copy; it follows the theme palette. Positioning and navigation remain host-owned. Both copies represent the same two actions, so avoid ID-based assumptions.

App Settings also includes `[data-settings-page="changelog"]`, `#changelogStatus`, `#changelogNotes` and `#changelogRetry`. The host loads the latest published stable GitHub release notes when this page is opened; preserve readable headings, lists, status, focus and retry controls. An unavailable connection can show an error instead of release notes. The existing Theme SDK security and layout rules remain unchanged.

## Plugin quick access

The main toolbar contains the host-owned `#desktopPluginLauncher`, which opens `#desktopPluginMenu` with registered plugin views and a link to plugin management. The launcher exposes its open state through `aria-expanded`. The host controls the menu's position, viewport bounds, scrolling and dismissal. Keep the launcher visible and accessible when arranging the topbar.

The launcher and menu use the existing `--surface`, `--line2`, `--ink`, `--muted` and `--cyan` colors. The menu is appended to the document body outside the ordinary application CSS scope; theme styles cannot directly target it through the current scoped stylesheet contract. It inherits the active palette and remains host-controlled. No new theme manifest field, layout capability or plugin access is introduced.

Plugins can also contribute host-rendered buttons to the completed calibration's existing result action bar. Their number and labels can change as plugins are enabled or disabled. Keep the existing action bar and its buttons readable, reachable and able to wrap at supported window sizes and UI scales. These buttons use the same host controls and theme rules as the existing export actions; they do not add a theme manifest field or give themes access to plugin data.

## Current host surfaces

The v1 manifest and palette are unchanged. New CSS tokens are optional, and their fallbacks preserve existing native colors, artwork and layouts. Existing left/right sidebars, horizontal navigation, grouped calibration pages, approved moves and UI scale settings retain their existing contract.

Use stable host IDs, the selectors below, or the registry's `[data-vyre-theme-part="…"]` aliases. The latter describe a visual role and may match several nodes. Dynamic controls can appear, disappear or be recreated when receiver capabilities or wizard steps change. The registry includes these rows as they appear. Prefer a part or documented selector over generated `component-…` identities.

| Surface | Selectors and state |
| --- | --- |
| Topbar | `.topbar`, `.topright`, `#headerStatus[data-state]`. The official wordmark, logo, version and copyright remain protected. Use the existing branding layout for placement. The host-displayed theme name is `#vyreThemeName`. Set its color and the topbar background/border with the dedicated tokens on the exact `.topbar` selector. |
| Main tabs | `#avrSuiteMainTabs`, `#avrSuiteTabCalibration`, `#avrSuiteTabReceiver`, and `.suite-primary-tab[aria-pressed]`. Distinguish active, inactive, hover, `:focus-visible` and applicable disabled states. The active underline defaults to the current accent. |
| AVR Suite | `#avrSuiteNavigation` and `#avrSuiteOverview[data-suite-page]`. The seven keys are `overview`, `speakers`, `amplifiers`, `audio`, `inputs-hdmi`, `general`, and `upload`. Each navigation button has an `avrSuiteNav-<key>` ID and uses `aria-current="page"` while active. Use `.suite-heading`, `.suite-grid`, `.suite-card`, `.suite-settings-card`, `.suite-field`, `.suite-setting`, and `.suite-row` for responsive layouts, typography, field appearance and active/disabled styling. |
| AVR controls and connection | `.suite-controls` for Overview and `.suite-quick-select` for the Quick Select card under General. `[data-suite-control="power"]` and `[data-suite-control="mute"]` expose `on`, `off`, or `unavailable`. Volume, Input, Speaker Preset, Dynamic EQ and Dynamic Volume use `#avrSuiteVolume`, `#avrSuiteInput`, `#avrSuiteSoundMode`, `#avrSuitePreset`, `#avrSuiteDynamicEQ`, and `#avrSuiteDynamicVolume`. `[data-suite-status]` exposes connection/operation paint states including `connected`, `disconnected`, `searching`, `connecting`, `loading`, `reconnecting`, `working`, `warning` and `error` where rendered. |
| Receivers and speaker figures | `.suite-picker`, `.avr-device-list`, `.avr-device-card[data-match]`, `.avr-device-icon`, `.avr-device-content`, `.avr-manual-connect`, `.avr-manual-row`, and `.avr-picker-empty`. The receiver illustration uses `.suite-avr svg` and `currentColor`. Speaker layouts use `.suite-speakers` and `.suite-speaker`. Configure visual colors and spacing around the graphic while preserving the host's channel positions. |
| Measurement Wizard | `#measurementWizard` contains `.measurement-head`, `.measurement-status`, `.measurement-steps`, `.measurement-content`, and `.measurement-page`. Both each step indicator and the visible page expose `data-measurement-step` with `receiver`, `setup`, `guide`, `subwoofer`, `positions`, `placement`, `measuring`, or `complete`. The active step also has `aria-current="step"`. The optional subwoofer step follows host receiver capabilities. `.measurement-status[data-state]` carries search, connection, ready, working, running, success, warning, unavailable and error states. |
| Measurement setup and guide | `.measurement-cards`, `.measurement-card`, `.measurement-panel`, `.measurement-channel-map`, `.measurement-channel-group`, and `.measurement-channel` with checked/disabled/inactive state. `.measurement-illustration[data-guide]` identifies `microphone`, `height`, `subwoofer`, `quiet`, and `positions`. Style SVG `.guide-line`, `.guide-room`, `.guide-area`, `.guide-dot`, `.guide-active`, and `.guide-number` by fill or stroke. |
| Matching, measurement and completion | `.measurement-level-panel`, `.measurement-level-number`, `.measurement-level-track[data-state]` (`waiting`, `below`, `in-range`, `above`), `.measurement-level-fill`, `.measurement-level-target`, `.measurement-level-options button[aria-pressed]`, and `.measurement-level-message`. Position count and countdown use `#measurementPositionCount`, `#measurementCountdown`, `#measurementCountdownProgress`, and `#measurementCountdownStatus`. In live measurement, `.measurement-system-item[data-state]` identifies active, done and error channels. `.measurement-actions` and the complete step contain the original ADY and continuation controls `#measurementSaveOriginal` and `#measurementContinueCalibration`. The main workflow uses `#takeMeasurement` and `#downloadOriginalAdy`. |
| Native AVR upload | `#avrUploadDialog`, `.avr-status[data-state]` for connection, readiness and transfer state, `.avr-receiver-header`, `.avr-info-grid`, `.avr-info-tile`, `.avr-details`, `.avr-preset-grid`, `.avr-preset[data-current]`, `.avr-upload-progress[data-state]` (`running`, `success`, `error`), its `progress` and `.avr-progress-percent`, and `.avr-dialog-actions`. Disabled and focus-visible controls remain host-managed during transfer. |
| Current Session and action bar | `.overview-summary-strip .metric` or `[data-vyre-theme-part="session-card"]`, `.desktop-calibration-row`, `.desktop-calibration-actions`, `#avrResultActions`, `#avrExportAdy`, `#avrUploadButton`, `.btn-primary` and `.btn-secondary-accent`. The original overview session nodes and card-order contract remain present for compatibility, but Current Session is visually hidden on Start. The Calibration page displays synchronized copies; do not assume that rearranging the hidden originals rearranges those copies. |
| App Settings and dropdowns | `#desktopSettings`, `[data-settings-page]`, `.settings-field`, `nav button[aria-selected]`. In `[data-settings-page="avr-suite"]`, use `#suitePreferredName`, `#suiteFindPreferred`, `#suiteRemovePreferred`, `#suitePreferredDevices`, `#suiteAutoConnect` and `#suiteAutoReconnect`. Style the open custom dropdown with `#vyre-select-popup` and `.vyre-select-option[aria-selected]`, `[data-active]`, or `[aria-disabled]`. |

### Overview controls, audio and asynchronous states

The Overview quick-controls card contains receiver-reported Power, Mute, Input, Sound mode, Speaker preset, Dynamic EQ and Dynamic Volume controls when available. `#avrSuiteSoundMode` is the Overview selector; the Audio page has a separate host-created Sound mode selector and does not promise a corresponding fixed ID. `.suite-sound-categories` contains the Movie, Music, Game and Pure remote-category buttons; their selection is determined by the receiver and is not exposed as a persistent `aria-pressed` state. `.suite-volume-setting`, `.suite-volume-field`, `#avrSuiteVolume`, `.suite-volume-readout` and `.suite-volume-step` identify the Overview volume slider, readout and minus/plus buttons. Use `:disabled`, `:hover` and `:focus-visible`; do not infer a direction from position or assign actions through CSS. Speaker level steppers are separate controls described below.

The Audio page can render Auro-Matic 3D Preset and Strength, Auro-3D Mode, Cinema EQ and Audio Delay as `.suite-settings-card .suite-setting` selects, alongside Audyssey controls. These fields are created only when the host can read them; actual editability depends on receiver response, sound mode and input signal. There are no public field-specific IDs or new theme tokens for these settings. Never hide disabled controls or infer receiver capability from the theme component registry.

Connection and status arrive asynchronously. The Overview can first display `Connected · Loading receiver status…` and `Loading…` placeholders, followed by confirmed values or `Unavailable`. `[data-suite-status][data-state="connected"]` can therefore coexist with loading text; there is no separate per-control loading data attribute. A warning can retain last confirmed but stale values after a failed update. Receiver-dependent controls may be rebuilt as state changes; do not hold DOM references or treat a missing node as a permanent feature decision. A command need not disable the entire card. Displayed volume can move ahead of receiver confirmation; the host handles command ordering, limits and subsequent status synchronization. Themes must preserve legibility and disabled, warning, focus and loading distinctions.

The former `#guidePanel` Quick Start disclosure remains hidden for legacy integrations and is no longer presented on Start. Guided Mode uses its existing separate guide layer and action anchors.

Existing themes need no manifest or palette migration. Preserve contrast and hit targets at 50%, 75%, 100%, 125%, 150%, 175% and 200% scaling and with left, right and horizontal navigation. The normal validator, scoped selectors and protected branding rules continue to apply; internal host selectors or CSS source rules containing prohibited syntax do not expand the public CSS language.

### AVR numeric fields and level steppers

- `avr-numeric-field` identifies the compact control/value wrapper. `avr-field-unit` identifies the adjacent unit. Use `.suite-numeric-setting` for alignment and `[data-visible="false"]` for choices such as Off or Full range, where the space for the unit is kept but no unit is shown.
- `avr-level-step` identifies existing button-style controls with `[data-direction="minus"]` or `"plus"` and the standard `:disabled`, `:hover`, and `:focus-visible` states. `avr-all-subwoofers` identifies the grouped row, which has no input. The host owns the actions, bounds, and receiver readback.
- The CSS sizing hooks `--suite-number-width`, `--suite-unit-width`, and `--suite-step-width` default to `6.5rem`, `3ch`, and `2rem`. For color and disabled appearance, use the existing button, text and accent styles.


The new registry views are `avr-suite`, `measurement` and `avr-upload`. `part` identifies the visual role. `styleOnly: true` means the row has no layout-move or action authority. These entries expose the component identity and visual flags such as pressed, selected, checked, current, busy, disabled and status. Receiver addresses, option values, meter telemetry, and host actions are excluded from these descriptors. Read visual state from the host-provided selectors and let the host supply control labels and values.

Styles can set paint, typography, border, radius, shadow, padding, gap and safe flex/grid properties through the existing CSSOM rules. Keep focus indicators visible. For the two dialogs and the select popup, qualify selectors with the portal ID or use a new `data-vyre-theme-part` selector. Existing generic rules such as `button` keep their previous scope. The wizard and upload dialogs are styled only while open. Use `--vyre-dialog-backdrop` on the dialog to paint the existing backdrop. Direct `::backdrop` selectors remain outside the permitted CSS surface. Native modal behavior, menu placement, progress values, labels, and controller logic remain host-owned. Titlebar, security surfaces and the auto-updater UI keep their existing host styling boundaries.

### Validation

Refresh and activate the theme in Appearance, then exercise the host surfaces it styles at 50%, 75%, 100%, 125%, 150%, 175% and 200%. Check pointer use and keyboard focus in active, inactive, pressed, disabled and open states. Include disconnected and read-only receiver states where relevant. See [presentation visibility](#theme-presentation-visibility) and [validation diagnostics](#theme-presentation-validation-diagnostics).

### Design token defaults

Apply variables to the corresponding component or a scoped ancestor. Values below are the host fallbacks. Where there is more than one fallback, the active native rule determines the fallback. Tokens accepting backgrounds also accept the gradients and local images supported by the CSS validator, except the topbar background, which accepts color and gradient paint.

| Token | Fallback |
| --- | --- |
| `--vyre-avr-card-background` | `var(--surface)` |
| `--vyre-avr-card-border` | `1px solid var(--line2)` |
| `--vyre-avr-card-padding` | `24px` |
| `--vyre-avr-card-radius` | `var(--radius)` |
| `--vyre-avr-graphic-accent` | `var(--cyan)` |
| `--vyre-avr-grid-gap` | `16px` |
| `--vyre-avr-receiver-background` | `var(--surface2)` |
| `--vyre-avr-receiver-icon` | `var(--cyan)` |
| `--vyre-avr-speaker-background` | `var(--surface2)` |
| `--vyre-avr-speaker-text` | `var(--ink)` |
| `--vyre-dialog-backdrop` | `rgba(0,0,0,.65)` |
| `--vyre-dialog-background` | `var(--surface)` |
| `--vyre-dialog-border` | `1px solid var(--line2)` |
| `--vyre-dialog-radius` | `var(--radius)` |
| `--vyre-dialog-shadow` | `var(--shadow)` |
| `--vyre-dialog-text` | `var(--ink)` |
| `--vyre-guide-accent` | `var(--cyan)` |
| `--vyre-guide-current-point` | `var(--cyan)` |
| `--vyre-guide-frame` | `var(--line2)` |
| `--vyre-guide-label` | `var(--surface)` |
| `--vyre-guide-line` | `currentColor` |
| `--vyre-guide-point` | `var(--muted)` |
| `--vyre-guide-room-fill` | `var(--surface)` |
| `--vyre-guide-zone-fill` | `var(--surface2)` |
| `--vyre-measurement-active` | `var(--cyan)` |
| `--vyre-measurement-card-background` | `var(--surface2)` or `linear-gradient(145deg,var(--surface2),var(--surface))` |
| `--vyre-measurement-card-padding` | `16px` or `18px` |
| `--vyre-measurement-card-radius` | `var(--radius)` or `14px` |
| `--vyre-measurement-current-step-background` | `color-mix(in srgb,var(--button-active-mid,var(--cyan)) 16%,var(--surface2))` |
| `--vyre-measurement-current-step-border` | `var(--button-active-mid,var(--cyan))` |
| `--vyre-measurement-current-step-text` | `var(--ink)` |
| `--vyre-measurement-error` | `var(--red)` |
| `--vyre-measurement-level-background` | `linear-gradient(135deg,color-mix(in srgb,var(--surface2) 88%,var(--button-active-mid,var(--cyan))),var(--surface))` |
| `--vyre-measurement-level-fill` | `linear-gradient(90deg,var(--purple),var(--cyan),var(--button-active-mid,var(--cyan)))` |
| `--vyre-measurement-level-shadow` | `inset 0 1px color-mix(in srgb,var(--ink) 8%,transparent)` |
| `--vyre-measurement-level-size` | `clamp(3.2rem,7vw,5.4rem)` |
| `--vyre-measurement-level-target` | `color-mix(in srgb,var(--ink) 18%,transparent)` |
| `--vyre-measurement-level-track` | `color-mix(in srgb,var(--ink) 8%,var(--surface))` |
| `--vyre-measurement-progress-accent` | `var(--cyan)` |
| `--vyre-measurement-step-background` | `var(--surface2)` |
| `--vyre-measurement-step-radius` | `var(--radius)` or `8px` |
| `--vyre-measurement-step-text` | `var(--muted)` |
| `--vyre-measurement-success` | `var(--green)` |
| `--vyre-measurement-system-background` | `var(--surface)` |
| `--vyre-measurement-system-radius` | `var(--radius)` |
| `--vyre-primary-button-background` | `linear-gradient(110deg,#7be7f1,#a395f7)` |
| `--vyre-primary-button-shadow` | `0 5px 25px #88d0ef18` |
| `--vyre-primary-button-text` | `#0c1120` |
| `--vyre-receiver-card-background` | `var(--surface2)` |
| `--vyre-receiver-card-border` | `1px solid var(--line2)` |
| `--vyre-receiver-card-radius` | `var(--radius)` |
| `--vyre-receiver-card-text` | `var(--ink)` |
| `--vyre-receiver-icon` | `var(--cyan)` |
| `--vyre-receiver-match-background` | `color-mix(in srgb,var(--cyan) 9%,var(--surface2))` |
| `--vyre-receiver-match-border` | `var(--cyan)` |
| `--vyre-secondary-button-background` | `color-mix(in srgb,var(--cyan) 20%,var(--surface))` |
| `--vyre-secondary-button-border` | `1px solid color-mix(in srgb,var(--cyan) 52%,var(--line2))` |
| `--vyre-secondary-button-hover` | `color-mix(in srgb,var(--cyan) 32%,var(--surface))` |
| `--vyre-secondary-button-hover-border` | `var(--cyan)` |
| `--vyre-secondary-button-text` | `var(--ink)` |
| `--vyre-select-option-active` | `color-mix(in srgb,var(--interaction-accent) 30%,var(--surface))` |
| `--vyre-select-option-selected` | `color-mix(in srgb,var(--interaction-accent) 20%,var(--surface))` |
| `--vyre-select-popup-background` | `var(--surface)` |
| `--vyre-select-popup-border` | `1px solid var(--line2)` |
| `--vyre-select-popup-radius` | `9px` |
| `--vyre-select-popup-text` | `var(--ink)` |
| `--vyre-settings-background` | `var(--side)` |
| `--vyre-settings-border` | `1px solid var(--line2)` |
| `--vyre-settings-field-divider` | `1px solid var(--line)` |
| `--vyre-settings-field-padding` | `18px 0` |
| `--vyre-settings-nav-active` | `var(--cyan)` |
| `--vyre-settings-page-padding` | `26px` |
| `--vyre-settings-radius` | `18px` |
| `--vyre-settings-shadow` | `0 20px 70px #000a` |
| `--vyre-tab-active-background` | `linear-gradient(110deg,color-mix(in srgb,var(--button-active-a,var(--cyan)) 32%,var(--surface)),color-mix(in srgb,var(--button-active-b,var(--purple)) 32%,var(--surface)))` |
| `--vyre-tab-active-indicator` | `var(--button-active-mid,var(--cyan))` |
| `--vyre-tab-active-text` | `var(--ink)` |
| `--vyre-tab-active-weight` | `800` |
| `--vyre-tab-font-size` | `12px` |
| `--vyre-tab-hover-background` | `color-mix(in srgb,var(--cyan) 10%,var(--bg))` |
| `--vyre-tab-hover-text` | `var(--ink)` |
| `--vyre-tab-inactive-background` | `color-mix(in srgb,var(--bg) 72%,var(--surface))` |
| `--vyre-tab-inactive-text` | `var(--muted)` |
| `--vyre-tab-inactive-weight` | `600` |
| `--vyre-tab-padding` | `0 12px` |
| `--vyre-tabs-bar-background` | `var(--surface)` |
| `--vyre-theme-name-color` | `var(--ink)` |
| `--vyre-topbar-background` | `transparent` |
| `--vyre-topbar-border` | `var(--line)` |
| `--vyre-upload-current-preset-background` | `color-mix(in srgb,var(--cyan) 9%,var(--surface2))` |
| `--vyre-upload-current-preset-border` | `var(--cyan)` |
| `--vyre-upload-progress-accent` | `var(--cyan)` |
| `--vyre-upload-progress-background` | `var(--surface)` or `var(--surface2)` |
| `--vyre-upload-progress-radius` | `var(--radius)` |
| `--vyre-upload-progress-text` | `var(--cyan)` or `var(--green)` |

## Sandboxed layout.js

`layout.js` is a JavaScript **function body**, not an ES module. It receives `api.layout` and `api.components` and returns a layout object. Example, preserving the validated initial layout:

```js
return { ...api.layout };
```

Execution occurs in a separate sandboxed renderer without Node, filesystem, network, Electron bridge or host DOM. A Promise may resolve to the layout object. It is revalidated and limited to 65,536 serialized JavaScript characters. The host gives the layout program up to five seconds once running. It cannot create a website, iframe, custom HTML, new labeled controls, hidden copies or executable host actions. CSS and layout are applied to the actual host UI.

## CSS and floating/dock layouts

The package loader rejects literal backslashes and angle brackets (`>` and `<`) everywhere in `style.css`, before stripping comments or invoking CSSOM. This produces `Unsupported theme CSS encoding` even with otherwise valid ASCII. Use a semantic part, specific component ID or suitable descendant selector in place of a direct-child combinator. Use `min-width` / `max-width` in responsive queries.

CSS is parsed with Chromium CSSOM (at most 1000 rules and eight levels of nesting) and scoped to the app, settings, plugin and report surfaces plus explicitly addressed open measurement, AVR upload and custom select portals. The guide layer has a separate paint-only allowlist described below. IDs, classes and `[data-vyre-component]` selectors, supported pseudo-classes, grid/flex, CSS custom properties, media/container queries, gradients, shadows and approved local asset URLs are supported. Supported WebKit scrollbar/range/progress pseudo-elements are subject to the same validation. CSS escapes, external URLs, `@import`, `@font-face`, `@namespace`, `@property`, `@layer`, `attr()`, generated text and changes to protected branding are rejected. `display:none`, hidden controls, unsafe clipping, filters, masks, blend/3D effects and other concealment are not a supported way to make a dock. The host also checks actual readability, size, visibility and hit targets and can fall back to Aurora even when CSS parses. Static opacity must be at least 0.55 and keyframe opacity at least 0.75. Focus removal, pointer-event suppression, zero-sized controls, unsafe movement and variables in safety-critical declarations are rejected. See [runtime checks](#theme-presentation-visibility) and [diagnostics](#theme-presentation-validation-diagnostics).

A macOS-inspired dock can restyle and reposition the **existing** navigation; use horizontal navigation, approved containers, spacing, colors and static hover colors. `position:fixed` is limited to `.navigation` or a host-created `theme-floating-…` container. Fixed layers must remain wholly below the titlebar and inside the viewport, cover at most 40% of the window and not obscure required controls; transformed, filtered or layout/paint-contained ancestors are prohibited. `z-index` is 0–10 and offsets are `auto`, zero, 0–512 px or 0–100%. The host rechecks on scrolling, resizing and state changes. There is no replacement native macOS Dock, arbitrary overlay, second navigation or permission to hide original controls. `Ion Atlas` illustrates fixed real navigation.

Hover styles cannot compromise reachability. Animation and transition assignments are limited to approved non-interactive areas without interactive ancestors or descendants; a macOS-style magnification animation on actual navigation buttons is therefore not a guaranteed supported operation. A theme cannot manufacture tooltip text with CSS `content`, inject markup or script, or create new tooltip controls. Existing host labels/tooltips remain available. CSS cannot hide original navigation merely to replace it with a decorative copy.

## Motion limits

Allowed 2D transforms: `translate`, `translateX/Y`, `scale`, `scaleX/Y`, `rotate`, or their individual properties; maximum eight functions, total translation at most 100 px or 20%, each scale and cumulative axis scale 0.5–3, total rotation at most 360 degrees. No variables in sensitive transform values, matrices, perspective or 3D. `transform-origin` permits up to two direction words, zero, or 0–100 px/%.

Keyframes must be named `theme-…`: at most 32 animations, 32 frames each and 128 total. Allowed frame properties are transforms, opacity (at least 0.75), `background-color`, `border-color`, `box-shadow`, `outline-color`, `fill`, `stroke`. Up to four animations per list, duration and absolute delay at most 120 seconds, iterations at most 100 or `infinite`; supported timing is standard ease/linear, bounded cubic Bézier, or `steps` up to 60. Transitions support transform, opacity, color, background/border/outline color, box shadow, fill and stroke, not `all` or layout properties. Motion values cannot use variables or `!important`. The host namespaces keyframes and disables theme motion under reduced-motion preferences. Runtime visibility checks still apply throughout motion.

## Troubleshooting

- **Unsupported theme CSS encoding**. Remove the literal characters `>`, `<` and backslash throughout `style.css`, including comments and strings. Confirm that the stylesheet fits the file limit.
- **Unsupported theme format/API/ID**: use `vyre-theme`, API 1 and a unique lowercase ID.
- **Insufficient text contrast**: change `ink`, `surface` and `background` to reach the required 3:1 minimum; also check controls and actual backgrounds.
- **Invalid layout/region**: include each required slot exactly once; do not mix `pages` with `navigationGroups`; avoid rearranging host-owned calibration settings.
- **External or unsupported CSS resources**: remove remote URLs, CSS escapes, imports, unsupported SVG, or excessive assets; use validated local files.
- **Theme hides/covers a required control**: restore visibility and hit targets, reserve space for fixed navigation, and check small windows and open dialogs.
- **Invalid move or ambiguous identity**: use the current component snapshot, move a complete labeled group, and retain native handler/form boundaries.
- **Invalid animation/transform**: use a `theme-` keyframe name, explicit bounded 2D values and approved properties; do not animate interactive controls.

These checks protect supported host behavior but do not prove every theme state safe. Test your own theme across viewports, keyboard use and reduced motion before distributing it.


## Selector, semantic-part and token catalog

### Choosing a selector

Use a documented DOM ID for one control, a class or role for a repeated surface, and `[data-vyre-theme-part="…"]` for the registry's semantic role. `[data-vyre-component="…"]` selects an actual registry identity. The ID and part are different fields and several nodes can share a part. When a node matches multiple parts, the first mapping in the table applies. Use the original class if you want to match a role regardless of which part won. Runtime-created components may appear only when a page loads, a dialog is open, a plugin is enabled, or the receiver exposes the capability. Anonymous generated IDs depend on structure. Resolve them from `api.components` where needed. A theme cannot create a missing host component.

In `style.css`, write selectors such as `#avrSuiteTabReceiver[aria-pressed="true"]` directly. The host scopes them automatically. The package loader rejects literal backslashes and angle brackets (greater-than and less-than) anywhere in theme CSS, including comments. For child selection, use a registered theme part or an appropriate descendant selector. For the Measurement Wizard, AVR upload dialog and custom select popup, qualify the selector with `#measurementWizard`, `#avrUploadDialog` or `#vyre-select-popup`, or use a `data-vyre-theme-part` selector. Generic rules keep their original app scope. The dialogs and select popup receive explicitly scoped theme CSS while available; the guide layer has the separate restricted styling contract below. Direct `::backdrop` selectors are blocked; set `--vyre-dialog-backdrop` on the dialog. Theme CSS cannot target the native titlebar, window/settings button, official brand elements, or introduce other application roots. A topbar rule may style the host carrier and theme-name color through only the three documented paint tokens on the exact `.topbar` selector or `[data-vyre-theme-part="topbar"]`. Placement of the official logo, version and copyright uses the branding layout contract.

Use normal browser state selectors where applicable, including `:hover`, `:focus-visible`, `:focus-within`, `:checked`, `:disabled` and `[open]`. Preserve state differences and keyboard focus. Host-specific indicators use `aria-pressed`, `aria-selected`, `aria-current="page"` / `"step"`, `aria-disabled`, `aria-busy` and the page-specific data attributes below. Do not assign new values to native controls via the theme.

### Author-facing selector map

| Area | Selectors and state |
| --- | --- |
| App, nav and workspace | `.app`, `.topbar`, `.topright`, `.rail`, `.navigation`, `.nav[data-view]`, `.workspace`, `.main`, and `.page[data-page]`. Native calibration pages use `overview`, `calibration`, `target`, `system`, `run` and `results`. Active navigation uses `.active` and `aria-current="page"`. The main-area tabs live in `#avrSuiteMainTabs` with `#avrSuiteTabCalibration` and `#avrSuiteTabReceiver`, and use `aria-pressed`. |
| Status and brand carrier | `#headerStatus[data-state]`, `.topbar`, `#vyreThemeName`. `.brand`, `.brand-mark`, `.brand-name`, `#vyreOfficialVersion` and `#vyreOfficialCopyright` are inspectable identities whose content and direct styling remain host-owned. |
| Current Session and calibration | `#view-overview .overview-hero`, `.overview-summary-strip .metric` or `[data-vyre-theme-part="session-card"]`, `.metric-label`, `.desktop-calibration-row`, `.desktop-calibration-actions`, `#vyreLoadCalibration`, `#vyreStartCalibration`, `#desktopCancelNative`, `#printReport`, `#exportReport`, `#takeMeasurement`, `#downloadOriginalAdy`, `#avrResultActions`, `#avrUploadButton`, `#avrExportAdy`, `.btn-primary` and `.btn-secondary-accent`. Host availability controls hidden and disabled states. |
| Calibration settings and PEQ | `#view-calibration`, `#calibrationSettings`, `#desktopMeasurementSource`, `#targetMode`, `#targetCurvePreset`, `#advancedOptions`, `#crossoverRangeList`, `#peqWorkbench`, `#peqImportButton`, `#peqCards`, `.peq-card`. Group requests use the stable semantic registry identities where present. Keep the native Calibration Settings order. |
| Target Curve Studio | `#view-target`, `.target-mode-bar`, `#studioTargetStatus`, `.studio-layout`, `#curveStudioCanvas`, `.target-group-card`, `[data-target-group]`, `#vyreTargetStudioDetails`, `#targetPeqDialog`, `#targetPeqApplyDialog`. Target contributor choices are ordinary host selectors with plugin entries; Themes cannot replace the curves. |
| System, run and results | `#view-system .system-split`, `#view-run`, `#optimizationProgressPanel`, `#progress`, `#workflowPercent`, `#stepStatus`, `#log`, `#view-results`, `#resultsEmpty`, `#analysisResults`, `.final-curve-card`, `.curve-channel-tabs button[aria-selected]`, `[data-channel]`, `[data-trace]`, `.graph`. The visible `.calibration-phase` indicators report engine progress; legacy `#vyreWorkflowTab-STEP` controls remain hidden host internals. |
| Export, report and plugin views | `#view-run #resultActions`, `#desktopReportView`, `#desktopReportBack`, `#desktopPluginView`, `#desktopPluginBack`, `#desktopPluginContent`, `#view-plugin-extensions`, `[data-plugin-tab]`. Report contents are a separate sandboxed document driven by the host report palette, selected font. The current report generator clears theme background images. Native plugin settings use `.native-plugin-settings[data-native-plugin-placement]` and `.native-plugin-setting`. The Plugin Tool and plugin tabs are separate host-rendered surfaces. |
| AVR pages | `#avrSuiteNavigation`, `#avrSuiteOverview[data-suite-page]`, `#avrSuiteNav-<key>`. Page keys are `overview`, `speakers`, `amplifiers`, `audio`, `inputs-hdmi`, `general`, `upload`. Each nav item also has `data-suite-page`. Use `.suite-heading`, `.suite-grid`, `.suite-card`, `.suite-settings-card`, `.suite-field`, `.suite-setting`, `.suite-row`, `.suite-quick-select` (General) and `.suite-controls` (Overview). Availability and editability depend on the connected receiver, its reported capabilities and the current operation; the AVR Suite is available in both DEV and Stable. |
| AVR live state and widgets | `[data-suite-status][data-state]` indicates `connected`, `disconnected`, `searching`, `connecting`, `loading`, `reconnecting`, `working`, `warning` or `error` where present. `[data-suite-control="power"]` and `[data-suite-control="mute"]` report `on`, `off` or `unavailable`. Overview inputs include `#avrSuiteVolume`, `#avrSuiteInput`, `#avrSuiteSoundMode`, `#avrSuitePreset`, `#avrSuiteDynamicEQ`, `#avrSuiteDynamicVolume`. `.suite-avr svg` uses inherited `currentColor`; speaker diagrams use `.suite-speakers` and `.suite-speaker`. |
| AVR compact controls | `.suite-numeric-setting`, `.suite-numeric-value`, `.suite-field-unit[data-visible="false"]`, `.suite-volume-readout`, `.suite-level-value`, `.suite-level-all`, `.suite-level-step[data-direction="minus"]` / `"plus"`. Dynamic numeric field IDs use `avrSuite-level-<index>` or `avrSuite-distance-<index>`. Step buttons use `avrSuite-level-step-<index-or-all>-<direction>`. “All subwoofers” has no input. Units and receiver-dependent bounds are host-managed. |
| Receiver selection, upload | `.suite-picker`, `.avr-receiver-selection`, `.avr-device-list`, `.avr-device-card[data-match]`, `.avr-device-icon`, `.avr-device-content`, `.avr-device-address`, `.avr-device-meta`, `.avr-manual-connect`, `.avr-manual-row`, `.avr-picker-empty`. Inside `#avrUploadDialog` use `.avr-status[data-state]`, `.avr-receiver-header`, `.avr-info-grid`, `.avr-info-tile`, `.avr-details`, `.avr-preset-grid`, `.avr-preset[data-current]`, `.avr-upload-progress[data-state]`, its `progress`, `.avr-progress-heading`, `.avr-progress-percent` and `.avr-dialog-actions`. Transfer states are `running`, `success` and `error`. |
| Measurement Wizard | `#measurementWizard`, `.measurement-head`, `.measurement-status[data-state]`, `.measurement-steps`, `.measurement-content`, `.measurement-page[data-measurement-step]`, `.measurement-footer[data-measurement-step]`. The step content scrolls independently; `.measurement-actions` is in the persistent footer rather than inside the page. Step keys are `receiver`, `setup`, `guide`, `subwoofer`, `positions`, `placement`, `measuring`, `complete`. The current step indicator has `aria-current="step"`. Subwoofer level matching is capability-dependent. |
| Measurement graphics and progress | `.measurement-cards`, `.measurement-card`, `.measurement-panel`, `.measurement-channel-map`, `.measurement-channel-group`, `.measurement-channel[data-active]`, `.measurement-system`, `.measurement-system-item[data-state]` (`active`, `done`, `error`). `.measurement-illustration[data-guide]` values are `microphone`, `height`, `subwoofer`, `quiet`, `positions`. Style SVG `.guide-line`, `.guide-room`, `.guide-area`, `.guide-dot`, `.guide-active`, `.guide-number` by stroke or fill. |
| Measurement level, countdown and ADY | `.measurement-level-panel`, `.measurement-level-number`, `.measurement-level-track[data-state]` (`waiting`, `below`, `in-range`, `above`), `.measurement-level-fill`, `.measurement-level-target`, `.measurement-level-message`, `.measurement-level-options button[aria-pressed]`, `#measurementPositionCount`, `#measurementCountdown`, `#measurementCountdownProgress`, `#measurementCountdownStatus`, `.measurement-actions`, `#measurementSaveOriginal` and `#measurementContinueCalibration`. These selectors expose appearance only. |
| App Settings and dropdown | `#desktopSettings`, `.settings-body`, `.settings-field`, `[data-settings-page]`, `nav button[aria-selected]`, `#desktopTheme`, `#desktopScaleSlot`, `#pluginList` and `#engineSelect`. AVR preferences live under `[data-settings-page="avr-suite"]` with `#suitePreferredName`, `#suitePreferredDevices`, `#suiteFindPreferred`, `#suiteRemovePreferred`, `#suiteAutoConnect`, `#suiteAutoReconnect`. For dropdowns use `#vyre-select-popup .vyre-select-option` and `[aria-selected]`, `[data-active]`, `[aria-disabled]`. |

### Registry parts

The following values can appear as `part` in `api.components` and on `data-vyre-theme-part`. A registry row does not grant move permission; consult `styleOnly`, `protected`, and the approved layout rules.

| Part | Native selector |
| --- | --- |
| `topbar` | `.topbar` |
| `topbar-actions` | `.topright` |
| `official-brand` | `.brand,.brand-name,.brand-mark` |
| `theme-name` | `#vyreThemeName` |
| `application-tabs` | `#avrSuiteMainTabs` |
| `application-tab` | `.suite-primary-tab` |
| `avr-navigation` | `#avrSuiteNavigation` |
| `avr-page-tab` | `#avrSuiteNavigation .nav` |
| `avr-page` | `#avrSuiteOverview` |
| `avr-heading` | `.suite-heading` |
| `avr-quick-select` | `.suite-quick-select` |
| `avr-quick-controls` | `.suite-controls` |
| `avr-level-step` | `.suite-level-step` |
| `avr-all-subwoofers` | `.suite-level-all` |
| `avr-numeric-field` | `.suite-numeric-value,.suite-volume-readout` |
| `avr-field-unit` | `.suite-field-unit` |
| `avr-card` | `.suite-card` |
| `avr-field` | `.suite-field,.suite-setting` |
| `avr-receiver` | `.suite-hero,.suite-avr,.avr-receiver-header` |
| `avr-connection-status` | `[data-suite-status]` |
| `avr-speakers` | `.suite-speakers,.suite-speaker,.suite-system-layout` |
| `receiver-picker` | `.suite-picker,.avr-receiver-selection` |
| `receiver-device` | `.avr-device-card` |
| `receiver-icon` | `.avr-device-icon` |
| `receiver-device-detail` | `.avr-device-content,.avr-device-address,.avr-device-meta,.avr-device-match` |
| `receiver-search` | `.avr-picker-top,.avr-device-list,.avr-manual-connect,.avr-manual-row,.avr-picker-empty` |
| `measurement-wizard` | `#measurementWizard` |
| `measurement-header` | `.measurement-head,.measurement-content,.measurement-status` |
| `measurement-steps` | `.measurement-steps` |
| `measurement-step` | `.measurement-steps [data-measurement-step]` |
| `measurement-page` | `.measurement-page` |
| `measurement-card` | `.measurement-cards,.measurement-card,.measurement-panel` |
| `measurement-speakers` | `.measurement-channel-map,.measurement-channel-group,.measurement-channel,.measurement-system,.measurement-system-item,.measurement-listener` |
| `measurement-guide` | `.measurement-illustration,.measurement-guide-art,.measurement-calibration-art` |
| `measurement-level` | `.measurement-level-panel,.measurement-level-picker,.measurement-level-options` |
| `measurement-meter` | `.measurement-meter,.measurement-level-display,.measurement-level-track,.measurement-level-ticks` |
| `measurement-actions` | `.measurement-actions,.measurement-run,.measurement-run-actions` |
| `measurement-position` | `#measurementPositionCount,#measurementCountdown,#measurementCountdownProgress,#measurementCountdownStatus` |
| `measurement-original` | `#takeMeasurement,#downloadOriginalAdy,#measurementSaveOriginal,#measurementContinueCalibration` |
| `avr-upload` | `#avrUploadDialog` |
| `avr-upload-status` | `.avr-status,.avr-notice,.avr-error-detail` |
| `avr-upload-details` | `.avr-info-grid,.avr-info-tile,.avr-details` |
| `avr-upload-presets` | `.avr-preset-grid,.avr-preset` |
| `avr-upload-progress` | `.avr-upload-progress,.avr-progress-heading,.avr-progress-percent` |
| `avr-upload-actions` | `#avrResultActions,.avr-dialog-actions,#avrExportAdy,#avrUploadButton` |
| `current-session` | `.overview-summary-strip` |
| `session-card` | `.overview-summary-strip .metric` (use the part selector for the exact host assignment) |
| `calibration-action-bar` | `.desktop-calibration-row,.desktop-calibration-actions` |
| `primary-accent` | `.btn-primary` |
| `secondary-accent` | `.btn-secondary-accent` |
| `preferences-page` | `#desktopSettings [data-settings-page]` |
| `preference-field` | `#desktopSettings .settings-field` |
| `avr-preference` | `#suitePreferredName,#suitePreferredDevices,#suiteFindPreferred,#suiteRemovePreferred,#suiteAutoConnect,#suiteAutoReconnect` |
| `select-popup` | `#vyre-select-popup` |
| `select-option` | `#vyre-select-popup [role=option]` |

The Measurement Wizard uses a large viewport-constrained modal at every step. Setup contains a full-width room with floor and height/Dolby views, a separate measurement selection, and receiver configuration controls whose choices and editability come from the connected receiver. `.measurement-room[data-plane]` is `floor` or `height`; `.measurement-room-speaker[data-kind]` distinguishes `floor`, `sub`, `ceiling`, `height`, and `dolby`, and `[data-state]` is `selected`, `inactive`, or `unavailable`. Room choices are rebuilt after a confirmed receiver change. Qualify these native class selectors with `#measurementWizard`; they are not new semantic `data-vyre-theme-part` registrations. Receiver options may be absent, and the current configuration remains usable where technically valid. The existing `--surface`, `--surface2`, `--ink`, `--muted`, `--cyan`, `--line2`, `--radius`, `--vyre-dialog-*` and `--vyre-measurement-card-*` tokens provide the styling shown by this surface. Do not apply a second zoom: the host applies the user-selected UI scale. Verify controls and navigation at 100%, 125%, and 150% and in narrower windows. Theme styling does not grant receiver access.

Level matching is shown only when the connected receiver reports the capability and selected subwoofer outputs are available. Its meter can return to `waiting` when a reading is missing, invalid, ambiguous or outside the display range; `.measurement-level-message[role="status"]` provides the accompanying host text. Completed-position review may dynamically add a select inside `.measurement-page[data-measurement-step="placement"] .measurement-label`, and an incomplete repeat can offer an action to retain the previous local result. These are existing host controls within the wizard, not new layout slots or a receiver rollback guarantee. Do not hide status messages, disable the controls, or rely on a particular button count or text. Basic MultEQ currently uses the host's 48 kHz processing assumption and has no sample-rate input.

Achievement cards and notifications remain host-owned and use their existing rarity styles and icon rendering. Additional progress and a secret achievement do not introduce a theme callback or permission. Avoid concealing status, focus, disabled controls or achievement text.

### Additional native class hooks

These are existing host classes used in the current surface styles. They complement the semantic part table. Scoping and lifecycle still apply. In particular, qualify selectors inside portals even when the class name is otherwise unique.

| Surface | Available classes |
| --- | --- |
| AVR Suite | `.suite-avr`, `.suite-card`, `.suite-controls`, `.suite-eyebrow`, `.suite-field`, `.suite-field-unit`, `.suite-grid`, `.suite-heading`, `.suite-hero`, `.suite-level-all`, `.suite-level-step`, `.suite-level-value`, `.suite-numeric-setting`, `.suite-numeric-value`, `.suite-picker`, `.suite-primary-tab`, `.suite-primary-tabs`, `.suite-root`, `.suite-row`, `.suite-setting`, `.suite-settings-card`, `.suite-sidebar`, `.suite-speaker`, `.suite-speakers`, `.suite-subtle`, `.suite-system-layout`, `.suite-volume-field`, `.suite-volume-readout`, `.suite-volume-setting`, `.suite-wide-number` |
| Measurement Wizard | `.measurement-setup-header`, `.measurement-setup-visual`, `.measurement-setup-global`, `.measurement-setup-heading`, `.measurement-layout-badge`, `.measurement-plane-switch`, `.measurement-room`, `.measurement-room-screen`, `.measurement-room-listener`, `.measurement-room-speaker`, `.measurement-room-icon`, `.measurement-room-name`, `.measurement-room-legend`, `.measurement-room-config-group`, `.measurement-room-config`, `.measurement-receiver-settings`, `.measurement-actions`, `.measurement-card`, `.measurement-cards`, `.measurement-channel`, `.measurement-channel-group`, `.measurement-channel-group-label`, `.measurement-channel-items`, `.measurement-channel-map`, `.measurement-content`, `.measurement-head`, `.measurement-illustration`, `.measurement-label`, `.measurement-level-actions`, `.measurement-level-current`, `.measurement-level-display`, `.measurement-level-eyebrow`, `.measurement-level-fill`, `.measurement-level-heading`, `.measurement-level-message`, `.measurement-level-number`, `.measurement-level-options`, `.measurement-level-panel`, `.measurement-level-picker`, `.measurement-level-target`, `.measurement-level-ticks`, `.measurement-level-track`, `.measurement-level-unit`, `.measurement-listener`, `.measurement-meter`, `.measurement-note`, `.measurement-page`, `.measurement-panel`, `.measurement-receiver`, `.measurement-run`, `.measurement-run-actions`, `.measurement-status`, `.measurement-step-current`, `.measurement-steps`, `.measurement-system`, `.measurement-system-item` |
| Measurement guide SVG | `.guide-active`, `.guide-area`, `.guide-dot`, `.guide-line`, `.guide-number`, `.guide-room` |
| AVR receiver and upload | `.avr-change-receiver`, `.avr-details`, `.avr-device-address`, `.avr-device-card`, `.avr-device-chevron`, `.avr-device-content`, `.avr-device-icon`, `.avr-device-list`, `.avr-device-match`, `.avr-device-meta`, `.avr-dialog-actions`, `.avr-error-detail`, `.avr-eyebrow`, `.avr-info-grid`, `.avr-info-label`, `.avr-info-tile`, `.avr-info-value`, `.avr-manual-buttons`, `.avr-manual-connect`, `.avr-manual-row`, `.avr-notice`, `.avr-picker-empty`, `.avr-picker-refresh`, `.avr-picker-top`, `.avr-preset`, `.avr-preset-grid`, `.avr-progress-heading`, `.avr-progress-percent`, `.avr-receiver-header`, `.avr-receiver-header-top`, `.avr-receiver-selection`, `.avr-secondary`, `.avr-section-title`, `.avr-status`, `.avr-upload-progress` |
| App Settings and plugins | `.settings-body`, `.settings-error`, `.settings-field`, `.settings-inner`, `.settings-note`, `.settings-page` |
| Dropdown | `.vyre-select-option`, `.vyre-select-popup` |

### Token layers

| Manifest palette field | CSS variable initialized by the host |
| --- | --- |
| `background` | `--bg` |
| `surface` | `--surface`, `--side` |
| `ink` | `--ink` |
| `muted` | `--muted` |
| `accent` | `--cyan` |
| `secondary` | `--purple` |
| `line` | `--line2` |

The palette initializes the host root. Use scoped CSS to override component-level detail. The Aurora base also defines `--faint` (`#626d85`), `--line` (`rgba(201,210,255,.095)`), `--surface2` (`#121724`), `--green` (`#88e4b4`), `--radius` (`20px`), and `--shadow` (`0 20px 60px #0003`). Specific built-in themes can override these fallbacks. An inline palette value is a color, so set gradients on a scoped component background or background token.

- Interaction uses `--interaction-accent` with fallback `var(--button-active-mid,var(--cyan))`. Community button gradient stops `--button-active-a`, `--button-active-mid`, and `--button-active-b` default to accent, accent, and secondary. Built-in packages can override those stops.
- Current Session cards consume `--session-glass`, `--session-border`, and `--session-glow`. For community themes they default to a 145-degree blend of surface and background, `var(--line2)`, and `inset 0 1px #ffffff12`. The component-level `--vyre-session-card-background`, `--vyre-session-card-border` and `--vyre-session-card-shadow` take precedence when set.
- AVR field sizing uses `--suite-number-width` (`6.5rem`), `--suite-unit-width` (`3ch`), and `--suite-step-width` (`2rem`). The theme must leave labels, focus and hit targets usable at all supported scales.
- The host sets `--ui-scale` from App Settings (50%, 75%, 100%, 125%, 150%, 175% or 200%). `--slot-*`, `--card-*`, `--setting-*` and `--layout-columns` belong to the layout engine. Use manifest layout fields for ordering and user settings for scaling. Treat these variables and the responsive host attributes `data-ui-medium`, `data-ui-narrow`, `data-ui-compact` as host state.
- The [component token table](#design-token-defaults) lists the optional `--vyre-*` overrides and their exact fallback expressions for tabs, topbar, dialogs, meters, settings, session cards and accent controls. No extra manifest palette keys are needed. CSS variables are still subject to the stylesheet and runtime guardrails.

## Save dialog

Desktop exports use a host-owned VYRE save dialog for the filename and destination. The dialog uses the active theme palette and existing `.measurement-save-dialog`, `.measurement-save-folder`, `.measurement-save-name`, `.measurement-save-path` and `.measurement-save-extension` presentation classes. Keep the filename, extension, folder, actions, errors and focus indicators visible and readable. Folder selection and overwrite confirmation can still use operating system dialogs. Themes do not control file access or the save operation.

## Theme presentation visibility

### What the host checks

Theme loading has two layers. The package and CSSOM validators check the supported file types, properties, selectors, scope and security limits. The presentation guard then compares rendered host nodes with the community stylesheet enabled and disabled. A rule can pass CSSOM and still fail at runtime. Dynamically assigned host states, including disabled, selected, focused, busy and changing receiver status, retain their native meaning. The recurring mutation/interaction audit applies to community themes; host-managed bundled themes retain the activation validation.

- Visibility and effective opacity include relevant ancestors. Transparent backgrounds can be valid. Text checks apply to real labels and text owners instead of treating every decorative span as a label. Native SVG/chart paint and graphical controls retain cue and selection-mark checks.
- The guard compares text contrast with the native baseline. It detects a regression for unrecognized text colors, effective text alpha below 0.55, font size below 6 CSS pixels or evaluated contrast below 3:1. These are rejection floors. Choose larger type and legible contrast for users.
- Protected controls must remain reachable by pointer and keyboard. A control that had at least a 20×20 CSS-pixel hit region must retain that minimum on the relevant axis. The guard checks hit testing, clipping, obscured content, viewport placement and scroll reachability. Native controls inside the scroll extent can be reached even if outside the current viewport.
- Brand, version and copyright remain real host elements. When placed via the approved branding layout, the required parts must stay visible inside the viewport, above other content and free of clipping or overlap with controls. The original host wordmark has a dedicated gradient-paint check; this is specific to the official mark.

### Contrast and scroll behavior

Browser color parsing is used for supported computed colors, including gradient stops. Translucent layers are composed over their backgrounds. The evaluator samples gradient colors, and complex or unsupported compositions can produce `background-unresolved`. Raster images are not pixel-sampled. Give text a usable solid fallback or overlay that works on its entire image, and check locations with real data.

The workspace and vertical rail can scroll independently. Horizontal or compact navigation remains above the workspace. Baseline comparisons temporarily disable the theme stylesheet and preserve relevant scroll offsets. Test landscape and narrow viewports, supported UI scales, both vertical sidebar sides and the horizontal layout. Floating theme navigation is allowed only under the [fixed-position and coverage rules](#css-and-floatingdock-layouts).

### State validation in the current UI

- Check Calibration and AVR Suite through both main tabs. Inspect active/inactive/hover/focus tab contrast, connected and disconnected AVR pages, read-only settings, the compact numeric controls and both directions of the level buttons. A theme must preserve the unit and button-grid roles.
- Check every available Measurement Wizard step, the optional subwoofer meter, the changing countdown and channel states, and the final ADY actions. The open AVR upload dialog must retain reachable receiver selection, preset, cancellation/close controls and progress feedback.
- The custom dropdown shares the host's selection and keyboard handling. It receives portal styles only when open. Closed dialog and popup state, inert areas, native overlay ordering and click targets are host-owned. Use qualified portal selectors or documented parts.
- Verify plugin tabs, plugin-provided settings, standalone plugin tool and report return navigation. Validate controls with and without extension content. Disabled or removed plugins release their host controls. Theme the remaining UI and built-in return navigation in this state as well.

A fallback to Aurora is expected when presentation breaches the safety checks. The validator is conservative, and its calculated comparisons are not a guarantee of every appearance across all data, layouts and OS environments. Use the [diagnostic guide](#theme-presentation-validation-diagnostics) to identify the failing element and state.

## Theme presentation validation diagnostics

When a community theme is rejected, the App Settings message reports the category and a node summary. Where the application exposes a developer console, look for a structured `[VYRE theme validation]` record. It contains the theme, node path and identity, classes, owning control, interaction state, failing condition, and native/themed observations. Text checks include the foreground, sampled background, effective alpha and minimum computed contrast. User-entered field values are excluded. Receiver and measurement data are likewise not available through style-only registry descriptors.

| Diagnostic or symptom | What to inspect |
| --- | --- |
| `Unsupported theme CSS encoding` | The package check runs before comment stripping and CSSOM. Remove every literal `>`, `<` and backslash from `style.css`, including comments, quoted values and selectors. For exact targeting, use a registered theme part or component ID. Use `min-width` / `max-width` for responsive queries. This message can also indicate a non-string stylesheet or the stylesheet length limit when invoking the validator directly. |
| `visibility`, `effective-opacity` | Rule specificity, ancestor overflow, clipping, sizing, restrictive layout tracks or cumulative alpha. Check the visible state before applying decoration. |
| `text-contrast`, `contrast-below-3`, `text-alpha`, `font-size` | Foreground and fallback background, gradient stops, text alpha through all layers and typography at 50%, 75%, 100%, 125%, 150%, 175% and 200%. Consider active/disabled/hover variants as separate palettes. |
| `background-unresolved`, `unrecognized-foreground` | A color or layer could not be resolved. Reduce nested gradient composition and supply a solid, readable fallback. Raster images are not pixel-sampled. |
| `control-cue`, `selection-mark`, `chart-paint` | Keep checkbox or radio marks, chart strokes, focus indicators, SVG glyphs and selected tab boundaries distinguishable in their real state. |
| `hit-target-size`, `hit-test`, `horizontal-viewport`, `workspace-bounds` | Check required control size, sibling overlap, scroll extents and fixed decoration. A control must keep its original usable hit region. |
| Theme stylesheet parses but a dialog selector has no effect | For Measurement Wizard, AVR Upload and the select popup, qualify the selector with its portal ID or use a new semantic part. Inspect the open state. Generic app rules keep their prior scope. |

Baseline comparisons incorporate host state and relevant ancestors and preserve independent scroll positions. The reusable host baseline does not trust or skip a community theme during measurements or calibration. Prefer stable semantic selectors in the [selector reference](#selector-semantic-part-and-token-catalog); anonymous component IDs and a generic message such as `SPAN` are insufficient by themselves to identify a dynamic measurement or upload label.

To narrow a failure, refresh the theme, reproduce the page and state, compare against Aurora, then remove or reduce the implicated rule. Verify both activity tabs, the receiver read-only and active cases, the wizard, modal transfer states, and plugin registration/removal as appropriate to the selectors used. The [presentation rules](#theme-presentation-visibility) describe what the guard can establish by computed style and what still needs practical checking.

## Deutschsprachige Praxisreferenz mit Layoutbeispielen

Ein Skin gestaltet vorhandene VYRE-Knoten. Er ersetzt keine Funktionen, Texte oder Werte und enthält keine HTML-Oberfläche. Theme-Ordner liegen unter `userData/themes/`; Start und „Refresh themes“ lesen sie erneut. `examples/Obsidian Wave/` und `examples/Ion Atlas/` sind Referenzthemen. Ion Atlas kombiniert Host-Views auf drei Seiten, nutzt eine rechte Navigation, verschiebt vorhandene Controls und zeigt lokale Grafiken sowie zwei deklarierte Schriftgewichte. Ungültige oder entfernte Themes führen zu Aurora zurück; der Projektzustand bleibt erhalten.

**Mitgelieferte Designs:** Bei einer frischen Installation ist Neon Mirage vorausgewählt; Neon Vice, Retro Frequency und Aurora stehen ebenfalls unter Appearance zur Wahl. Eine bereits gespeicherte Auswahl wird beibehalten. Neon Mirage, Neon Vice und Retro Frequency liegen als validierte Theme-SDK-Pakete unter `desktop/builtin-themes/` und werden mit der App mitgeliefert; sie benötigen keine Installation im Benutzerordner. Sie werden beim Laden validiert. Der wiederholte dynamische Präsentationsaudit gilt für Community-Themes. Integrierte Designs sind hostverwaltet. Aurora bleibt der technische Fallback bei ungültigen Paketen oder Einstellungen.

### Installation und Aktivierung

1. In VYRE **App Settings → Appearance → Open theme folder** öffnen. Der Ordner liegt standardmäßig unter `~/Library/Application Support/VYRE Audio/themes/`; maßgeblich ist der von der App geöffnete Ordner.
2. Den entpackten Theme-Ordner direkt dort ablegen, sodass beispielsweise `themes/Obsidian Wave/theme.json` existiert. Das mitgelieferte Beispiel liegt im Quelltext unter `desktop/examples/Obsidian Wave/`.
3. In **Appearance** auf **Refresh themes** klicken und das Theme in der Auswahlliste auswählen. Aurora ist jederzeit über dieselbe Liste erreichbar. Änderungen an Theme-Dateien erfordern einen erneuten Refresh; ungültige Themes werden gemeldet und bei Bedarf wird auf Aurora zurückgeschaltet.

Zum Erstellen ein Beispiel kopieren, `id`, Name und Autor im Manifest eindeutig ändern und `style.css` sowie die Layoutdefinition anpassen. Das Theme benötigt kein npm, keinen Entwicklungsserver und keine Änderungen am VYRE-Quelltext.

### Dateien und Manifest

`theme.json` enthält `format:"vyre-theme"`, `apiVersion:1`, `id`, `name`, `version`, `author`, `description`, `palette` und `layout`. Die Palette verwendet sechsstellige Hexfarben für `background`, `surface`, `ink`, `muted`, `accent`, `secondary` und `line`; Vordergrund und Hintergründe müssen die Kontrastprüfung bestehen. `layout` kann alternativ in `layout.json` stehen. Das Beispiel zeigt die vollständige Struktur.

Optional sind `style.css`, `layout.js`, `assets/` und lokale WOFF2-Dateien unter `fonts/`. Theme-Dateien werden auf Größe, Pfade und Symlinks geprüft. Lokale Bilder müssen PNG, JPEG, WebP oder ein eingeschränktes geometrisches SVG sein. Pro Theme sind bis zu 64 Bildreferenzen zulässig. Dateien haben jeweils ein Limit von 64 MiB. Validiertes SVG ist zusätzlich auf 128 KiB und geometrische Elemente begrenzt. Die aufgelösten CSS-Ressourcen dürfen zusammen 384 MiB belegen. Bis zu acht WOFF2-Schriften sind möglich, je höchstens 64 MiB und zusammen höchstens 768 MiB kodiert. Das einzelne Theme ist auf 1536 MiB kodiert begrenzt, der Katalog auf 128 Themes und insgesamt 3 GiB. Fonts und Bilder müssen für die Weitergabe lizenziert sein. Externe Ressourcen und CSS-Escapes sind nicht erlaubt.

Ion Atlas deklariert die Gewichte 400 und 700 mit zwei lokalen Dateien; beide enthalten derzeit dieselbe lizenzierte Schriftdatei, nicht zwei unterschiedliche Schriftschnitte. Mehrere Schriftschnitte werden optional im Manifest angegeben; jedes Gewicht ist einmal zulässig, von 100 bis 900 in 100er-Schritten. Mit `layout.typeface: "custom"` verwendet die Oberfläche die Familie `VyreCommunityFont`. Ohne `fonts` bleibt die bisherige Datei `fonts/theme.woff2` mit Gewicht 400 kompatibel. Für Reports wird der 400er Schnitt beziehungsweise der erste angegebene Schnitt eingebettet. Variable Gewichtsbereiche werden derzeit nicht unterstützt.

```json
{
"fonts": [
  {"file": "fonts/regular.woff2", "weight": 400},
  {"file": "fonts/bold.woff2", "weight": 700}
]
}
```

### Komponenten und Layout

Die Registry erfasst Host-Navigation, Ansichten, App-Settings, Plugin- und Reportbereiche sowie dynamische Controls. Bestehende DOM-IDs bleiben erhalten. Die Attribute `data-vyre-component` und der Snapshot `api.components` in `layout.js` liefern Kennungen; vorhandene fachliche Schlüssel wie Zielgruppe, Kanal und Kurvenserie sowie Plugin-ID und Einstellungsschlüssel werden bei dynamischen Controls berücksichtigt. Beispielsweise bleiben native PEQ-IDs wie `all_speakersType1` erhalten. Anonyme Elemente ohne eindeutigen fachlichen Schlüssel erhalten struktur- und labelabhängige Kennungen; deren langfristige Stabilität bei beliebigen UI- oder Textänderungen ist nicht garantiert. Mehrdeutige identische Controls können nicht einzeln sicher adressiert werden. Insbesondere werden Plugin-Aktionen durch Plugin-ID und Aktion gekennzeichnet; mehrfach identische Aktionen bleiben mehrdeutig und werden nicht einzeln verschoben.

Das Manifest verlangt die Views `overview`, `calibration`, `target` und `run`. Die früheren Einträge `system` und `export` bleiben für bestehende Manifeste optional und werden ohne eigenen Navigationseintrag ignoriert.

`layout.pages` definiert logisch eigene Seiten aus vollständigen vorhandenen Host-Ansichten. Jede erforderliche View `overview`, `calibration`, `target` und `run` muss genau einmal vorkommen; die erste View jeder Seite liefert den bestehenden Navigationsbutton. Weitere ursprüngliche Buttons werden vorübergehend ausgeblendet, weil ihre gesamten Views auf dieser Seite sichtbar bleiben. Die Final-Curves-Ansicht bleibt über die vorhandene Calibration-Funktion erreichbar. `layout.pages` und `layout.navigationGroups` sind alternative Navigationsdefinitionen.

```json
{
"pages": [
  {"id":"theme-page-start", "label":"Project", "views":["overview","system"]},
  {"id":"theme-page-setup", "label":"Audio setup", "views":["calibration","target"]},
  {"id":"theme-page-process", "label":"Calibrate", "views":["run"]}
]
}
```

`layout.moves` kann zusätzlich echte Komponenten zwischen geeigneten Containern verschieben. Der native Settings-Change-Handler berücksichtigt dabei die ursprüngliche logische Position, sodass beispielsweise `advancedOptions` auch außerhalb von `calibrationSettings` Ergebnisänderungen meldet. Andere delegierte Handler und implizite Strukturabhängigkeiten werden weiterhin konservativ geprüft; nicht jede beliebige Bewegung ist freigegeben. Seiten werden beim Themewechsel zurückgebaut.

`layout.navigationGroups` kann die bestehenden Navigationseinträge in benannte Gruppen sortieren und ihre sichtbaren Namen ändern. Beispiel: `[{"label":"Projekt","items":[{"view":"overview","label":"Start"}]}]` zeigt das Schema; eine gültige Definition muss jedoch die Views `overview`, `calibration`, `target` und `run` jeweils genau einmal enthalten; `system` und `export` sind als optionale Alt-Einträge zulässig. Echte Buttons und ihre Handler bleiben erhalten; beim Wechsel zu Aurora werden Reihenfolge und Beschriftungen wiederhergestellt. Eigene Seiten werden separat über `layout.pages` definiert; das ersatzlose Weglassen von Views ist nicht zulässig.

`layout.navigation` unterstützt `vertical` und `horizontal`, `layout.sidebar` bei vertikaler Navigation `left` und `right`. `overviewOrder`, `cardOrder`, `importPosition`, `corners`, `typeface` und `brandingPosition` sind im Beispiel dokumentiert. `settingsOrder` wird aus Kompatibilitätsgründen weiterhin akzeptiert; die Calibration-Settings folgen jedoch der einheitlichen Host-Reihenfolge. Bestehende Tabs und Navigation können per CSS gestaltet und vorhandene Komponenten verschoben werden; das SDK erzeugt keine zusätzlichen Theme-Texte oder Theme-Buttons.

`layout.regions` kann die dokumentierten Pflichtslots der Regionen `overview`, `overview-controls`, `target`, `system`, `results` und `run` in verschachtelten `row`-, `column`- und `grid`-Containern anordnen. Bestehende `calibration`- und `export`-Layouts werden weiterhin akzeptiert, aber nicht angewendet; Exportaktionen und Reports liegen im Calibration-Tab. Jede Pflicht-ID einer angegebenen Region muss genau einmal vorkommen. `layout.containers` legt leere Layoutcontainer `{id:"theme-…",into,direction:"row"|"column"|"grid"}` an. `layout.moves` verschiebt Originalknoten mit `{id,into}`; `optional:true` wartet auf einen dynamisch erzeugten Knoten. Wird dieser vom Host neu erzeugt, wird die Bewegung erneut angewandt. Beim Themewechsel werden die Knoten zurückgestellt. `layout.reorders` ordnet registrierte Geschwister.

Bewegungen werden zurückgewiesen, wenn Branding oder strukturelle Seiten betroffen sind, ein Ziel unzugänglich ist, ein modaler Bereich verlassen würde oder registrierte delegierte Host-Handler verloren gingen beziehungsweise neu hinzukämen. Die Prüfung berücksichtigt auch später per `addEventListener` registrierte Handler. Sie ist konservativ und kann zulässige Bewegungen zurückweisen; sie beweist nicht sämtliche möglichen impliziten DOM-Abhängigkeiten. Deshalb sollten Themes größere funktionale Gruppen gemeinsam verschieben und ihre Abläufe testen.

Die Desktop-Hostlaufzeit kann ausdrücklich geprüfte delegierte Host-Handler über die ursprüngliche logische Komponentenposition vermitteln. Der ursprüngliche Listener bleibt für normale DOM-Wege bestehen; bei einer ausgelösten Änderung außerhalb dieses Wegs erhält der geprüfte Handler dasselbe Eventobjekt, ohne neues Event zu dispatchen. Der Altpfad enthielt REW-Optionsänderungen. Die aktuellen Desktop-Layouts vermitteln unterstützte Änderungen der nativen Final Curves; die aus dem Host entfernten REW-Bedienelemente stehen als Layoutziele nicht mehr zur Verfügung. der bereits vorhandene Settings-Change-Handler bleibt separat angebunden. `isTrusted` wird nicht verändert. Die bestehende Prüfung sperrt weiterhin fremde Handler am Ziel und nicht vermittelte Handler an der Quelle. Beim Verschieben dürfen implizit umschließende Labels und Formularzuordnungen nicht abgetrennt werden; solche Controls müssen als zusammengehörige Gruppe bewegt werden. Beschriftete Final-Curves- und Plugin-Settings-Gruppen erhalten semantische IDs.

Die Vermittlung ist keine transparente Emulation des ursprünglichen DOM-Ereignispfads: Bei vermittelten Aufrufen ist `event.currentTarget` das Dokument; Aufrufreihenfolge, gestoppte Propagation und implizite DOM-Abfragen können abweichen. Daher dürfen nur ausdrücklich geprüfte Host-Handler angebunden werden. Die Desktop-Workflow-Tabs verwenden stattdessen stabile Host-Aktionsidentitäten; ihre Zustands- und Tastatursteuerung ist nicht mehr von `tabs.children` abhängig. Unbekannte oder später hinzugefügte Listener bleiben geschützt.

Die Desktop-Host-Action-Registry bindet derzeit die sieben Workflow-Log-Tabs an `native.workflow.ready`, `native.workflow.prepare-engine`, `native.workflow.load-measurements`, `native.workflow.apply-calibration`, `native.workflow.optimize`, `native.workflow.generate-results` und `native.workflow.export`. Ihre Komponenten-IDs lauten `vyreWorkflowTab-` gefolgt vom jeweiligen Suffix. `api.components` enthält für diese Knoten `hostAction`-Metadaten mit ID, Ereignistyp `click`, Zustandsbereich `workflow.selected-step` und Kontext `native-workflow`. Diese Metadaten erlauben Theme-Code keine Ausführung von Host-Aktionen. Die früher sichtbaren Buttons bleiben für bestehende Host-Verträge intern erhalten, sind jedoch ausgeblendet. Die sichtbaren `.calibration-phase`-Elemente sind reine Statusanzeigen und führen keine Aktionen aus. Themes sollen die internen Buttons nicht sichtbar machen oder verschieben.

PEQ-Karten wie `speaker-ALL_SPEAKERS` können als funktionale Gruppe bewegt werden. Die Desktop-Hostlaufzeit erhält die logische Kartenzuordnung beim Kanalwechsel und entfernt verschobene Alt-Knoten vor einem vollständigen PEQ-Neuaufbau. Die neue Karte wird danach über ihre bestehende ID wieder zugeordnet. Die Action-Registry ist bislang nicht für sämtliche PEQ-, Target-, Calibration- oder Plugin-Aktionen registriert; diese verwenden ihre vorhandenen Bindungen und Sicherheitsprüfungen.

Ein optionales `layout.js` ist ein Funktionsrumpf, der `api` mit dem validierten `layout` und dem aktuellen `components`-Snapshot erhält und eine Layoutdefinition zurückgibt. Es läuft in einem separaten sandboxed Renderer ohne Node, Dateisystem, Netzwerk oder Electron-Brücke; der Host validiert die Rückgabe. Es darf keine Hostaktionen oder neue beschriftete Controls definieren. Alte `surface`-/`surfaces`-Manifeste werden zurückgewiesen; es gibt keine Theme-Frames. Die unabhängig sandboxed Reportvorschau und Plugin-Ausführung bleiben bestehen.

### CSS

Der Paketvalidator lehnt die literalen Zeichen `>`, `<` und Backslash in `style.css` ab. Das gilt auch für Kommentare und gültiges ASCII. Der Paketvalidator meldet `Unsupported theme CSS encoding`, bevor Chromium das CSS verarbeitet. Verwende semantische Parts, geeignete Nachfahrenselektoren und `min-width` / `max-width` für responsive Abfragen.

`style.css` wird mit Chromiums CSSOM geparst und auf die VYRE-App, App Settings, Plugin- und Reportbereiche sowie ausdrücklich adressierte offene Measurement-, AVR-Upload- und Dropdown-Portale begrenzt. Grid, Flex, Custom Properties, Media- und Container-Queries, lokale Bilder, Gradients, Schatten, Transitions und `theme-…`-Keyframes sind möglich. Die lokale Schrift wird bei `layout.typeface:"custom"` als `VyreCommunityFont` bereitgestellt. Selektoren dürfen vorhandene IDs, Klassen und `data-vyre-component` verwenden. Für Scrollbars, Slider und Fortschrittsanzeigen sind die unterstützten WebKit-Pseudoelemente verwendbar.

Zum Schutz der echten Oberfläche werden externe URLs, CSS-Escapes, `@import`, zusätzliche `@font-face`-Regeln, generierter Text (`content`), textverändernde Transformationen und Zugriffe auf geschützte Branding-/Fenstersteuerung ausgeschlossen. `display:none`, versteckte Controls, bestimmte Masken-/Filter-/Blend- und 3D-Effekte sowie unbeschränkte Translationen sind nicht zulässig. Validierte 2D-Translationen, Skalierungen und Rotationen sind statisch und in Keyframes innerhalb der unten aufgeführten Grenzen möglich. Sicherheitskritische CSS-Werte dürfen nicht über Variablen verschleiert werden; Keyframes dürfen keine kontrollverdeckenden Layoutänderungen vornehmen. Diese Sicherheitsgrenzen bedeuten, dass nicht jede gültige CSS-Eigenschaft oder Kombination unterstützt wird.

`position: fixed` ist für den einzelnen Selektor `.navigation` und für einen in `layout.containers` angelegten Container mit einer ID der Form `theme-floating-…` möglich. Andere Selektoren dürfen keine feste Position zuweisen. Offsets erlauben `auto`, 0 sowie begrenzte nichtnegative Pixel- oder Prozentwerte; `z-index` bleibt auf 0 bis 10 begrenzt. Ein Floating-Bereich muss unterhalb der Titelleiste vollständig im Fenster liegen, darf höchstens 40 % der Fensterfläche beanspruchen und benötigt Vorfahren ohne Transform-, Filter-, Perspective- oder Layout-/Paint-Containment. Sichtbare Host-Controls dürfen nicht überdeckt werden. Bei Scrollen, Größenänderungen und Dialogwechseln prüft der Host die tatsächliche Darstellung erneut; Verstöße führen zum Aurora-Fallback. Ion Atlas demonstriert eine echte fest positionierte Navigation im reservierten Seitenbereich.

Der Host prüft beim Anwenden und bei relevanten UI-Änderungen sichtbare Controls, Texte, Diagrammfarben, Branding und Treffbarkeit gegenüber einer Basisdarstellung. Schädliche Effekte führen zum Aurora-Fallback. Die Prüfung deckt die getesteten Zustände ab, ist aber keine formale Garantie für jede Kombination aus CSS, Animation, Viewport, Plugins und dynamischen Inhalten. Theme-Autoren müssen ihre Layouts deshalb in den benötigten Zuständen prüfen.

### 2D-Transformationen und Animationen

`transform` unterstützt `translateX`, `translateY`, `translate`, `scaleX`, `scaleY`, `scale` und `rotate` sowie Kombinationen aus bis zu acht dieser Funktionen. Translationen verwenden `px` oder `%` (einheitenlose Null ist erlaubt); die Summe der absoluten Beträge je Deklaration beträgt höchstens 100 px beziehungsweise 20 %. Skalierungsfaktoren und ihre Produkte je Achse liegen zwischen 0,5 und 3. Rotation erlaubt `deg`, `grad`, `rad` und `turn` bis insgesamt 360 Grad je Deklaration. Die Einzel-Eigenschaften `translate`, `scale` und `rotate` folgen denselben Regeln. `transform-origin` unterstützt bis zu zwei Richtungswörter, Null oder Werte von 0 bis 100 in `%` beziehungsweise `px`. Variablen in diesen sicherheitskritischen Werten, 3D, Matrix, Perspective und beliebige andere Funktionen sind gesperrt.

Keyframes heißen `theme-…` und enthalten `from`/`to` oder Prozentpositionen zwischen 0 und 100. Pro Theme sind höchstens 32 Animationen mit je 32 und insgesamt 128 Keyframe-Regeln möglich. Erlaubte Keyframe-Eigenschaften sind `transform`, `translate`, `scale`, `rotate`, `opacity`, `background-color`, `border-color`, `box-shadow`, `outline-color`, `fill` und `stroke`. Die Opazität in Keyframes muss mindestens 0,75 betragen; vollständiges Ausblenden ist zum Schutz der Host-Oberfläche ausgeschlossen. Der Host versieht Definitionen und Verweise mit einem Theme-spezifischen Namensraum, sodass sie keine Host-Keyframes überschreiben.

Unterstützt werden `animation` und die zugehörigen Eigenschaften `animation-name`, `animation-duration`, `animation-delay`, `animation-timing-function`, `animation-iteration-count`, `animation-direction`, `animation-fill-mode` und `animation-play-state`. Pro Liste sind bis zu vier Animationen erlaubt; Dauer und Betrag der Verzögerung liegen jeweils bei höchstens 120 Sekunden, die Wiederholungszahl bei höchstens 100 oder `infinite`. Timing erlaubt die üblichen `ease`-/`linear`-Kurven, begrenzte `cubic-bezier`-Werte zwischen 0 und 1 sowie `steps` bis 60. CSS-Variablen und `!important` sind für diese Angaben nicht erlaubt. Animationen dürfen ausschließlich eigene definierte Keyframes referenzieren.

`transition` und seine Einzelangaben unterstützen dieselben Zeit- und Timing-Grenzen sowie `transform`, `opacity`, `color`, `background-color`, `border-color`, `box-shadow`, `outline-color`, `fill` und `stroke`; `all` und Layout-Eigenschaften sind ausgeschlossen. Animations- und Transition-Zuweisungen sind auf bereits freigegebene Bereiche ohne interaktive Elemente und ohne interaktive Vorfahren oder Nachfahren begrenzt. Sicherheits- und Erreichbarkeitsprüfungen bleiben bestehen; während aktiver Theme-Effekte wird die Darstellung zusätzlich regelmäßig geprüft. Je nach Layout können daher auch syntaktisch gültige Effekte abgelehnt oder nicht auf interaktive Elemente angewendet werden.

```css
@keyframes theme-float {
  0%, 100% { transform: translateY(0px) rotate(0deg) scale(1); opacity: 1; }
  25% { transform: translateY(-4px) rotate(2deg) scale(1.02); opacity: .9; }
  50% { transform: translateY(-8px) rotate(0deg) scale(1); opacity: 1; }
  75% { transform: translateY(-4px) rotate(-2deg) scale(1.02); opacity: .9; }
}
.metric { animation: theme-float 4s ease-in-out infinite; transform-origin: center center; }
```

Beim Theme-Wechsel ersetzt der Host das vorhandene Stylesheet einschließlich der Keyframes; erneut aktivierte Themes sammeln keine Definitionen an. Bei `prefers-reduced-motion: reduce` schaltet der Host Theme-Animationen und -Transitions ab. Die Laufzeitprüfung ist keine formale Garantie für jeden Zwischenzustand oder jedes Layout. Die ausgeführten Electron-Funktions- und Sicherheitsprüfungen sowie ihre Grenzen stehen im `SDK-GESAMTABNAHME-TESTBERICHT.md`.

### Praktisches Layout- und CSS-Beispiel

Die folgenden Ausschnitte passen in die `layout`-Definition beziehungsweise `style.css` eines gültigen Theme-Ordners. Der Container nimmt einen echten vorhandenen Button auf; die Ereignisprüfung kann eine Verschiebung ablehnen, falls dadurch eine Host-Bindung verändert würde.

```json
{
  "containers": [{"id": "theme-system-tools", "into": "view-system", "direction": "column"}],
  "moves": [{"id": "peqImportButton", "into": "theme-system-tools"}]
}
```

```css
#theme-system-tools { display: flex; gap: 12px; padding: 16px; }
#peqImportButton { border-radius: 12px; background: linear-gradient(120deg, #302040, #514070); }
@media (max-width: 1100px) { #theme-system-tools { gap: 8px; } }
```

`examples/Obsidian Wave/theme.json` enthält ein vollständiges Manifest mit zusätzlichen Grid-Regionen, Reihenfolgen und Bewegungen; `style.css` demonstriert Assets, Animationen und responsive Regeln. In Chromium DevTools können `data-vyre-component`-Attribute inspiziert werden. Ein Element mit `ambiguous` gekennzeichneter Identität darf nicht einzeln per Layoutbewegung angesprochen werden.

### Aktuelle native Oberfläche

Die [SDK-Referenz](#current-host-surfaces) dokumentiert die Haupttabs, die sieben aktuellen AVR-Seiten, Receiver-Auswahl und Quick Select, die Measurement Suite, das Subwoofer-Pegelmeter, den AVR-Upload, Current Session und die App-Einstellungen. Sie enthält stabile Selektoren, Zustände und Standardwerte der dokumentierten CSS-Tokens. Die Tokens sind optional. Bestehende Theme-Manifeste, Sidebar-Positionen und Skalierungen verwenden weiterhin das Theme-SDK v1.

Die Skalierung 50%, 75%, 100%, 125%, 150%, 175% und 200% bleibt eine Nutzereinstellung. CSS-Regeln für Measurement Wizard, AVR-Upload oder Auswahldialog müssen ausdrücklich die Portal-ID oder einen neuen `data-vyre-theme-part`-Selektor verwenden. Bestehende allgemeine Regeln behalten ihren bisherigen Geltungsbereich. Measurement Wizard und AVR-Upload lassen sich nur im geöffneten Zustand gestalten. Neue Registry-Einträge aus diesen Ansichten sind Styling-Hinweise. Ein Theme erhält darüber keine Receiver-Daten oder Bedienrechte. Die AVR Suite bietet kompakte Zahlenfelder und separate Einheiten. Die Pegelbuttons werden mit `.suite-level-step[data-direction]` und die gemeinsame Subwoofer-Zeile mit `.suite-level-all` gestaltet. Der Host behält die 0,5-dB-Schritte, Grenzwerte und den Schreibzugriff bei. Offizielle Branding-Elemente bleiben geschützt. Für den Hintergrund der Topbar, ihre Trennlinie und den sichtbaren Theme-Namen stehen gezielte Farbtokens bereit.

### Branding und Reports

Logo und App-Name bilden die vorhandene geschützte Host-Gruppe `.brand`; sie können gemeinsam, aber nicht getrennt bewegt werden. Version und Copyright sind zwei eigenständige geschützte Host-Knoten. Der native Fenstertitel und die Fenstersteuerung bleiben an ihrem Platz. Inhalt, Logo und Texte werden ausschließlich vom Host bestimmt und nicht kopiert oder durch das Theme ersetzt.

`layout.brandingPosition: "top"` und `"bottom"` behalten ihr bisheriges Verhalten. Optional ordnet `layout.brandingLayout` stattdessen alle drei Originalknoten über `into`, `direction` (`row` oder `column`) und die vollständige Reihenfolge `order` an. `into` erlaubt `rail-top`, `rail-bottom`, `topbar` oder die ID eines leeren Theme-Containers, der unmittelbar in `branding-rail` beziehungsweise `branding-topbar` angelegt wurde. `brandingPosition` und `brandingLayout` dürfen nicht gleichzeitig angegeben werden. Beispiel innerhalb von `layout`:

```json
{
  "containers": [{"id": "theme-branding", "into": "branding-rail", "direction": "column"}],
  "brandingLayout": {"into": "theme-branding", "direction": "column", "order": ["brand", "version", "copyright"]}
}
```

Die neuen Containerziele stehen ausschließlich für dauerhaft sichtbare Hostbereiche. Seitenabhängige Overview-Bereiche, Dialoge, frei gewählte DOM-Ziele und Container mit weiteren Elementen sind für Branding ausgeschlossen, damit die offiziellen Angaben nicht beim Seitenwechsel verschwinden oder Bedienelemente überdecken. Bei `topbar` wird der obere Arbeitsbereich unterhalb der Titelleiste angeheftet; die native Titelleiste selbst bleibt geschützt. Der Host prüft die verschobenen Originalknoten auf Sichtbarkeit, Zuschnitt, Kontrast, Verdeckung, Fenstergrenzen und Überlappungen mit Controls. Bei ungeeigneten Fenstergrößen oder Layouts wird das Theme kontrolliert zurückgesetzt. Nach Theme-Wechsel oder Ablehnung stellen die vorhandenen Anker alle Knoten und geänderten Host-Styles wieder her; Theme-Container werden entfernt. Die Prüfungen sind konservativ und keine formale Garantie für sämtliche dynamischen Zustände. Die ausgeführten Branding- und Fenstergrößenprüfungen sowie ihre Grenzen stehen im `SDK-GESAMTABNAHME-TESTBERICHT.md`.

 Native Kurven und Reports verwenden die aktiven Theme-Farben. HTML-Reports betten die ausgewählte lokale Theme-Schrift ein und verwenden die Host-Reportpalette. Theme-Hintergrundbilder werden im Report ausgeblendet. Ein Themewechsel ändert keine DSP-Berechnungen oder Exportdaten.



### Target Curve Studio dashboard

The Target Curve Studio exposes additive theme roles `target-studio-dashboard`, `target-studio-card`, `target-studio-library`, `target-studio-configuration`, `target-studio-preview`, `target-studio-editor`, `target-studio-import-export`, `target-studio-apply`, `target-studio-library-dialog`, `target-studio-library-item`, and `target-studio-graph`. Existing target controls and plugin settings remain host-owned. The library includes built-in, custom and plugin targets; its preview uses the actual available target points.

Cards accept `--vyre-target-studio-art` (a local theme image), `--vyre-target-studio-art-size`, `--vyre-target-studio-art-position`, and `--vyre-target-studio-art-opacity`. Built-in themes use their bundled artwork; custom themes may provide their own. `--vyre-target-grid`, `--vyre-target-text`, `--vyre-target-curve`, `--vyre-target-point` and `--vyre-target-band` style the target graph and editor. Checkbox states use the existing `--vyre-checkbox-*` tokens.

```css
[data-vyre-theme-role~="target-studio-library"] {
  --vyre-target-studio-art: url("assets/target-library.png");
  --vyre-target-studio-art-position: center;
  --vyre-target-studio-art-opacity: .45;
}
[data-vyre-theme-role~="target-studio-dashboard"] {
  --vyre-target-curve: var(--cyan);
  --vyre-target-text: var(--muted);
}
```


### Calibration dashboard

The dashboard exposes `calibration-dashboard`, `calibration-session`, `calibration-session-card`, `calibration-process`, `calibration-progress-ring`, `calibration-progress-bar`, `calibration-phase`, `calibration-log`, `calibration-log-entry`, `calibration-report-open`, and `calibration-report-download`. The lower plugin results surface has been removed; plugin result actions remain in the upper action bar. Existing action and guide anchors remain in place. Subwoofer polarity guidance remains in the process log.

The report controls use `#printReport` and `#exportReport`. The visible phase rows are non-interactive; `.is-current` and `.is-complete` reflect observed native engine events, and plugin engines without phase events do not fabricate these states. Elapsed time and activity use `.calibration-elapsed` and `.calibration-current-activity`. Log entries use `data-kind` for `info`, `success`, `warning`, `error`, `action` and `polarity`; their full existing messages remain available.

Session cards support `--vyre-calibration-card-art` and `--vyre-calibration-art-opacity`. The process and log roles separately accept `--vyre-calibration-surface-art` and `--vyre-calibration-surface-art-opacity`; built-in themes reuse isolated artwork tiles and community themes may supply local PNG or WebP assets. `--vyre-calibration-progress`, `--vyre-calibration-track`, `--vyre-calibration-log-info`, `--vyre-calibration-log-success`, `--vyre-calibration-log-warning`, `--vyre-calibration-log-error`, and `--vyre-calibration-log-action` fall back to the active palette. `--vyre-calibration-polarity-color` controls the entire polarity recommendation row and defaults to red; use a legible red for this warning.

```css
[data-vyre-theme-role~="calibration-session-card"] {
  --vyre-calibration-card-art: url("assets/calibration.png");
  --vyre-calibration-art-opacity: .45;
}
[data-vyre-theme-role~="calibration-dashboard"] {
  --vyre-calibration-progress: var(--cyan);
  --vyre-calibration-track: var(--line2);
}
```

### Acoustic Studio dashboard

The host exposes `acoustic-dashboard`, `acoustic-status`, `acoustic-channel-selection`, `acoustic-channel`, `acoustic-measurement`, `acoustic-response`, `acoustic-legend`, and `acoustic-tooltip` roles. Channel tabs retain their `data-channel`, selection state and guide anchors. Measurement cards identify their kind with `data-acoustic-metric="distance"`, `"level"`, or `"crossover"`; unavailable data is shown as such. Existing PEQ, graph, crossover-preview and result selectors remain available. The former Technical Information section is removed from Acoustic Studio; the web and HTML reports retain the technical explanations and channel diagnostics.

Each artwork surface accepts `--vyre-acoustic-card-art` (local PNG or WebP), `--vyre-acoustic-art-position`, and `--vyre-acoustic-art-opacity`. The host fades the image toward the content. Built-in themes provide new isolated atlas tiles for status, channel selection, each metric, and response; community themes without their own artwork retain their palette without inheriting a built-in motif. Colors fall back to `--vyre-surface-raised`, `--vyre-surface-border`, `--vyre-surface-inset`, `--vyre-accent-primary`, and the active palette. `--vyre-acoustic-pending` styles the pending-state label. Existing checkbox and graph tokens continue to apply.

```css
[data-vyre-theme-role~="acoustic-measurement"][data-acoustic-metric="distance"] {
  --vyre-acoustic-card-art: url("assets/acoustic-distance.png");
  --vyre-acoustic-art-opacity: .45;
}
```

Acoustic Studio graph presentation accepts `--vyre-acoustic-graph-top`, `--vyre-acoustic-graph-bottom`, `--vyre-acoustic-grid`, `--vyre-acoustic-axis`, `--vyre-acoustic-glow`, `--vyre-acoustic-curve-fill`, `--vyre-acoustic-crossover`, `--vyre-acoustic-crossover-bg`, `--vyre-acoustic-peq-existing`, `--vyre-acoustic-peq-suggested`, and `--vyre-acoustic-tooltip`. The interactive legend uses `[data-line-style]` and `.acoustic-line-swatch`; `.acoustic-hover-tooltip` displays the existing cursor samples. Keep markers, dashed lines and controls distinguishable. Pending warnings use yellow while the status is stale.

### Start action artwork

The three host action cards use `start-action-card`, `start-action-icon`, `start-action-description`, and `start-action-arrow`; `start-new-project` continues to identify `#newProject`. Cards retain their original handlers and availability. Community themes can provide local images per card with `--vyre-start-card-art`; `--vyre-start-card-art-opacity`, `--vyre-start-card-background`, `--vyre-start-card-border`, `--vyre-start-card-radius`, `--vyre-start-card-accent`, `--vyre-start-card-text`, and `--vyre-start-card-description` control their presentation. The host applies a bottom fade for legibility and respects reduced motion. Built-in themes use isolated atlas tiles; community themes without their own assets retain their palette without inheriting a built-in motif.

```css
#newProject { --vyre-start-card-art: url("assets/new-project.png"); --vyre-start-card-accent: var(--cyan); }
```


### AVR receiver overview

The overview exposes additive roles `avr-overview-receiver`, `avr-overview-controls`, `avr-overview-system`, `avr-overview-live`, `avr-overview-room`, and `avr-overview-speaker`. Existing AVR roles and control IDs remain available. On `avr-page`, optional `--vyre-avr-overview-receiver-art`, `--vyre-avr-overview-controls-art`, `--vyre-avr-overview-room-art`, and `--vyre-avr-overview-live-art` accept local PNG or WebP URLs; `--vyre-avr-overview-art-opacity` adjusts the receiver artwork. Integrated themes receive isolated atlas tiles; community themes without custom artwork use their palette and no built-in image. `--vyre-avr-graphic-accent` and existing AVR surface tokens style the room and speaker markers. Room markers are generated from active receiver channels, not a baked room configuration; unrecognized channels are listed separately. The room is illustrative and does not report physical placement or measured distances. Retain the channel labels, read-only states, input focus, and contrast at different UI scales.


Receiver Overview artwork uses isolated atlas crops; the receiver image blends into its card surface while retaining the complete device at changing card sizes. The room has no baked speaker configuration; its dynamically drawn channel objects follow `--vyre-avr-graphic-accent`. The room scene remains illustrative; speaker identifiers and available directional layouts come from the connected receiver.


The AVR System View renders a frontal theater scene from reported active channel IDs. The `avr-overview-room` and `avr-overview-speaker` roles remain available; speaker nodes expose `data-channel` and `data-kind` (`front`, `center`, `surround`, `back`, `height`, `top`, `dolby`, or `subwoofer`). Colors inherit `--vyre-avr-graphic-accent`, `--vyre-avr-speaker-text`, and the active surface palette. Channel positions represent channel roles, not verified physical locations. Unknown IDs and unsupported directional positions are listed separately.


The Receiver Overview uses `--vyre-avr-overview-receiver-art`, `--vyre-avr-overview-controls-art`, and `--vyre-avr-overview-live-art` as optional card background images. Built-in artwork is extracted into isolated tiles and fades into the surface; community themes may supply local PNG or WebP images. `--vyre-avr-overview-art-opacity` controls the receiver image and `--vyre-avr-overview-live-art-opacity` controls the live-status image. Existing control IDs, receiver commands and plugin APIs are unchanged. Keep status text and all control states legible.


The System View combines a speaker-free, neutral frontal room asset with dynamically placed, theme-colored speaker models and a channel list. Front/wide, center, surround, wall-height, ceiling-top, Dolby-enabled and subwoofer nodes retain the `avr-overview-speaker` role and `data-channel`/`data-kind` attributes. The existing `--vyre-avr-overview-room-art` can replace the neutral speaker-free room; `--vyre-avr-graphic-accent` controls the dynamic illumination and speaker highlights. Channel placement is illustrative: the receiver does not supply physical speaker coordinates.


The frontal theater uses one neutral, unlit, speaker-free room asset. Ceiling, wall, floor, furniture and screen illumination derive from `--vyre-avr-graphic-accent` (falling back to the active palette); speaker reflections use the same color. The `avr-overview-room` and `avr-overview-speaker` roles remain available. Separate local, isolated speaker tiles are selected by each reported channel's `data-kind`; `back` distinguishes surround-back speakers. The receiver channel list is authoritative: a shared channel is not expanded into unreported channels. `--vyre-avr-overview-room-art` remains an optional community-theme room override; use an unlit, speaker-free scene with the same frontal perspective to retain the host lighting and dynamic placement.

The former `bass-management` AVR Suite page and navigation item were merged into `audio`; theme selectors should target the Audio page for bass controls.

The former `inputs` and `video-hdmi` AVR Suite pages were merged into `inputs-hdmi`; theme selectors should target the shared page.

The former AVR Suite `network` page is part of `general`; theme selectors should target the General page.

The former AVR Suite `zones` page is part of `general`; zone cards use `data-zone` and retain receiver-provided controls.

App Settings uses theme cards (`.settings-theme-grid` and `.settings-theme-preview`) for theme selection. `#desktopTheme` remains an internal hidden data source and must not be made visible or interactive. The achievement hero accepts `--vyre-app-settings-trophy-art` for local PNG or WebP artwork.

The embedded and exported calibration report share a standalone dashboard. Report surfaces use the active validated palette and font; the theme report image, when available, is embedded in the exported document and faded beneath the report. The report remains a sandboxed standalone document and does not run community theme scripts or layout code.

Acoustic response axes and cursor labels use the common 75 dB relative SPL reference, not absolute SPL. Target-deviation and correction graphs retain their own zero; theme code must not re-normalize series or infer absolute SPL.

### Upload to AVR dialog presentation

The host-owned upload dialog uses the active theme’s receiver artwork (`--vyre-avr-overview-receiver-art`, falling back to the built-in `--avr-overview-art-receiver` where available), dialog colors and existing receiver, preset and progress tokens. Community themes may provide the artwork token; without one the receiver card remains usable with the theme surface. The artwork is decorative and does not indicate receiver identity or reachability. Existing selectors and interactions remain supported. The heading uses `.avr-dialog-heading`, `.avr-dialog-heading-icon` and `.avr-dialog-subtitle`; `.avr-details` also covers the polarity disclosure, and channel labels use `.avr-channel-list` and `.avr-channel-chip`. Status continues to be exposed through `.avr-status[data-state]`, and preset actions remain host-controlled. No receiver or upload authority is exposed to themes or plugins.

### Measurement Wizard presentation

The eight-step host wizard uses the shared receiver-room renderer for `.measurement-system-preview`. This preview illustrates the confirmed receiver layout or explicitly marked planned changes; it is not measured speaker placement. `.measurement-selection-list` and `.measurement-selection-item` contain the separate measurement-channel controls. `.measurement-setup-controls`, `.measurement-setup-visual`, `.measurement-receiver-card`, `.measurement-step`, `.measurement-step-number` and `.measurement-step-label` are presentation surfaces. Themes can use existing dialog, receiver, measurement, room and palette tokens; no receiver data, mutation authority or measurement actions are added to the theme or plugin API.

### Measurement Wizard preparation artwork

The Guide step exposes `--vyre-measurement-guide-microphone-art`, `--vyre-measurement-guide-height-art`, `--vyre-measurement-guide-subwoofer-art`, `--vyre-measurement-guide-quiet-art`, and `--vyre-measurement-guide-calibration-art` on `#measurementWizard`. Set any of these to a local theme image, for example `url(assets/guide-mic.webp)`, to replace that illustration independently. Images are decorative; the host retains the instructional text and file controls. Built-in artwork uses the active accent and surface colors, and custom images inherit the same overlays. Theme images follow the normal local asset validation and size limits.

### Measurement Wizard placement

The Placement step reuses the AVR Suite's dynamic 3D room and shows an illustrative sampling pattern around the main listening position. `.measurement-placement-layout`, `.measurement-placement-visual`, `.measurement-placement-room`, `.measurement-placement-details`, `.measurement-placement-list`, and `.measurement-placement-item[data-state]` expose the page styling; states are `current`, `completed`, and `pending`. Text alongside the markers also identifies the states. The optional `--vyre-measurement-placement-current`, `--vyre-measurement-placement-completed`, and `--vyre-measurement-placement-pending` paint tokens customize the list. The 3D markers use the theme's existing `--cyan`, `--green`, and `--muted` colors. These coordinates are a visual suggestion and do not modify measurement data or receiver settings. They follow the [Denon Audyssey setup guidance](https://manuals.denon.com/AVCA1H/EU/EN/GFNFSYhguxmdhl.php): first measure at the main listening position, then place subsequent measurements within 60 cm.

### Measurement Wizard live measurement

The Measuring step uses `.measurement-measuring-layout`, `.measurement-measuring-room`, `.measurement-measuring-details`, `.measurement-measuring-legend-item[data-state]`, and `.measurement-measuring-channel[data-state]`. States are `waiting`, `active`, `done`, and `error`; text communicates each state independently of color. `--vyre-measurement-live-active`, `--vyre-measurement-live-done`, and `--vyre-measurement-live-error` customize the status cards and legend. The shared 3D room highlights actual mapped receiver outputs using `--cyan`, `--green`, `--muted`, and `--red`. Shared subwoofer measurements illuminate all selected physical outputs assigned to that measurement. These are presentation-only surfaces and do not modify measurement or receiver state.

### Measurement Wizard completion

The completion step exposes `.measurement-complete-hero`, `.measurement-complete-warning`, `.measurement-complete-summary`, `.measurement-complete-card`, `.measurement-complete-actions`, and `.measurement-complete-action`. The existing `#measurementSaveOriginal` and `#measurementContinueCalibration` controls remain host-owned actions in the persistent footer. `--vyre-measurement-complete-success` and `--vyre-measurement-complete-warning` control the status accents. Themes may replace the optional action artwork using local assets in `--vyre-measurement-complete-save-art` and `--vyre-measurement-complete-continue-art` on `#measurementWizard`; existing AVR upload and receiver artwork are the fallbacks. These selectors are presentation-only and cannot change measurement data or action availability.

Many built-in raster artworks use WebP to reduce packaged size; the four native Aurora-family global backgrounds are PNG, and some other built-in resources also retain their existing formats. This does not change the community theme format: validated local PNG, JPEG, WebP and restricted SVG assets remain supported in theme folders and existing PNG references do not need to be migrated.

Measurement Wizard buttons use `--vyre-measurement-button-text`, `--vyre-measurement-button-background`, `--vyre-measurement-button-border`, and `--vyre-measurement-button-accent`; primary actions additionally accept `--vyre-measurement-primary-text`, `--vyre-measurement-primary-border`, and `--vyre-measurement-primary-background`. The microphone file chooser uses the same button tokens and retains its native accessible file input. The placement status list and 3D room are also used when reviewing a completed position; the selected completed position has `data-selected="true"` alongside `data-state="completed"`.


### Guided calibration settings

Expert-only Calibration Settings remain visible in Guided Mode with `data-guided-locked` and an `aria-disabled` state. The host-owned `.guided-expert-hint` displays “Available in Expert Mode”; themes may set `--vyre-guided-locked-hint` for its text color. Host controls remain noninteractive and are not guide targets. Their original state is restored when Expert Mode resumes. Existing plugin settings retain their documented Guided Mode placements and permissions.

### 3D room and report artwork

The AVR overview and Measurement Wizard room host accept the optional `--vyre-room-wall-color`, `--vyre-room-panel-color`, `--vyre-room-floor-color` and `--vyre-room-fabric-color` CSS colors. `--vyre-room-screen-art` accepts a validated local PNG, JPEG, WebP or restricted SVG image as `url("assets/name.webp")`. It replaces only the decorative screen image; all speaker positions, models, states and controls remain host-owned. If the image cannot be loaded, the procedural screen remains. The report embeds the resolved room tokens when available, so the exported report does not fetch theme files. For consistent report appearance set these tokens on the AVR room host or an inherited theme surface.

Set `--vyre-report-background-art:url("assets/report.webp")` in theme CSS to select a specific report background. The image is validated and embedded locally like other theme assets; without the token the previous first-image fallback remains. PNG, JPEG, WebP and restricted SVG are supported. Images must remain decorative and readable text, interaction and official branding remain protected. The supplied Ion Atlas and Obsidian Wave examples illustrate optional room, report, guide and responsive card styling.

The official application branding and report runtime remain host-owned. Community themes may replace supported speaker and furniture geometry using the bounded declarative `roomModels` contract below; arbitrary external 3D files, executable content and replacement of protected branding remain unsupported. Existing region and component-move safety rules still apply. In particular, not every new dialog and card is a movable layout region; CSS styling is available only within the documented scoped surfaces. Community themes must not rely on arbitrary DOM, network access or unvalidated local resources.

Additional additive visual roles for the current host UI are `room-stage`, `measurement-room-preview`, `measurement-guide-card`, `measurement-guide-image`, `measurement-calibration-image`, `measurement-complete-summary`, `measurement-complete-card`, `measurement-complete-action`, `avr-speakers-grid`, `avr-speakers-card`, `avr-amplifiers-grid`, `avr-amplifiers-card`, `avr-audio-grid`, `avr-audio-card`, `avr-inputs-grid`, `avr-inputs-card`, `avr-general-grid`, and `avr-upload-card`. Use `[data-vyre-theme-role~="…"]`; dynamic roles exist only while the host surface exists. They allow scoped CSS, not DOM moves or replacement of host actions. The existing per-card `data-*-card` attributes distinguish individual artwork and ordering targets.


### Declarative 3D room models

A folder theme or standalone theme manifest may optionally declare `roomModels`. Its keys are `floor`, `sub`, `center`, `ceiling`, `enabled`, `wall`, `stand`, `sofa`, and `sideboard`; each value is an array of 1–32 parts. A part is exactly `{"shape":"box","position":[0,0,0],"size":[0.52,0.52,0.5],"color":"#18232b"}`. `shape` is `box`, `sphere`, or `cylinder`; position and size use scene metres, position coordinates must be finite and within ±2, and each size coordinate must be between 0.005 and 3. Colors are six-digit hex. Coordinates are relative to the original model center (for a stand, relative to its base); speaker fronts face local +Z. Unspecified kinds retain built-in models. Active measurement states, labels, channel routing and furniture placement remain host-owned. Only data geometry is accepted: no glTF, external references, arbitrary textures, scripts or shaders. The validated declarations are embedded in exported offline reports. Both example themes include small sample models.

For the measurement glow, `--vyre-room-measurement-sprite` sets a validated local image; `--vyre-room-floor-sprite`, `--vyre-room-sub-sprite`, `--vyre-room-center-sprite`, `--vyre-room-ceiling-sprite`, `--vyre-room-enabled-sprite`, `--vyre-room-wall-sprite`, and `--vyre-room-stand-sprite` override it per speaker kind. State colors and brightness remain host-controlled.

### Dynamic surface grids

Optional `layout.surfaceGrids` reorders whole sibling cards while preserving their controls, event paths, and keyboard traversal. Each named grid takes `columns` (1–4), `gap` (0–40 pixels), and an `order` containing every listed card exactly once. Available names and card keys are:

- `app-settings-general`: `scale`, `folder`
- `avr-upload-presets`: `1`, `2` (available receiver presets only)
- `calibration-settings`: `target`, `spatial`, `advanced`, `shaker`, `crossovers`, `boost`, `room-mode`, `peq`
- `target-dashboard`: `library`, `configuration`, `workspace`
- `target-workspace`: `preview`, `editor`, `import`, `apply`
- `calibration-dashboard`: `log`, `process`
- `avr-overview`: `receiver`, `controls`, `system`, `live`
- `avr-general`: `general`, `volume`, `network`, `connection`, `zones`, `quick`
- `measurement-setup`: `settings`, `preview`
- `measurement-placement`: `preview`, `details`
- `measurement-measuring`: `preview`, `details`
- `measurement-complete`: `receiver`, `speaker-configuration`, `measurement-positions`, `measurement-channels`
- `avr-upload-info`: `audyssey`, `speaker-layout`, `subwoofers`, `current-preset`
- `avr-speakers`: `configuration`, `layout`, `level`, `distance`, `crossover`, `shaker`
- `avr-amplifiers`: `assign`, `preout`, `terminals`
- `avr-audio`: `bass`, `sublevels`, `sound`, `audyssey`
- `avr-inputs`: `inputassign`, `rename`, `visibility`, `video`, `formats`, `sourcelevel`
- `measurement-guide`: `microphone`, `height`, `subwoofer`, `quiet`

Example: `"surfaceGrids":{"measurement-guide":{"columns":2,"gap":16,"order":["microphone","height","subwoofer","quiet"]}}`. Columns shrink responsively when space is limited. The host reapplies the layout to dynamically recreated cards and restores original styles on theme change. The normal presentation and control safety checks still apply. Other pages and dialogs retain their documented scoped CSS and existing layout/move restrictions; this is not a general DOM relocation API.

### Built-in artwork inventory

Static source inspection covers `aurora-minimal`, `golden-aurora`, `heart-aurora`, `verdant-nocturne`, `neon-mirage`, `gta-vi-special`, `purple-haze`, `universe`, `silver-glass`, `midnight-orchid`, `retro-frequency`, `arcade-legend`, and `spectral-nexus`. Each ID has an individual Settings artwork atlas and a Measurement Guide atlas; all 55 additional atlas resources named by `desktop/prepare-renderer.cjs` and the five Measurement Guide default files are present. The host chooses atlas tiles using the same ordered IDs, and retains PNG/JPEG/WebP/restricted-SVG support for validated community artwork. This source inventory does not establish decoded image quality, visual appearance, or runtime layout validity.

Measurement position badges support `--vyre-room-position-art` and state-specific `--vyre-room-position-current-art`, `--vyre-room-position-completed-art`, and `--vyre-room-position-pending-art`. These validated images appear subtly behind the host-owned number and state outline. Individual Guide images can use `--vyre-measurement-guide-art-size` and `--vyre-measurement-guide-art-position` on each guide card.

### Additional background and speaker artwork

`--vyre-theme-background-art:url("assets/background.webp")` declares an optional validated image behind application surfaces; it is extracted by the theme loader and does not change or cover official branding. The same local image formats and bounds apply as for other theme CSS resources. Themes without the token retain the existing background.

The native Aurora, Golden Aurora, Heartbeat (`heart-aurora`) and Verdant Nocturne themes include individual PNG backgrounds. The host embeds each image and uses it both behind the application and on its Appearance selection card. Theme selection, persistence and the existing community asset formats are unchanged. Other bundled previews use their corresponding embedded preview assets. Community-theme cards without a bundled preview use the host's fallback; declaring `--vyre-theme-background-art` does not currently register a custom preview image.

For the built-in Universe, Silver Glass and Midnight Orchid dock layouts, the host clips scrolling content above the fixed version and copyright while painting a single shared theme background behind the content and transparent footer. The dock has a separate clearance when needed. This is a built-in layout behavior, not a general community dock API. Branding remains protected, and overlapping visible interactive controls are rejected; overlap diagnostics identify the control and branding element. Clipped portions of controls are excluded from that overlap comparison, while actual visible overlaps remain subject to validation.

The legacy two-dimensional speaker representations also expose `--vyre-avr-overview-speaker-tower-art`, `--vyre-avr-overview-speaker-center-art`, and `--vyre-avr-overview-speaker-sub-art`. Theater sprites accept `--vyre-avr-theater-front-art`, `--vyre-avr-theater-center-art`, `--vyre-avr-theater-surround-art`, `--vyre-avr-theater-back-art`, `--vyre-avr-theater-subwoofer-art`, `--vyre-avr-theater-height-art`, `--vyre-avr-theater-top-art`, and `--vyre-avr-theater-dolby-art`. Each takes a validated local image URL and falls back to the existing built-in sprite. These are separate from declarative 3D geometry and preserve the host's channel labels and controls.

The optional local `--vyre-theme-logo-art` image appears as a separate decorative community emblem in the toolbar. It does not replace, alter, or grant access to the official branding. The loader validates and embeds the image using the same PNG, JPEG, WebP and restricted SVG rules as other theme assets.
