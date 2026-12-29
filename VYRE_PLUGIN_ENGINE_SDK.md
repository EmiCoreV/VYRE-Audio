# VYRE Audio — Community Plugin and Engine SDK

Standalone authoring reference for the current VYRE Audio desktop implementation. This handbook includes the plugin package schema, Universal Extension API v1, Independent Engine API 2, execution lifecycle, validation and troubleshooting.


This is the release contract for external developers. Plugins run untrusted code in isolated renderers, not in the native host or DSP process. Examples below describe data shapes and are not a complete calibration engine or a distributable plugin.

## Contents

- [VYRE Universal Extension API](#vyre-universal-extension-api)
- [Native phase modeling and candidate selection](#native-phase-modeling-and-candidate-selection)
- [Completed calibration integration](#completed-calibration-integration)
- [Native algorithm replacement contracts](#native-algorithm-replacement-contracts)
- [Manifest and installation reference](#manifest-and-installation-reference)
- [Extension declarations and contract examples](#extension-declarations-and-contract-examples)
- [Independent Engine API 2](#independent-engine-api-2)
- [Package, capability and UI integration reference](#package-capability-and-ui-integration-reference)
- [Native DSP smoothing replacement v1](#native-dsp-smoothing-replacement-v1)
- [Additional Universal Extension contracts](#additional-universal-extension-contracts)
- [Replacement composition and implementation boundaries](#replacement-composition-and-implementation-boundaries)
- [Third-party notices](#third-party-notices)

## VYRE Universal Extension API

The universal API exposes `vyre.crossover`, `vyre.subwoofer` and `vyre.dspSmoothing` with operation `replace`, `vyre.crossover` with `constrain`, `vyre.speakerEq` with `transform`, `vyre.targetCurve`, `vyre.ui`, `vyre.settings` and `vyre.measurements` with operation `extend`, and `vyre.calibration` with `observe`; all use contract version 1. They use the existing native integrations, sandbox and mandatory safety checks. Reading existing measurements through `api.measurements` requires the separate `measurements:read` permission; supplying measurements through `vyre.measurements` does not grant that read permission. Unsupported points, operations, versions and permissions fail closed.

Declare the extension in the existing plugin manifest (other required metadata omitted):

```json
{
  "capabilities": ["algorithm-replacement"],
  "permissions": [],
  "extensions": [
    {"extensionId":"my-crossover", "point":"vyre.crossover", "operation":"replace", "contractVersion":1, "permissions":[]}
  ]
}
```

Ownership comes from the validated plugin ID and is bound to the existing manifest/code digest. `extensionId` is unique within the owning plugin. The plugin entry and values passed to it are exactly the existing [crossover contract](#native-algorithm-replacement-contracts): in particular `api.stage` remains `crossover-v1`, `api.mode` is `replace`, and the input and output retain version 1. The entry point is sandboxed as before, with the existing timeout, cancellation, memory and digest checks.

For the subwoofer stage, use `point:"vyre.subwoofer"` with `operation:"replace"` and `contractVersion:1`; the existing `subwoofer-optimization-v1` contract and topology restrictions apply. Both universal points may be declared in the same manifest with distinct extension IDs.

## Native phase modeling and candidate selection

The native engine can evaluate eligible completed calibration candidates using complex speaker and subwoofer integration. Eligible final native evaluations use the modeled complex response of the finite, profile-specific FIR before AVR filterbank decomposition; the input includes the combined exported automatic and manual EQ. Earlier candidate searches and paths without suitable final data can still use analytical biquad or reconstructed minimum-phase models. These models are not acoustic remeasurements and do not establish the AVR's actual filter reconstruction, wire quantization or internal phase. No new phase API, permission, ADY format or plugin contract is introduced.

Eligible native calibrations can also run a bounded final crossover refinement. It begins with the existing target-independent reference and considers only eligible safe stages, preserving user manual choices. Replacement/transform extensions, measurement-provider runs, smoothing audits and certain other paths are excluded from this extra refinement. Independent Engine API 2 results do not automatically acquire the native FIR model; plugin and engine outputs must not be assumed to have measured AVR phase.

When polarity inversion is allowed, eligible native runs may independently calculate a restricted and an unrestricted candidate, including single-sub, independently measured multi-sub, shared SWMIX and Directional-to-SWMIX paths. Selection uses final training and available holdout data and the existing validation and receiver limits. If no comparable eligible branch pair can be produced, the existing guarded path applies; a shared measurement is not turned into invented individual subwoofer measurements. The chosen complete native result feeds the existing result and export flow. Branch diagnostics and modeled predictions are not a new plugin callback or a stable machine-readable SDK schema.

A crossover-constraint extension is invoked through the existing preflight; when its validated stage snapshot is safe to reuse, the same stages are applied to both native candidates and the final exported crossovers are checked. A measurement provider is likewise not called again for the second candidate: branching requires a complete validated provider snapshot and uses isolated working copies. If the required snapshots or other branch eligibility conditions are absent, independent branching is not enabled. Active subwoofer or crossover replacement, speaker-EQ transform, and native smoothing audit paths retain their existing handling rather than being silently re-run as independent native candidates. Target curve extensions keep their existing content and selection rules. Engine API 2 remains an independent engine and does not inherit these native solver stages.

These changes do not add permissions, change the sandbox or permit fallback after a plugin error. Native calculations can produce different values and take longer when two full candidate branches are eligible; plugin authors should not assume that native output is numerically identical across VYRE releases.

## Native crossover constraints

Declare `{"extensionId":"limits","point":"vyre.crossover","operation":"constrain","contractVersion":1,"permissions":[]}` under the existing `algorithm-replacement` capability. The enable dialog and plugin settings identify that this extension can affect native crossover calculations. The sandbox receives `api.mode:'constrain'`, `api.stage:'crossover-constraints-v1'`, and `input` containing `apiVersion:1`, `stage`, `receiverId`, the sorted, already supported `stagesHz`, measured speaker `channels`, and `allow40HzCrossover`. No raw measurements are included; the separate `measurements:read` permission still applies.

Return `{apiVersion:1, minHz?, maxHz?, allowedHz?}`. Bounds must be finite 40–250 Hz, with minimum no greater than maximum. An optional nonempty `allowedHz` must consist solely of unique stages in `input.stagesHz`. Omitting a field imposes no corresponding restriction. Constraints currently apply to the complete native speaker crossover stage, not to individual channels.

Enabled owners execute in plugin/extension ID order with digest-bound, per-calibration settings and storage snapshots. Each receives the same original candidate list. The host intersects all returned restrictions; order and installation order do not confer priority. Empty intersections, unsupported stages, malformed outputs, changed or disabled owners, timeouts and measured-speaker safety conflicts abort the calibration without unrestricted fallback. The native scorer, pairing and subsequent diagnostics continue to choose and validate the result. The final native channel choices and ADY crossover codes are checked against the constrained set. Manual user crossover overrides and electrical-only export are rejected while a crossover constraint is active. An active crossover replacement conflicts explicitly with crossover constraints; a separately registered subwoofer replacement remains independent. Engine API 2 is unchanged.

## Native speaker EQ transforms

Declare `{"extensionId":"eq","point":"vyre.speakerEq","operation":"transform","contractVersion":1,"permissions":[]}` under the existing `algorithm-replacement` capability. The plugin manager and enable dialog disclose its native speaker EQ effect. In the sandbox, `api.mode` is `transform`, `api.stage` is `speaker-eq-transform-v1`, and `input` contains `apiVersion:1`, `stage`, `frequenciesHz`, `maxBoostDb`, `policy`, and `channels:[{id,correctionDb,minDb,nativeMaxDb,boostLimitDb,maxDb,correctionLimitHz}]`. The 1053 frequencies are the native 10 Hz × 2^(i/96) grid. Each curve is the current automatic speaker correction before manual PEQ; it never includes a subwoofer. Raw measurements require the separate `measurements:read` permission.

Return a **complete replacement curve**, `{apiVersion:1,channels:[{id,correctionDb}]}`, for every supplied channel. Policy `native-bounded-lf-boost-and-cut-transform` permits bounded attenuation from 20 Hz to the active channel correction limit. Between 20 and 250 Hz it also permits raising an original negative native correction toward zero and, if the native boost guards allow it, into positive gain. A neutral or positive native correction may likewise be raised there. Outside that independently justified band, additional positive gain is not released; native cuts above 250 Hz remain protected.

The host derives `boostLimitDb` for each bin from the actual native per-frequency boost limit and existing null protection. The native selected +5/+10 dB automatic-EQ cap still applies, and below 40 Hz the native +2 dB cap applies. When the measured low-frequency or deep-null guard blocks boost, `boostLimitDb` is zero. This information is derived before the sandbox runs, from the same native smoothed speaker measurements and limits. The released band is conservative because native speaker regularization does not couple bins at or below 250 Hz to the 2.5–9 kHz sibilance guard; above 250 Hz the solver does not provide enough per-bin provenance to safely distinguish all protective contributions.

For each bin `minDb` is the native cut bound, `nativeMaxDb` is the original native correction, `correctionDb` is the preceding validated correction, and `maxDb` is the maximum accepted result in that step. Plugins may reverse earlier attenuation inside an eligible LF bin but cannot expand its fixed native boost limit: the bound applies to the accumulated output, not separately to each plugin. If a boost guard blocks a bin, an eligible native cut can still be reduced only to 0 dB. Elsewhere the original and preceding correction limit increases. Below 20 Hz and above the active correction limit values stay unchanged. Unknown or duplicate channels, additional fields, invalid grids, non-finite values and results outside the envelope abort without clipping. The contract remains `contractVersion:1`.

The cap applies to automatic EQ; manual PEQ is added separately. Native export validation rejects combined automatic and manual EQ above +24 dB and automatic EQ above the selected cap. The existing later speaker normalization can transfer gain between curve and receiver trim while verifying their sum; it is not permission to exceed the pre-normalization budget. Passing these software checks does not establish hardware or acoustic clipping freedom.

The host PEQ settings can retain a filter with `enabled:false`; omitted `enabled` means enabled for compatibility with existing settings. Disabled filters are retained for editing but are not included in the active manual PEQ sent to replacement stages or applied by native processing.

For Directional-to-Standard conversion, the individual target assignment `groupTargets.subwoofer` is the single acoustic SWMIX target, and `peq.swmix` is the single shared manual filter bank. The host retains physical `sw1`–`sw4` target and PEQ selections in settings for restoration when conversion is disabled; they are not additional filters in the converted result. Legacy settings without a shared target initialize it from the first subwoofer selection. Physical distance, trim and polarity recommendations remain independent. Global targets and native Directional routing retain their existing semantics. Plugins must use the supplied scope and channel identities; this does not add a new API version or assert independently realized SWMIX output filters.

Enabled transformations run in plugin-ID and extension-ID order. Each receives the previous validated output, in a detached sandbox copy, while every step is checked against the original native safety envelope. Input and output are bounded to 2 MiB; the existing timeout, memory watchdog, cancellation, digest binding and permission checks apply. A per-calibration session snapshots all active constraint and transform owners, settings and storage, including a shared snapshot when the same plugin also owns an independent replacement stage. Deactivation, changed digests or owner changes invalidate the run. The transform is applied before native level analysis, crossover selection, diagnostics, final curves and normal ADY export; normal native headroom and export validation remain active. Changes in the speaker bands used by the native level and bass-integration calculations can consequently change native speaker/subwoofer levels, subwoofer distance and crossover choices; these are recalculated by the native engine rather than controlled directly by the transform. Subwoofer EQ data is never passed to the transform. Electrical-only export rejects an active speaker transform. Independent Engine API 2 engines never invoke the native transform. No speaker-EQ replacement stage is currently registered; independent crossover and subwoofer replacements remain available under their own contracts.

Legacy `replacements` declarations continue to work. A single plugin can declare several supported extensions and can combine a universal crossover declaration with the legacy subwoofer stage. Legacy and universal declarations resolve into one registry: two enabled owners for the same stage, or duplicate extension identities, abort instead of choosing a winner or calling a plugin twice. A plugin failure or an invalid response aborts without native fallback.

## Target curve extensions

Declare `{"extensionId":"targets","point":"vyre.targetCurve","operation":"extend","contractVersion":1,"permissions":[]}` in the existing `extensions` array. The plugin retains `algorithm-replacement` as the existing sandbox capability; no system permissions are granted. On request `api.mode` is `extend`, `api.stage` is `target-curve-content-v1`, and the input carries only the stage and version. Return `{apiVersion:1,curves:[{id,name,description,points}]}`. `description` is optional and `points` are `[frequencyHz, gainDb]` pairs. IDs use lowercase ASCII letters, digits and hyphens. Points must be finite, unique in frequency, within the existing curve domain, and each curve has at least two points.

Multiple plugins and declarations may contribute curves. Each output is validated independently and sorted by plugin, extension and curve ID. The existing sandbox result limit is 32,768 serialized characters; the adapter additionally limits the total to 4096 points per result. The manifest retains its existing 16-declaration and size limits. IDs in the Studio are namespaced by plugin, extension, curve and approved digest, and cannot replace native preset IDs.

Enabled extensions are refreshed by the plugin manager, on detected changes in the plugin folder, and before calibration. The Studio lists them as plugin curves; global and group selections use their actual points. If a selected curve becomes unavailable, its editor copy is cleared. On disable, removal, invalid output or digest change, a selected old curve stays visibly unavailable; calibration cannot silently fall back to another target. Reapproval of an updated plugin produces new digest-bound IDs, requiring a fresh selection. Plugin code always runs in the existing isolated sandbox and never receives host DOM access.

## UI extensions

The [component schema and navigation matrix](#ui-with-calibration-avr-suite-and-measurement-wizard) describe where tabs, Plugin Tool views and settings appear under the two main tabs.

Declare `{"extensionId":"my-ui","point":"vyre.ui","operation":"extend","contractVersion":1,"permissions":[]}` in `extensions`. Each enabled declaration returns `{apiVersion:1,tabs:[{id,title,description,view}]}`; `description` is optional and `view` is `{apiVersion:1,components:[...]}`. IDs are lowercase ASCII letters, digits and hyphens. Tabs are namespaced by plugin, extension, tab and approved digest. Multiple owners and multiple tabs are supported; entries are ordered by their namespaced IDs and never replace native pages.

### Plugin quick access

The host provides a Plugin quick-access button in the main toolbar for Calibration and AVR Suite. It lists registered `vyre.ui` tabs, including tabs with `placement: "calibration"`; selecting an entry opens its existing view or the corresponding Calibration Settings section. The menu also links to plugin management. An enabled plugin without a registered UI tab does not get its own entry; its existing tool or settings remain available in App Settings.

No new manifest field, permission or action contract is required. The menu opens a view and does not execute its buttons automatically: actions still run through the existing validated `tabId`, `action` and `values` flow, including its calibration restrictions. The host refreshes the available entries as UI extensions change. The menu does not expose a plugin connectivity status.

The shared, declarative host renderer accepts `heading`, `paragraph`, `metric`, `button`, `chart`, `input`, `select`, `checkbox`, `slider`, `table`, `row`, and `section`. Each component uses bounded, validated text and values; HTML, CSS, URLs and scripts are not accepted as component fields. Text is rendered as text, not HTML. Input controls have unique IDs; buttons declare an action. A button invokes the owning plugin in the existing sandbox with `input.tabId`, `input.action` and `input.values`, and expects `{apiVersion:1,view:{apiVersion:1,components:[...]}}`. Results replace only that plugin tab's view. A declaration may return at most 64 tabs, component count is limited to 30 per view, and the existing 32,768-character serialized sandbox result limit applies.

Component fields are:

- `heading`, `paragraph`: `type`, `text`; `metric`: additionally `value` (string).
- `button`: `type`, `text`, `action` (lowercase letters, digits, `_` or `-`).
- `input`: `type`, `id`, `text`, `value` (string); `select`: the same plus `options` (unique strings).
- `checkbox`: `type`, `id`, `text`, `value` (boolean); `slider`: `type`, `id`, `text`, `value`, `min`, `max`, `step` (finite numbers).
- `table`: `type`, `text`, `headers` (strings), `rows` (equally sized arrays of strings); `chart`: `type`, `text`, and either `points` (finite `[x,y]` pairs, legacy) or `series` as in the multi-series example below.

Optional `action` on a `select` or `checkbox` invokes the same sandbox action contract after the user changes it. The complete current `input.values` is passed, including the changed control. Controls are temporarily disabled while the action runs. The returned view replaces the previous view while preserving its scroll position. Omitting `action` retains the existing button-driven behavior. For example:

```js
{type:'row',text:'',components:[
  {type:'select',id:'channel',text:'Channel',value:'FL',options:['FL','FR'],action:'update-graph'},
  {type:'checkbox',id:'target',text:'Show target',value:true,action:'update-graph'}
]}
```

Multi-series frequency charts use a shared logarithmic frequency axis in Hz, a shared dB axis, and a legend. Each series has a `name`, a `#RRGGBB` color and 2–512 finite `[frequencyHz, levelDb]` points with positive frequencies. At most 16 series and 4,096 points in total are allowed. The original single-series `points` contract and rendering remain supported. Frequency charts display frequency ticks; a legacy single-series chart can request a logarithmic frequency axis with `xScale:'frequency'`. Extended views may group controls with `{type:'row',text:'',components:[...]}` and `{type:'section',text:'Title',open:true,components:[...]}`; nested controls share the existing input and total component limits and may be nested at most three levels.

```js
{type: 'chart', text: 'Front left comparison', series: [
  {name: 'Calibration A', color: '#40bde8', points: [[20, -3], [1000, 0], [20000, -2]]},
  {name: 'Calibration B', color: '#f0a050', points: [[20, -2], [1000, 1], [20000, -1]]}
]}
```

Input IDs are unique within a view and use lowercase letters, digits, `_` or `-`; reserved object keys are rejected. On a button action, `input.values` contains the currently validated controls keyed by their IDs. The action result supplies the next complete `view`; it does not mutate host UI directly.

The host serializes extend calls through the existing isolated execution path, with at most 32 pending calls. Disabling or changing an owner cancels its running action and removes its digest-bound tabs; updated code needs the existing reapproval. UI actions do not receive native engine objects or host DOM access. Plugin tab view state lasts while the registration remains active; persistent declarative settings are provided by `vyre.settings` and can also appear in native VYRE areas as described below. Actions are unavailable while a native calibration is running. There is no dedicated per-action cancel control; the existing cancellation mechanism and plugin deactivation terminate active execution.

## Plugin settings and storage

Declare settings as validated manifest data on the existing universal dispatcher, for example:

```json
{"extensionId":"prefs","point":"vyre.settings","operation":"extend","contractVersion":1,"permissions":[],"settings":[{"key":"enabled","label":"Enabled","type":"boolean","default":true}]}
```

Supported types are `boolean`, `string`, `number`, `select` and `slider`. Numeric fields may provide `min`, `max`, and `step`; selects provide unique string `options`; `group` and `description` supply headings and help. Each declaration supports up to 32 unique keys and the existing manifest permits at most 16 extension declarations. Reserved object keys are rejected. The manifest schema is declarative and validated by the host; it is not executable code. Active settings appear under the owning plugin in the existing Settings UI. In sandbox actions, `api.extensionSettings[extensionId][key]` contains that plugin's validated value snapshot; the existing `api.settings` continues to provide legacy manifest settings.

A `vyre.settings` field of type `boolean`, `slider`, or `select` may additionally declare a `placement`: `calibration` (Calibration Settings), `advanced` (Advanced Options), `target` (Target Curve Studio), or `app` (App Settings / General). The host renders the setting with native controls and the active theme; Guided Mode relocates the `advanced` and `target` placements as described below. For example:

```json
{"extensionId":"prefs","point":"vyre.settings","operation":"extend","contractVersion":1,"permissions":[],"settings":[{"key":"enabled","label":"Enable processing","type":"boolean","default":false,"placement":"advanced"},{"key":"strength","label":"Strength","type":"slider","min":0,"max":10,"step":1,"default":5,"placement":"calibration"},{"key":"mode","label":"Mode","type":"select","options":["A","B"],"default":"A","placement":"target"}]}
```

`placement` is optional; existing `vyre.ui` tabs and unplaced settings remain unchanged. Native controls edit the same digest-bound `api.extensionSettings[extensionId][key]` values as Plugin settings, not a second store. Multiple plugins can contribute controls. Changes are validated by the host and rejected during native calibration or the relevant plugin run; an active calculation uses its captured values. The controls disappear when their plugin is disabled or removed. Existing storage-retention behavior is unchanged. Calibration Settings export/import includes settings from enabled plugins with the `algorithm-replacement` or `engine` capability, including their declared `vyre.settings` fields, whether or not those fields have a placement. Each entry carries the plugin ID and approved digest, legacy settings and extension values. Import applies an entry only to an installed, enabled plugin with the same ID and digest and a matching schema; unavailable, disabled or changed plugins are skipped. Malformed values for a matching plugin are rejected. Import does not install, enable, or reapprove plugins and does not export plugin-private `api.storage`. Plugin code cannot choose CSS selectors, supply HTML, modify the DOM, or access the host renderer. If saved values are invalid under the current schema, use Plugin settings to review and save them before editing the native placements.

### Experience mode and navigation

Expert Mode uses the normal placements below. In Guided Mode, native Advanced Options remain visible but are unavailable for editing, and Target Curve Studio remains disabled; the existing `advanced` and `target` plugin controls are moved together into a collapsed **Plugin Settings** section in the Settings tab. The section appears only when enabled plugins provide controls for those placements. Switching back restores their original positions. `calibration` and `app` remain in their normal locations. The same host-owned controls, values, validation and permissions apply; no plugin manifest or code change is needed. The mode is a global user preference and may change at runtime.

A successful native ADY import can navigate to Settings, and a Guided workflow can navigate at other host-controlled stages. Plugins should not assume the previous page remains selected or infer completion from navigation. Result-bar actions are dynamically registered and refreshed with plugin and result state; invocation requires an exportable native result and the normal busy conditions. An exportable result does not guarantee that the separate plugin snapshot has a non-null `api.results.generation`. A recalculation, edit or project change can withdraw or invalidate the result; do not cache action visibility as evidence that a snapshot is current. Existing plugin tabs and lifecycle contracts are unchanged.

### Native placement contract and example

A placement is a property of an individual `vyre.settings` field, not a separate `vyre.ui` view or a plugin-selected DOM location:

| `placement` | Host-owned area | Supported field types |
|---|---|---|
| `calibration` | Calibration Settings | `boolean`, `slider`, `select` |
| `advanced` | Expert: Advanced Options; Guided: Plugin Settings | `boolean`, `slider`, `select` |
| `target` | Expert: Target Curve Studio; Guided: Plugin Settings | `boolean`, `slider`, `select` |
| `app` | App Settings, General | `boolean`, `slider`, `select` |

The host renders a checkbox, range input or selection menu, respectively, using native UI and the active theme. The plugin ID appears with the label, so contributions from multiple plugins remain attributable. An unplaced setting is still available through Plugin settings. `string` and `number` settings are valid in Plugin settings but cannot declare a native placement. A plugin may not select another location, insert its own markup, style host controls or manipulate the host DOM. `vyre.ui` is the separate declarative plugin-tab mechanism; its input values do not automatically become `vyre.settings` values.

For a standalone declaration in `plugin.json`, the following is a complete manifest shape; it assumes a separately supplied `main.js` function body implementing the declared replacement contract:

```json
{
  "id": "example-processor",
  "name": "Example Processor",
  "version": "1.0.0",
  "author": "Example Author",
  "description": "Illustrative native settings and subwoofer replacement.",
  "apiVersion": 1,
  "capabilities": ["algorithm-replacement"],
  "permissions": [],
  "entry": "main.js",
  "extensions": [
    {"extensionId":"sub", "point":"vyre.subwoofer", "operation":"replace", "contractVersion":1, "permissions":[]},
    {"extensionId":"prefs", "point":"vyre.settings", "operation":"extend", "contractVersion":1, "permissions":[], "settings":[
      {"key":"enabled", "label":"Enable processing", "type":"boolean", "default":false, "placement":"advanced"},
      {"key":"strength", "label":"Strength", "type":"slider", "min":0, "max":10, "step":1, "default":5, "placement":"calibration"},
      {"key":"mode", "label":"Mode", "type":"select", "options":["gentle","normal"], "default":"normal", "placement":"target"},
      {"key":"show_info", "label":"Show information", "type":"boolean", "default":true, "placement":"app"}
    ]}
  ]
}
```

Within the plugin's replacement invocation, read the validated snapshot as `api.extensionSettings.prefs.enabled`, `.strength`, `.mode`, and `.show_info`. These fields do not register callbacks or cause a calibration themselves. Values and the approved plugin digest are captured for the run; the user must run a new calibration after changing them. The host serializes writes, rechecks the owner and digest, and blocks changes while relevant processing is active. Disabled or removed owners lose their native controls; saved values remain. Invalid saved values under a changed schema must be reviewed in Plugin settings before a native control can be edited.

Field keys match `^[a-z][a-z0-9_]{0,31}$` and must be unique within the declaration; reserved keys are rejected. A label is nonempty and at most 80 characters; optional `group` and `description` are at most 80 and 300 characters. A select has 1–20 unique, nonempty string choices of at most 80 characters and its default must be a member. A slider requires finite `min` and `max`; optional `step` must be positive, and default and stored values must lie within the range and on the step grid relative to `min` (or zero when `min` is absent). A boolean default must be a boolean. Unknown fields, placements and mismatched field types are rejected rather than ignored.

Settings are stored in the existing atomic app-settings file. Disabling a plugin or removing its folder retains its data. A changed digest still requires explicit reapproval. Saved values are revalidated against an updated schema: incompatible values remain stored but the UI displays defaults and a warning. Saving a setting intentionally replaces that field; fields absent from the new schema remain preserved within the 32-key limit. No saved data authorizes plugin code. Saving extension settings uses the same bounded frontend queue as extension actions, so an already running UI extension completes first. The host still rejects changes during an active native DSP or engine run; calibration sessions retain their original settings snapshot.

All existing plugin execution paths expose the versioned, plugin-private `api.storage` capability: `version` is 1, `get(key)` returns a detached JSON value or `null` when absent, `set(key,value)`, `delete(key)` and `keys()` operate only on that plugin's namespace. Keys use 1–64 ASCII letters, digits, `.`, `_` or `-`, start with an alphanumeric character, and may not be reserved object keys. Values are finite JSON primitives, arrays or plain objects; nested reserved keys and executable values are rejected. Limits are 128 keys, 65,536 UTF-8 bytes per plugin, 1 MiB total, nesting depth 16 and 8192 nodes per value. There is no filesystem path or additional OS permission.

Storage changes are committed atomically only after a successful, validated plugin result and a fresh digest/enablement check. Concurrent writes against a changed snapshot fail rather than overwrite each other. Data remains after disable or folder removal until the app data is removed; there is currently no per-plugin storage deletion UI. For native calibration, replacement stages of the same owner share a binding with fixed settings and a consistent storage snapshot; a conflicting external storage change aborts rather than silently changing the running calculation.

## Read-only measurement bridge

To request access, add `"measurements:read"` to the **plugin manifest's** `permissions` array; the individual universal extension declaration still uses `"permissions":[]`. The enable dialog discloses the request, and changing the manifest requires digest reapproval. This grants no filesystem, network, Node or operating-system permission. Enabled legacy API 1 and universal-extension sandbox actions receive `api.measurements` with `apiVersion:1`, a `generation` string or `null`, and an asynchronous `query(request)`. Engine API 2 is unchanged.

For example, from an asynchronous plugin function:

```js
const generation = api.measurements.generation;
const info = await api.measurements.query({apiVersion:1, generation, type:'metadata'});
const samples = await api.measurements.query({apiVersion:1, generation, type:'impulse', channel:'FL', position:'0', offset:0, limit:512});
const secondsPerSample = 1 / info.sampleRateHz;
```

Metadata identifies the original input, receiver label, declared subwoofer mode, layout and count when present, and actual channel IDs, roles and position lengths. Routing fields describe the original ADY declaration; they are not a promise that a receiver supports that routing. An SWMIX channel remains one `aggregate-subwoofer` channel; no independent paths are created. Impulse chunks contain finite original samples with their offset and total length. Frequency, phase, complex spectra, calculated results and REW-imported measurements are not yet exposed. No values are invented.

The renderer transfers at most 4096 samples per message to an immutable main-process snapshot (up to 16,777,216 samples, 64 channels, 64 positions per channel and 262,144 samples per position). A transfer expires after 30 seconds without a chunk. A sandbox run is bound to the generation present at its start and may issue at most 128 queries, each returning at most 4096 impulse samples. Loading, removing or changing projects invalidates old generations; a snapshot can temporarily be unavailable while transfer is in progress. The main process verifies the sending sandbox, active plugin capability, explicit permission and current approved digest on each request. Existing sandbox timeout, cancellation and plugin-disable handling apply. UI actions remain unavailable during native calibration.

Metadata reports the original measurement profile's `sampleRateHz` and its `sampleRateSource`. Current native wizard captures, including Basic MultEQ, use 48000 Hz as a `native-processing-assumption`; this is not an independently measured receiver clock. An explicitly profiled imported project can have another supported rate. Historical projects can report `user-selected`; this describes the origin of the stored value, not a current wizard setting. Always use the returned rate and each position's actual sample count for frequency, phase and timing calculations. Plugins perform those analyses themselves. Older projects without a profile retain the existing 48000 Hz assumption.

## Calibration observers

Declare for example `{"extensionId":"watch","point":"vyre.calibration","operation":"observe","contractVersion":1,"permissions":[],"events":["measurement.loaded","measurement.cleared","calibration.started","calibration.completed","calibration.failed","calibration.cancelled"]}`. The manifest retains `algorithm-replacement` as its existing execution capability. A plugin may declare multiple uniquely named observers. Each sandbox invocation has `api.mode:'observe'`, `api.stage:'calibration-observe-v1'` and `input.event`, a versioned object containing `apiVersion:1`, `type`, and, where available, a calculation `session` and measurement `generation`. Return `{apiVersion:1}`; use the existing private `api.storage` for plugin state. A storage change refreshes that owner's existing UI extensions after validation, without exposing native UI objects.

`measurement.loaded` is emitted after the native project has been accepted and its measurement snapshot transfer has completed, if the transferred snapshot contains measurements. The Guided or Expert navigation may already have occurred before the asynchronous event arrives. An import that is cancelled before replacing the current project leaves it intact; after replacement begins, previous measurement and result snapshots are invalidated. A failed import does not publish the rejected project as loaded, and rollback of an assigned failed project clears it. `measurement.cleared` is emitted on invalidation only when a published measurement snapshot existed. A newer transfer supersedes an unfinished one; delayed `measurement.loaded` deliveries for an obsolete generation are discarded. Do not rely on event delivery as a durable record or assume an invalidated previous project is restored after a failed replacement. Calibration events cover actual native full-calibration start, completion, failure and user cancellation. Electrical-only exports and independent Engine API 2 projects are not native calibrations and do not emit these events. Old measurement generations cannot be queried after a project change. Measurement queries still require the explicit `measurements:read` manifest permission; without it a plugin may receive lifecycle events but cannot read measurements.

The Measurement Wizard keeps a position repeat and unresolved channel retries inside its active session. They are not separate `measurement.loaded` events or published measurement snapshots. A successfully finished wizard session is assembled and imported through the normal native project path; publication and observer delivery then follow the same rules as an ADY import. An aborted or failed wizard attempt does not publish an incomplete result.

Events are dispatched in owner/extension order to isolated per-observer queues, with at most 16 pending events per observer, 64 registered observers and four concurrent sandbox executions. Overflow is dropped and reported to the host log; observers have the existing five-second sandbox timeout and memory watchdog. Disable, removal or digest changes cancel active work and remove subscriptions. Observer errors are isolated and logged. To avoid perturbing native replacement sessions, observer storage commits made during calibration are deferred until the native run terminates; conflicting or invalidated commits fail closed. UI refreshes are deferred while native calibration is busy. Events do not wait for observers.


## Contract boundaries and compatibility

Every point in the [capability matrix](#capability-and-point-selection) maps to a specific validated versioned adapter. Plugin authors select only documented declarations; arbitrary new points and stage names are not accepted. Legacy stage declarations keep their contracts and share the ownership checks with universal declarations.

The `vyre.measurements` provider is a separate, single-owner input extension; it is distinct from the read-only measurement bridge. Unknown IDs or operations are rejected rather than passed host objects or guessed capabilities.

## Native calibration result curves

The built-in DSP is named **VYRE Engine V2**. Its persisted selection identifier remains `native`; the engine label is independent of the VYRE Audio application version, plugin `apiVersion`, extension contract version and ADY format. Engine API 2 continues to describe independent third-party engines, not the native engine version. Existing plugin manifests and stage identifiers need no rename.

Request the manifest permission `results:read` to read completed native calibration predictions. The host asks for approval when enabling the plugin. This permission is independent of `measurements:read` and `rew:api`. Enabled API 1 plugins and native extension sandboxes receive `api.results` with `apiVersion:1`, a `generation` string or `null`, and `query(request)`. The snapshot is invalidated when settings or the input measurement change, or a new native calibration starts. Every query is bound to the generation visible when the plugin invocation began; stale generations fail. Up to 1,024 result queries are permitted per sandbox invocation.

```js
const generation = api.results.generation;
if (!generation) throw Error('Native calibration result is not currently available');
const metadata = await api.results.query({apiVersion:1, generation, type:'metadata'});
const calibrationId = metadata.calibrationId;
const curve = await api.results.query({apiVersion:1, generation, type:'series',
  channel:'FL', role:'predicted', offset:0, limit:1024});
```

`calibrationId` identifies the successful native calibration session and remains unchanged when its displayed curves are republished. `generation` identifies one published curve snapshot and must still be used for every query; it changes when the snapshot is replaced. Both are opaque identifiers. A newly completed calibration receives a new ID. A successful result is published only after completion, not while the result view is still being prepared. The configuration, exports and upload contracts are described in [Completed calibration integration](#completed-calibration-integration).

For completed native results, request `calibration:read` in addition to `results:read` to query `type:'configuration'` and to receive the read-only `upload.completed` observer event. The configuration response contains the captured run settings, target data, metadata and available result summaries; oversized or unserializable sections are identified in `unavailable`. Request `exports:read` in addition to `results:read` to query `type:'exports'` for paths that the user has actually saved. Adding either permission requires approval of the changed plugin digest. Paths do not grant filesystem access and are available only for the current result. The upload event includes the ADY source hash, receiver and preset; native uploads also carry the calibration ID, whereas imported ADY uploads do not invent one.

A `vyre.ui` extension can add a host-rendered result-bar button with `placement:'results'` and an `action` ID. The normal sandboxed action contract applies. The [complete API contract and example](#completed-calibration-integration) document the exact shapes and limitations. Independent Engine API 2 result formats are not covered by this native result API.

Metadata includes channel IDs, labels, electrical-channel flag, relative SPL reference, final distance, level, crossover and correction limit when available, and each available series role and point count. `series` returns detached `[frequencyHz, levelDb]` points, up to 1024 per request; use `offset` and `total` for pagination. Available roles are `original`, `target`, `predicted`, `combined` and `coherent` when the native result supplies them. The point shapes and smoothing generally match the displayed curves; Acoustic Studio may apply a separate visual-only shared 40–80 Hz subwoofer reference, which is not applied to plugin series; acoustic series and `referenceSplDb` use the common 75 dB relative SPL display reference; a shape-aligned SWMIX target is a visual comparison and the unaligned reference remains separate. Electrical curves and gain or difference values must not be shifted. The default smoothing is 1/24 octave and users can select 1/48, 1/20 or psychoacoustic smoothing. Existing saved preferences are retained. For acoustic channels, the displayed original and predicted traces include the same final trim and crossover; they are not raw microphone data. Acoustic levels use VYRE's relative reference, not calibrated absolute SPL. Combined/coherent responses are model predictions, not AVR measurements. Acoustic responses and sums use the same 96-points-per-octave grid in their valid ranges and display smoothing is applied after summation. The coherent calculation uses complex finite pre-bank FIR where the filter profile is available; unsupported subwoofer bandwidth remains explicitly idealized. AVR filter-bank reconstruction and wire quantization are not modeled; a denser grid does not increase physical measurement resolution. A magnitude-only curve does not contain measured or reconstructed phase; do not fabricate one. An unavailable channel, curve, result or expired generation fails explicitly.

The optional graph-only `target-reference` and `without-mic` comparison traces are not public series roles. In hosts containing the result-publication fix, their presence does not invalidate the other series or the result generation. `without-mic` is a display comparison of the applied audy2umic contribution, not a separate calibration or a published filter. A null generation can also mean that publication is unavailable, expired or invalidated after a successful calibration; plugins should not assert that calibration was never completed. Older hosts may reject a snapshot containing the microphone comparison trace.

Acoustic Studio PEQ recommendations, pending edits and FIR previews are local display state and are not published as calibrated plugin results. The all-speakers overview is a visual comparison of existing per-channel responses; it does not add a combined channel or a new `api.results` series role. A settings or PEQ change invalidates the published result even when prior curves remain visible for comparison. Undo/redo can restore the settings matching an existing completed result; when the host can establish that the result is current and retains its successful session binding, it may republish it with a new generation and the same `calibrationId`. Recalculate invalidates the snapshot at run start. A successful recalculation publishes a new completed calibration and ID; failure or cancellation restores the prior Acoustic Studio checkpoint for review but does not publish the failed run as a result. In the current implementation the prior plugin session binding is cleared at run start, so undo after a failed recalculation does not guarantee that the old plugin snapshot is republished. The result action can become available again when the native result is exportable even if `api.results.generation` is null; handle that case and query the actual generation rather than assuming a snapshot is present. Re-rendering stale curves for smoothing does not make them current.

A plugin with `rew:api` and `rew:write` can resample a selected curve to a regular REW-compatible frequency grid and send its finite big-endian float32 magnitudes as Base64 to `POST /import/frequency-response-data`. Use a clear identifier such as `VYRE predicted FL`; do not label it as a REW measurement. REW must be running with its local API enabled. This contract does not automatically transmit data, expose the calibrated ADY or provide the independent Engine API 2 result. Existing user-mediated REW file access is unchanged.

## Completed calibration integration

The following contracts are part of this standalone SDK. They apply to completed **native VYRE Engine V2** calibrations. Engine API 2 plugins own their project and output formats and are not represented by this native results API. The application version, native engine version, plugin API version and ADY format version are separate. Existing plugin IDs, the `native` engine selection ID and `*-v1` stage names are unchanged.

### Permissions, IDs and snapshots

Declare `results:read` for read-only access to the completed native curve snapshot. Declare `calibration:read` as well for calibration configuration, run metadata, result summaries and upload receiver details. Declare `exports:read` as well for saved ADY and HTML export paths. Both additional permissions require `results:read`; all are approved through the existing digest-bound plugin approval. Changing a manifest or plugin code requires reapproval. No permission grants general filesystem, network or AVR control.

`api.results.generation` is an opaque string or `null` and is bound to the current plugin invocation. Current-result queries use `{apiVersion:1,generation,type}`; saved-result requests use a persistent reference as described below. A settings change, new native run, including analysis-only, or replacement of the displayed snapshot expires old generations. There are at most 1,024 queries per invocation. An expired query fails. `calibrationId` identifies the successful native calibration and remains the same across display-only snapshot refreshes. Neither identifier is an export path or an assurance that an exported file still exists.

When a result becomes available or is invalidated, the host refreshes registered plugin views so they can use the current generation. A successful UI action's `api.storage` changes are committed before a subsequent action and cause the owning plugin's views to refresh. Each invocation still receives a fresh snapshot; do not retain a generation from an earlier invocation.

The `metadata` and paginated `series` queries are described above. For `series`, provide `channel`, `role`, `offset`, and `limit` between 1 and 1024. Supported roles, when available, are `original`, `target`, `predicted`, `combined`, and `coherent`. Curves are predictions and use VYRE's relative level reference.

With `calibration:read`, `type:'configuration'` returns `{apiVersion:1,generation,calibrationId,configuration,runMetadata,result,unavailable}`. `configuration` contains the completed run's options, correction limits, selected targets and target assignments, microphone and PEQ settings. `runMetadata` includes available application version, model, input hash and configuration hash. `result` contains the engine identity, algorithm revision, routing, quality summaries and warnings when available. Large individual measurement payloads are omitted; original measurements remain governed by `measurements:read`. Each JSON section is limited to 4 MiB. Sections that cannot be serialized or exceed the limit are `null` and are identified in `unavailable`; curve queries remain available. No intermediate or discarded candidate is published as the completed result.

With `exports:read`, `type:'exports'` returns `{apiVersion:1,generation,calibrationId,ady,html}`. The paths are absolute strings or `null` until a corresponding user-initiated export succeeds. Paths are kept in memory only for the current result. An exportable-result change invalidates their association; a display-only refresh preserves it. A query neither saves a file nor verifies that it still exists. Exports saved by other applications cannot be attributed.

### Result action and upload event

A `vyre.ui` extension may return a tab with `placement:'results'`, a validated `action` ID and its ordinary `id`, `title`, optional `description`, and `view`. The host renders its title as a button in the current result action bar. A user click invokes the extension with `input.tabId`, `input.action` and empty `input.values`. Return the ordinary `{apiVersion:1,view}` result. The host checks the current result and plugin owner; the button cannot execute while the result is stale, the application is busy or the plugin is disabled.

A `vyre.calibration` observer may subscribe to `upload.completed` and requires `calibration:read` to receive it. A successful Direct Upload transaction emits:

```js
{apiVersion: 1, type: 'upload.completed',
 session: 'native-calibration-id', // omitted for imported ADY files
 sourceHash: 'sha256-of-source-ady', sourceName: 'example.ady', // optional, filename only
 savedReference: 'plugin-owned-result-reference', // only the owning plugin, for saved.upload
 calibrationId: 'original-calibration-id', // only the owning plugin, for saved.upload
 preset: 1,
 receiver: {ip: '192.168.1.10', model: 'AVC-X3800H', name: null, udn: null}}
```

For uploads initiated with `saved.upload`, the owning plugin receives `savedReference` and `calibrationId`; other plugins do not receive these plugin-owned identifiers. The saved source is bound to the uploaded ADY hash and the normal receiver confirmation remains mandatory. The transaction status is `completed_unverified_audio`: this is not acoustic verification. The source hash is the hexadecimal SHA-256 of the uploaded ADY source. `preset` is 1 or 2; unknown receiver fields are `null`. A network address can change and an absent UDN is not a stable receiver identity. Failed, cancelled, unknown or stale native uploads do not produce an attributed event. Imported ADY uploads provide the source hash without an invented calibration ID. Observers are isolated and queued; delivery can be dropped on overflow and is not a durable event log.

### Minimal example

A manifest can declare both extensions:

```json
{
  "id": "example-calibration-action", "name": "Calibration Action",
  "version": "1.0.0", "author": "Example", "description": "Result API example",
  "apiVersion": 1, "entry": "main.js", "capabilities": ["algorithm-replacement"],
  "permissions": ["results:read", "calibration:read", "exports:read"],
  "extensions": [
    {"extensionId":"result-action","point":"vyre.ui","operation":"extend","contractVersion":1,"permissions":[]},
    {"extensionId":"upload-observer","point":"vyre.calibration","operation":"observe","contractVersion":1,"permissions":[],"events":["upload.completed"]}
  ]
}
```

The `main.js` body must return a value or a promise. This example records identifiers only; it is not a complete library:

```js
if (api.mode === 'observe') {
  if (input.event.type === 'upload.completed') {
    api.storage.set('last-upload', {
      calibrationId: input.event.calibrationId || input.event.session || null,
      savedReference: input.event.savedReference || null,
      sourceHash: input.event.sourceHash,
      preset: input.event.preset,
      receiver: input.event.receiver
    });
  }
  return {apiVersion: 1};
}
const view = {apiVersion: 1, components: [
  {type: 'paragraph', text: 'Example calibration action.'}
]};
if (!input.action) return {apiVersion: 1, tabs: [{
  id: 'add', title: 'Add to Library', placement: 'results', action: 'add', view
}]};
if (input.tabId !== 'add' || input.action !== 'add') throw Error('Unsupported action');
return (async () => {
  const generation = api.results.generation;
  if (!generation) throw Error('No current completed calibration');
  const saved = await api.results.query({apiVersion: 1, generation, type: 'saved.save'});
  await api.storage.set('last-calibration', {id: saved.calibrationId, reference: saved.reference});
  return {apiVersion: 1, view};
})();
```

### Persistent plugin-owned calibration results

A plugin with `results:read` and `calibration:read` can save a completed native calibration without exporting files first. `saved.save` stores the calibrated ADY, generated HTML report, configuration, result data and available response curves in private application data. The plugin owns naming, listing and library UI; store only the returned opaque reference, calibration ID and small metadata in `api.storage`. The 64 KiB plugin-storage limit remains unchanged.

Each save creates a new reference; `calibrationId` identifies the original calibration. References are isolated by plugin ID and remain usable after a restart or plugin update. Save requires the invocation's current `generation`; a changed or stale calibration fails. At most 100 records per plugin and 128 MiB per record are supported. Missing report or result data, and exceeded limits, produce errors rather than incomplete new records.

Saved requests use `{apiVersion:1,type,reference,...}` and do not require a live calibration or `generation`:

- `saved.metadata` returns the stored channel metadata and available curve roles.
- `saved.configuration` returns the stored configuration, run metadata, result and `unavailable` sections.
- `saved.series` additionally takes `channel`, `role`, `offset` and `limit` (1–1,024); it returns `points`, `offset` and `total`. Roles are `original`, `target`, `predicted`, `combined` and `coherent` when available. Any returned generation is transient, not the persistent reference.
- `saved.full` additionally requires `measurements:read` because the full JSON can contain original measurements. Supply `offset` and `limit` (1–524,288 UTF-16 code units); concatenate `text` pages until `total` and parse the resulting JSON.
- `saved.upload` requests VYRE's regular AVR upload dialog using the stored ADY. Receiver discovery, compatibility, preset, polarity and transfer checks remain in force. `requested:true` confirms the request, not an upload or acoustic verification; a busy application can decline it.
- `saved.openReport` additionally requires `exports:read`. The host asks the user to confirm opening the stored HTML report in the default browser. The user may remember this approval for this exact plugin version; an updated plugin requires approval again. `opened:false` means the user cancelled. Older records may lack an internal report; they can open a previously bound VYRE-exported report if available, otherwise the calibration must be saved again when its current result is available.
- `saved.export` additionally requires `exports:read` and `format:'ady'` or `format:'html'`. VYRE asks the user where to save the selected stored artifact; `{saved:true,path}` indicates success and `{saved:false}` indicates cancellation. The plugin cannot supply a destination path, and existing files are not silently overwritten. A missing artifact is reported as an error.
- `saved.delete` removes the plugin's stored record and its internal report; the plugin should also remove its own metadata and reference.

All requests remain subject to the 1,024-query per-invocation limit and the existing permission and plugin-approval checks. Neither these methods nor export paths grant a general filesystem API. Saved report opening requires user confirmation unless the user has remembered approval for that exact plugin version. Failed, stale or incomplete results must not be presented as complete saved calibrations.

Example follow-up actions using the plugin-owned reference:

```js
const {reference} = await api.storage.get('last-calibration');
await api.results.query({apiVersion:1,type:'saved.upload',reference});
await api.results.query({apiVersion:1,type:'saved.openReport',reference});
const ady = await api.results.query({apiVersion:1,type:'saved.export',reference,format:'ady'});
const html = await api.results.query({apiVersion:1,type:'saved.export',reference,format:'html'});
// saved:false means the user cancelled the respective dialog.
```

The host does not provide an automated file import, native library UI, general file access or guaranteed upload delivery. Existing plugins that only request `results:read` retain curve access without gaining access to calibration settings, receiver details or paths.

## Local REW capability

A plugin may explicitly request the manifest permission `rew:api`. Enabling it requires the existing digest-bound user approval, whose dialog states that the plugin may communicate with local REW and change permitted REW settings. Adding or removing the permission changes the digest and requires fresh approval. The permission is independent of `measurements:read`; it does not grant native VYRE measurements, other plugins' storage or general network access. `rew:write` separately authorizes filter edits and direct measurement-data imports; `rew:files` separately permits asking the user to select individual files for import or export. Both require `rew:api`. Adding either permission changes the digest and requires a new explicit approval; existing `rew:api` approvals do not acquire these rights. The capability is available as `api.rew`, with `api.rew.apiVersion === 1`, in the existing plugin/extension sandboxes and Engine API 2.

Call `await api.rew.request({apiVersion:1,method:'GET',path:'/measurements'})`. The result is `{apiVersion:1,status,data}`, where `data` is parsed JSON or `null` for an empty response. Optional `query` is an object of string values with only `unit`, `smoothing`, `ppo`, `windowed` and `normalised` keys. The host connects directly to the fixed IPv4 literal `127.0.0.1:4735`; plugins cannot supply the host, port, headers, credentials or proxy. Redirects are rejected, not followed. No response is executed or used to construct further requests automatically.

The supported subset is deliberately limited to documented, reviewed REW calls:

- `GET /measurements`, `/measurements/process-result`, `/measurements/process-measurements-result`, `/measurements/frequency-response/units`, `/measurements/frequency-response/smoothing-choices`, `/measurements/impulse-response/units`, `/eq/equalisers`, `/eq/manufacturers`, and `/application/blocking`.
- `GET /measurements/{id}/{frequency-response|impulse-response|group-delay|target-response|target-level|target-settings|equaliser|filters|ir-windows}` and `/measurements/{id}/eq/{frequency-response|group-delay|impulse-response}`; IDs are numeric or canonical UUIDs.
- With `rew:write`, `PUT /measurements/{id}/filters` accepts one validated REW `FilterSetting` and `POST` accepts `{filters:[...]}`. The schema uses `index`, `type`, `enabled`, `isAuto`, `frequency`, `gaindB`, `q`, `t60Target`, `frequency2`, `q2`, `shape`, `slopedBPerOctave`, and `slope2dBPerOctave`; unsupported fields, duplicate indices and invalid numbers are rejected. REW and its selected equaliser remain responsible for supported filter types.
- With `rew:write`, `POST /import/frequency-response-data` accepts the documented `FrequencyResponseData` fields, and `POST /import/impulse-response-data` accepts `ImpulseResponseData`. Arrays must be canonical Base64 of finite, big-endian 32-bit floats; frequency magnitude and optional phase lengths must agree. The corresponding `GET` import status endpoints require `rew:write`.
- `POST /application/blocking` accepts a JSON boolean body. `POST` or `PUT /measurements/{id}/ir-windows` accepts only the documented `leftWindowType`, `rightWindowType`, `leftWindowWidthms`, `rightWindowWidthms`, `refTimems`, `addFDW` and `fdwWidthCycles` fields, with validated scalar types. These writes alter REW state; `/application/blocking` is global to REW. A timeout or connection cancellation cannot undo an operation already accepted by REW.

Plugin exports and Engine API 2 ADY exports use the host-owned VYRE save dialog. Users can edit the filename, choose a folder and confirm replacement where supported; the host retains the last successfully used save location. REW file exports use the same dialog but require a new destination and never overwrite an existing file. These presentation changes do not add plugin filesystem access or alter permissions, formats, limits or return contracts.

With `rew:files`, `await api.rew.importFile({apiVersion:1,format:'frequency-response'|'impulse-response'|'mdat'})` prompts the user to choose one `.txt`/`.frd`, `.wav`/`.aif`/`.aiff`, or `.mdat` file respectively. `await api.rew.exportFile({apiVersion:1,format:'mdat',measurementId:'1'})` prompts for a new `.mdat` destination. Neither accepts or returns a filesystem path. The host reads the selected regular non-symlink file, stages it privately, and sends REW only its generated temporary path; export uses only the fixed single-measurement Save operation. The destination is published exclusively without overwriting an existing file, including a race where it appears after selection. Export requires a filesystem that supports hard links. Files are limited to 128 MiB (134,217,728 bytes), checked both before and during bounded 256 KiB streaming copies. Changes to source size or high-resolution modification/change metadata during copying abort the transfer; this is not protection against a privileged process that can circumvent filesystem metadata. Completion must be verifiable from the documented import status or a matching REW operation ID; unverifiable asynchronous results fail closed. A single file operation is active globally, each sandbox may request at most eight, and the user dialog and transfer have a two-minute overall deadline. Individual file requests and completion polling remain limited to 30 seconds, which can cause large or slow REW operations to time out. The normal plugin execution timer is paused only during that bounded, user-visible file operation. Cancellation, plugin disable/removal or digest change invalidate it; REW may still complete work already accepted.

All other arbitrary command bodies, subscriptions, plugin-supplied local filenames, generator or measurement control, and callback/`resultUrl` fields remain rejected. The host alone constructs the reviewed file-specific REW Load/Save commands. This is not a complete REW API client. REW documents callbacks and file operations in its [official API reference](https://www.roomeqwizard.com/help/help/html/api.html); the fixed destination alone would not make arbitrary operations safe.

Ordinary requests are limited to 16 KiB bodies, direct measurement imports to 2 MiB, JSON responses to 8 MiB, ordinary requests to ten seconds, two concurrent requests per plugin sandbox, eight globally and 512 ordinary requests per sandbox lifetime. Host-mediated file requests use bounded 30-second network operations and a separate bounded polling budget. Invalid JSON/UTF-8, overlong responses, unreachable services, timeouts and invalid requests fail in a controlled way. Plugin disable/removal, permission or digest changes and sandbox cancellation close outstanding connections. The host cannot guarantee cancellation of REW work already underway. REW has no authentication at this address: another local process could impersonate the service on port 4735. Grant access only to trusted plugins and a trusted local REW instance.

## Plugin installation and activation

Place a valid plugin folder in the Plugins directory. VYRE discovers ordinary plugins and requests the existing security approval; accepting it activates the approved digest without a second Enable click. Updates, including permission changes, require approval of the new digest. Refusal leaves the plugin inactive; Enable lets the user retry. Disable persists across restarts and updates. Existing inactive installations are conservatively treated as disabled when migrating older settings, because those settings did not record why they were inactive.

Engine-only plugins remain manually enabled. A plugin with both ordinary extensions and an Engine API 2 engine may have its ordinary capabilities enabled after approval, but the active engine is never changed automatically. The user must explicitly select a plugin engine. If an unavailable engine is still selected, its plugin must be manually re-enabled, avoiding automatic engine reactivation. Stage ownership conflicts prevent activation and are reported. Removing the plugin folder cancels active use and unregisters its extensions; stored settings and private storage remain. There is no in-app uninstall action.

## Engine selection and default

A fresh installation defaults to the native engine. The existing persisted `engine` setting is the default; earlier user selections remain preserved. Engine selection in the existing settings UI is session-only. **Set as Default Engine** validates the selected engine's availability, enabled status and current digest, then atomically saves its identity in the existing settings store. The stored default is the session selection on the next application start. Neither installing nor approving an engine plugin changes the selection or default.

An unavailable, disabled, removed or changed default remains stored and is shown as unavailable. No plugin is automatically reactivated or reapproved, and no native fallback is performed. A user can explicitly select native or another available engine for this session and explicitly set it as default; changing only the session does not overwrite the saved default. A plugin update requires approval of its new digest before it can execute. Switching or changing the default is blocked during active host operations and while a plugin engine session exists; the UI also requires closing the current project first. Existing plugin errors remain errors rather than switching engines.


## Native algorithm replacement contracts

Engine API 2 runs an independent whole-engine project. Algorithm replacements instead run one registered native stage inside the existing isolated plugin renderer; the native engine orchestrates calibration and exports the receiver data. The implemented stages are `crossover-v1` and `subwoofer-optimization-v1`. Separate phase, delay, level and EQ stages are not implemented.

The legacy declaration below and universal declarations both remain supported.

## Declaration

A plugin uses the standard manifest and `main.js`, no permissions, and adds:

```json
{
  "capabilities": ["algorithm-replacement"],
  "permissions": [],
  "replacements": [{"replacementId":"my-crossover","stage":"crossover-v1","apiVersion":1}]
}
```

The usual ID, name, version, author, description, API version and entry fields remain required. An enabled stage has exactly one owner; a conflict aborts the operation. The plugin ID and manifest/code digest are bound to the calibration session. Disabling or changing the plugin, cancellation, timeout, invalid result or conflict aborts calibration without falling back to native selection. Plugins execute in the existing isolated renderer without Node, filesystem, or network permission.

## Crossover contract

`main.js` receives `input` and frozen `api`. `api.capability` is `algorithm-replacement`, `api.mode` is `replace`, and `api.stage` is `crossover-v1`. The input has `apiVersion`, `stage`, `context` (session and candidate UUID, receiver ID and routing mode), `stagesHz`, `frequenciesHz`, `targetDb`, and `channels`. Channels contain their ID, speaker/subwoofer role, distance, level, polarity, correction spectrum, speaker safety minimum, and positions with complex `[real, imaginary]` samples on the shared frequency grid. These snapshots do not expose solver objects. No native selected crossovers are supplied.

The plugin returns `{apiVersion:1, choices:[{channelId, frequencyHz}, ...]}` for every speaker. The host requires supported receiver stages, the measured safety minimum, no duplicate/missing/extra speaker, and the same value for supported left/right pairs. It rejects other returned fields. The native selector and its subsequent universal selection are skipped; native fixed-choice evaluation and dependent distance/export processing use the replacement choices.

The stage supports one to four independently measured acoustic paths in Standard routing; supported native Directional layouts (`Left/Right`, `Front/Rear`, `FL/FR/Rear`, `FL/FR/RL/RR`); and supported preserved-receiver SWMIX aggregates with two to four physical outputs. The optional versioned `routing` snapshot contains `mode`, `layout`, `measurementType`, `physicalCount`, measured `subwooferIds`, and native `speakerRoutes`; aggregate input contains one measured SWMIX, not fabricated physical measurements. `receiver` includes the native profile capabilities, and `settings` supplies relevant crossover flags. Each channel includes all available measured positions and, when present, its own target spectrum. Legacy API 1 input/output and stage IDs remain valid; the additions do not change the result shape.

A plugin may own both stages, or separate non-conflicting plugins may own them. For independent multi-sub combinations, the crossover plugin runs once before the subwoofer plugin; the selected frequencies are passed to the latter through its existing speaker crossover fields. This avoids using native seed choices for the plugin subwoofer optimization. Subsequent native processing only evaluates the fixed plugin crossovers; the universal and SWMIX crossover refits do not replace them. SWMIX subwoofer decisions use the existing shared-EQ-only contract; its physical receiver settings remain preserved.

Manual crossover overrides conflict and are rejected; electrical-only workflows, electrical SW4, unsupported aggregate forms, missing individual measurements, ambiguous routing and Directional conversion fail closed. Input remains bounded to 1 MiB and 16 positions per channel; crossover input has 97 frequency bins, at most 20 channels and at most 20 receiver stages. Receiver profiles and route mappings describe the software model, not verified hardware behavior.

## Single-subwoofer optimization contract

Declare `stage:"subwoofer-optimization-v1"` and `apiVersion:1` using the same `replacements` manifest array. Only one active plugin may own a given stage. For the single-sub contract, supported input is one configured and independently measured acoustic SW1, SW2 or SW3 in Standard routing. The composite contract below supports two, three or four independently measured acoustic channels in Standard routing. Supported preserved-receiver SWMIX aggregates use the separate aggregate shape described below. Directional uses the explicit routing contract below; electrical SW4 and electrical-only workflows fail closed. The crossover replacement can be used independently or together with this stage in supported topologies.

The host supplies `context` (session and candidate UUID), `channelId`, `sampleRateHz` (48000), `speedOfSoundMps`, `frequenciesHz` (121 bins, 20–500 Hz), `targetDb`, `micCorrectionDb`, and `channels`. The API 1 `sampleRateHz` remains the fixed filter-model rate; it is not the source impulse's sample rate. The host calculates each complex measurement spectrum on the supplied frequency grid using the actual measurement profile. Each measured channel has `id`, `role`, and `positions` with `key` and signed complex `[real, imaginary]` measurement spectra. `limits` gives `maxBoostDb`, `noInversion` and the valid distance window. For acoustic subwoofer replacement, `maxBoostDb` is the fixed +10 dB automatic limit, independent of the speaker boost setting; the separately validated automatic-plus-manual ceiling is +12 dB; `settings` gives manual subwoofer PEQ, speaker distances and room-mode cut settings. These are measurement and configuration snapshots, not native subwoofer solutions. Values are bounded before they reach the sandbox.

Return exactly `{apiVersion:1,channelId,distanceM,levelDb,polarity,filters}`. Distance must be within the supplied receiver window, level within ±12 dB in 0.5 dB steps, polarity `1` or `-1` (`-1` is rejected when inversion is disabled), and `filters` contains up to 20 RBJ `{type,freq,gain,q}` filters. Types are `PK`, `LS` and `HS`; valid frequency is 10–20000 Hz, gain −20 to +10 dB and Q 0.1–10. The host computes complex filter response with the native 48-kHz model, checks every native output bin against automatic boost/cut and combined PEQ/headroom limits, and rejects invalid results. Manual PEQ remains separately combined by the native host. For acoustic subwoofers including SWMIX, automatic EQ remains capped at +10 dB and the combined automatic and manual EQ is capped at +12 dB; the additional headroom is available only to manual PEQ.

The stage replaces native single-sub EQ, joint search and later delay/phase/trim refinements; the resulting bank is evaluated at fixed choices for diagnostic polarity evidence and passed to the native crossover and ADY processing. ADY stores sampled EQ magnitude, not a biquad bank or a new polarity toggle. Polarity is a recommendation relative to the measured setup; actual AVR phase reconstruction is not verified. Native speaker optimization and crossover processing remain active. Plugin failure, disabling and cancellation abort the calibration; no native subwoofer fallback is used.

## Two to four independently measured subwoofers (same stage, API 1)

For two to four independently measured standard-routing paths `SW1` through `SW4`, the existing stage runs once for the whole group. Instead of `channelId`, input contains a `channelIds` array identifying all participating subs; `channels` includes all subwoofers and measured speakers with complex spectra at every available position. The shared target, per-subwoofer targets, microphone correction, manual PEQ, speaker distances, speaker EQ/trim/crossover and existing receiver/boost limits are supplied as bounded snapshots. The plugin may optimize the paths jointly using its own algorithm; no native joint solution or individually optimized subwoofer choices are provided.

Return `{apiVersion:1,subwoofers:[{channelId,distanceM,levelDb,polarity,filters}, ...]}` with one entry per participating subwoofer. Each channel must occur exactly once; the single-sub numerical limits and headroom checks apply to each result. One-subwoofer input and output remain unchanged. Plugins that do not support the supplied group size fail closed if they do not return the composite result.

The native joint subwoofer search and post-EQ/delay/level/polarity refinements are skipped; native fixed-result evaluation is diagnostic only. The normal native ADY serializer writes the independently measured SW1–SW4 records with their corresponding filter magnitudes, distances and trims. SWMIX aggregate inputs use the separate contract below and are not converted into fabricated independent paths. As with the existing native export, software serialization does not establish that every receiver or Editor applies independent physical EQ or reproduces the plugin's modeled filter phase; external hardware behavior remains unverified. The plugin polarity choices remain relative physical recommendations, not serialized polarity toggles.

## Directional routing (same stage, API 1)

Independently measured Directional paths use the existing composite `channelIds` / `subwoofers` result shape and add `scope:"directional-v1"` and a `routing` snapshot to input. Supported native layouts are `Left/Right` and `Front/Rear` with two independently measured outputs, `FL/FR/Rear` with three, and `FL/FR/RL/RR` with four. The native receiver profile and layout must identify Directional routing; legacy labels that native code resolves to Standard, mixed/aggregate data, missing paths and electrical SW4 fail closed. Directional-to-SWMIX conversion uses the separate shared-EQ scope described below.

`routing` contains `mode`, `layout`, receiver ID and its declared output capacity, `outputs` (channel IDs and channel types), `speakerRoutes` (the native per-speaker output IDs), and `lfeSubwooferIds`. The routes come from native `routedIds` and describe the existing software model; `hardwareRoutingValidated:false` makes their hardware status explicit. `control` describes per-channel EQ, distance and trim, with polarity as a recommendation only. The usual bounded complex position spectra, per-sub targets, microphone curve, speaker EQ/crossover/distance/trim, PEQ and safety limits remain available. Each Directional channel identifies its measurement type and carries `originalReverseFlag` as original ADY metadata (boolean or null); this is not the plugin polarity recommendation. The host checks routing completeness, identity, layout, capacity and response limits. Plugins choose their own algorithm and return one complete result per subwoofer.

Native joint EQ, delay, trim and polarity searches are skipped in this mode; fixed-result evaluations are diagnostic only. Speaker optimization and native crossover scoring remain active. As with aggregate replacement, the later universal crossover refit is skipped in Directional replacement so the group is sent to the plugin once. Existing ADY flags remain unchanged: the polarity output is a recommendation relative to the measured setup, not a serialized extra polarity switch. Actual AVR routing and phase behavior remain unverified.

## Directional to SWMIX (subwoofer stage, API 1)

When Directional-to-SWMIX conversion is selected, the registered subwoofer replacement is invoked once with `scope:"directional-to-swmix-v1"`. The supported layouts are `Left/Right`, `Front/Rear`, `FL/FR/Rear` and `FL/FR/RL/RR`, with two, three or four independently measured subwoofers. The existing stage owner, permissions, sandbox and timeout apply. A simultaneous crossover replacement remains unsupported for this conversion.

Input includes `channelIds`, signed complex spectra for each available speaker and subwoofer position, original reverse flags as metadata, `routing` with physical output IDs, channel types, speaker routes and receiver capabilities, and a 121-point frequency grid. `targetDb` is the shared acoustic solver target; `settings.subTargets` retains one channel-labelled spectrum per physical output for API 1 compatibility, resolved from the shared SWMIX target rather than independently applied physical targets. `settings.physicalInputs` contains original distance, trim and reverse flag; `settings.speakers` and `speakerDistances` describe the native speaker solution. The settings also supply `micCorrectionDb`, `receiverMicTransfer` (a complex pair or null per bin), manual PEQ, kick-bass state, target mode and room-mode limits. Existing per-stage input-size and position limits apply. Receiver routing and acoustic phase are not hardware-certified.

### Routing and input snapshot

This is a scope of `subwoofer-optimization-v1`, not a separately registered stage. Declare the existing `vyre.subwoofer` / `replace` extension (or legacy `subwoofer-optimization-v1` replacement) and branch on `input.scope`. `api.capability` is `algorithm-replacement`, `api.mode` is `replace`, and `api.stage` is `subwoofer-optimization-v1`. Handle the other scopes explicitly or return an error; no other plugin or native stage is silently substituted for an unsupported scope.

| Input | Contents and interpretation |
|---|---|
| `apiVersion`, `stage`, `scope`, `context` | Contract 1, stage, scope and session/candidate UUIDs. Treat IDs as opaque. |
| `channelIds` | All participating physical acoustic IDs, consecutively `SW1` through `SW2`, `SW3` or `SW4`; each must appear exactly once in the result. |
| `sampleRateHz`, `speedOfSoundMps` | Processing sample rate 48000 Hz and the receiver profile's speed in m/s. |
| `frequenciesHz`, `targetDb` | 121 increasing frequency bins and the shared target gain in dB on that grid. |
| `channels` | Measured speaker and acoustic-subwoofer records. Each has `id`, `role`, `measurementType`, `originalReverseFlag`, and `positions:[{key,spectrum}]`; a spectrum contains 121 finite `[real,imaginary]` pairs. Position keys are strings, not array indices to invent. |
| `routing` | `mode`, `layout`, `receiver:{id,maxPhysicalSubs}`, `control:{eq:"shared",distance:"per-channel",trim:"per-channel",polarity:"recommendation-only"}`, `outputs`, `speakerRoutes`, `lfeSubwooferIds` and `hardwareRoutingValidated:false`. |
| `limits` | `maxBoostDb`, `noInversion`, `distanceMinM`, `distanceMaxM` and `distanceSpanM`. These are host constraints, not suggested results. |
| `settings` | `speakerDistances`, `physicalInputs`, `manualPeq`, `subTargets`, `kickBass`, `targetMode`, `receiverMicTransfer`, `maxRoomModeCutDb`, `subRoomModeLimitHz`, `speakers`, and `micCorrectionDb`. |

Each `physicalInputs` entry contains `channelId`, source `distanceM`, source `levelDb`, and `originalReverseFlag`; it is input metadata, not an optimized answer. `subTargets` contains `{channelId,targetDb}` arrays on the supplied grid. `speakers` contains `{id,distanceM,levelDb,crossoverHz,eqDb}`; `speakerDistances` contains `{id,distanceM}`. `manualPeq` is keyed by `swmix` and the participating lowercase subwoofer IDs, with validated `{type,freq,gain,q}` filter descriptions. Only `swmix` contains active filters in this scope; the physical keys remain present with empty arrays. Their independently saved PEQs are restored outside conversion and are not applied to the shared filter. `micCorrectionDb` contains one gain per bin; `receiverMicTransfer` contains either a complex pair or `null` per bin. All arrays and measurements are detached snapshots; they grant no access to the native renderer or objects.

The host accepts only supported Directional layouts and their matching 2–4 independently measured, sequentially identified acoustic channels. Measurements must satisfy the native routing and common-position requirements; an explicitly unavailable shared timing reference is rejected. In individual target mode, the dedicated SWMIX assignment is used for the shared target. Physical subwoofer target and PEQ assignments remain saved for native Directional mode and do not participate in conversion; use the common SWMIX PEQ for the shared filter. These native preconditions also apply to the replacement path. The documented `Left/Right` and `Front/Rear` layouts each use two outputs; `FL/FR/Rear` uses three and `FL/FR/RL/RR` four. These are software routing contracts, not a guarantee about a particular receiver's hardware. An aggregate-only input has its own `aggregate-v1` contract; it must not be represented as individual measurements. Electrical-only processing, an unsupported or ambiguous topology, and concurrent crossover replacement fail closed.

Return one decision per physical output and one **shared** EQ filter bank:

```json
{"apiVersion":1,"scope":"directional-to-swmix-v1","subwoofers":[{"channelId":"SW1","distanceM":2.5,"levelDb":-2,"polarity":1},{"channelId":"SW2","distanceM":2.75,"levelDb":-1.5,"polarity":-1}],"filters":[{"type":"PK","freq":80,"gain":-1,"q":1}]}
```

No per-output filter banks or extra fields are accepted. Distances must satisfy the supplied receiver bounds, 0.001 m resolution and common distance-span limit; trims must be within ±12 dB in 0.5 dB steps. Polarity is `1` or `-1` relative to the measured setup; `limits.noInversion` permits only `1`. Filters use the existing bounded PK/LS/HS contract, with at most 20 entries. The host checks combined sampled EQ, manual PEQ, modal-cut and headroom limits. Invalid outputs, cancellation, timeouts, changed ownership or disablement abort the run without native fallback. The host rechecks the digest-bound owner and storage before completion.

The host synthesizes the common response from the original impulses and validated physical choices and serializes the fixed distance, trim and shared EQ values through the existing ADY writer. Native subwoofer and group-parameter optimization are skipped. Physical polarity is a recommendation and is not switched by the ADY. Final Curves and reports use the serialized shared EQ and identify plugin-supplied decisions. AVR reconstruction and actual physical behavior remain unverified.

### Polarity display and physical action

Direct AVR upload can apply eligible native or plugin-derived polarity recommendations by inverting coefficients for individually mapped subwoofer outputs. Users can override an output during upload. This does not change the ADY export or add AVR access to plugins; receiver behavior can vary. Avoid applying the same relative inversion physically as well.

The returned polarity is relative to the unchanged measurement setup: `1` keeps it and `-1` recommends a physical inversion. VYRE does not write a new polarity toggle to the ADY. Original ADY `isReversePolarity` / `originalReverseFlag` values are receiver metadata, not calculated VYRE or plugin recommendations. With Avoid Subwoofer Polarity Inversion active, the host rejects `-1`.

Log, Calibration Dashboard and HTML report use the host's common recommendation processing. Where the final reference and receiver-model evidence support a calculated decision, it can be displayed as an individual action. Where a reliable physical decision cannot be established, the host displays `KEEP CURRENT POLARITY` as a conservative retention recommendation; it must not be interpreted as proof of an individually optimized polarity. A single common SWMIX measurement produces a group recommendation, not invented SW1–SW4 individual decisions. Additional electrical bass shakers are not acoustic polarity inputs. Changes to source timing or failure of the export/model audit can prevent a calculated physical action from being displayed even if a plugin returned a valid sign.

## SWMIX aggregate (same stage, API 1)

The host accepts Standard-routing virtual aggregates identified by the existing `aggregateInput` logic, with exactly one measured aggregate, two to four declared physical outputs and receiver parameters preserved. This includes supported named SW1–SW4 inputs and supported records already labelled SWMIX. The host maps the single measured signal to one logical `SWMIX` entry, `role:"aggregate"`, `measurementType:"aggregate"`; it does not expose empty physical slots as measurements. `physicalCount` identifies the number of declared outputs, not independently observed paths. The input uses `scope:"aggregate-v1"`, `channelId:"SWMIX"`, the same bounded complex frequency/position arrays and speaker, target, microphone, manual PEQ and EQ limits used by the stage. `control` is exactly `{sharedEq:true,individualEq:false,distance:false,trim:false,polarity:false}`.

Return only `{apiVersion:1,scope:"aggregate-v1",channelId:"SWMIX",filters:[...]}`. The single-sub filter limits, combined manual EQ budget and known preserved receiver-trim headroom are validated before continuation. Requests for individual filters, distance, trim, polarity, extra channels or unrecognized fields are rejected. Native shared-EQ and group-parameter optimization are skipped. The existing aggregate exporter writes the validated shared correction according to its existing record mapping and retains physical settings; it does not create individual measurements. Native crossover scoring and aggregate crossover handling still run, but the later universal crossover refit is skipped for this aggregate replacement so that the shared plugin decision is not recomputed or silently selected from multiple plugin runs.

For this `aggregate-v1` scope, SWMIX forms not recognized as preserved-receiver virtual aggregates, externally supplied individual subwoofer measurements, electrical SW4 and Directional aggregates remain unsupported and fail closed. Independently measured Directional input selected for conversion instead uses `directional-to-swmix-v1` as described above. This is intentionally an EQ-only aggregate contract: the existing data and preserved receiver/export path do not supply independently controllable distance, trim or polarity decisions. ADY stores the magnitude curve; actual receiver filter phase and physical response remain unverified.


## Manifest and installation reference

A plugin is a direct child of `userData/plugins/` with `plugin.json` and `main.js`. Use the Plugins folder opened from App Settings rather than hard-coding OS paths. The registry reads regular files, rejects symlinks, duplicates, oversized or malformed manifests and hashes manifest plus code. `entry` must be `main.js`. Each ordinary plugin is approved by the user; after approval it activates automatically unless explicitly disabled. An engine-only plugin is manually enabled. Installation or approval never switches the current or default engine. Updates require approval of the new digest; disablement persists, running work is cancelled and settings/storage are retained.

Complete **manifest example** combining declarations, not a complete runnable plugin:

```json
{
  "id": "example-tools",
  "name": "Example Tools",
  "version": "1.0.0",
  "author": "Example Author",
  "description": "Illustrative declarations only.",
  "apiVersion": 1,
  "capabilities": ["analysis", "algorithm-replacement"],
  "permissions": ["measurements:read", "rew:api"],
  "entry": "main.js",
  "settings": [{"key":"label","label":"Label","type":"string","default":"Example"}],
  "extensions": [
    {"extensionId":"targets","point":"vyre.targetCurve","operation":"extend","contractVersion":1,"permissions":[]},
    {"extensionId":"measurements","point":"vyre.measurements","operation":"extend","contractVersion":1,"permissions":[]},
    {"extensionId":"watch","point":"vyre.calibration","operation":"observe","contractVersion":1,"permissions":[],"events":["measurement.loaded"]}
  ]
}
```

Only these top-level keys are accepted: `id`, `name`, `version`, `author`, `description`, `apiVersion`, `capabilities`, `permissions`, `entry`, `settings`, `formats`, `replacements`, `extensions`. Plugin and extension IDs are lowercase letters, digits and hyphens; versions are numeric `major.minor.patch`. Capabilities: `analysis`, `ui`, `import`, `export`, `engine`, `algorithm-replacement`. Permissions: `measurements:read`, `results:read`, `calibration:read`, `exports:read`, `rew:api`, `rew:write`, `rew:files`; `calibration:read` and `exports:read` require `results:read`; the last two require `rew:api`. Permissions belong to the plugin manifest; each universal extension declaration must currently use `permissions:[]`. Up to 16 declarations per extension/replacement array and 32 manifest settings. Unknown fields, capabilities, permissions, operations and experimental `native-dsp` are rejected.

`main.js` is a **function body**, invoked with `input` and frozen `api`, not a Node module. An asynchronous result may be returned. A safe nonfunctional skeleton is:

```js
throw new Error('Implement the declared contract before enabling this plugin');
```

Do not rely on `require`, `process`, DOM access to the host, direct network or unrestricted files. The runtime checks identity, enablement and digest at operation boundaries. API 1 short-lived plugin and DSP-extension calls have a five-second execution timeout, or 120 seconds when the approved plugin has `rew:api`. The timeout covers ordinary REW requests; the separately bounded, user-visible REW file operation pauses it. Calibration observers retain their five-second timeout. Cancellation and memory monitoring remain active, and operations and their output are validated. These limits and sandboxing are defense in depth, not a guarantee against runtime vulnerabilities. No automatic native fallback is used for failed native replacements.

Optional `formats` is an object with `import` and/or `export` arrays of at most eight unique `{extension,encoding}` entries per capability, e.g. `{"import":[{"extension":"txt","encoding":"utf8"}]}` with `import` in capabilities. Extension is 1–8 lowercase letters/digits; encoding is `utf8` or `base64`. Host dialogs mediate the files; plugins do not receive arbitrary paths.

## Extension declarations and contract examples

The following declarations may replace the `extensions` array in the complete manifest above; they are data examples, not a solver:

```json
[
  {"extensionId":"cross","point":"vyre.crossover","operation":"replace","contractVersion":1,"permissions":[]},
  {"extensionId":"sub","point":"vyre.subwoofer","operation":"replace","contractVersion":1,"permissions":[]},
  {"extensionId":"range","point":"vyre.crossover","operation":"constrain","contractVersion":1,"permissions":[]},
  {"extensionId":"speaker","point":"vyre.speakerEq","operation":"transform","contractVersion":1,"permissions":[]},
  {"extensionId":"targets","point":"vyre.targetCurve","operation":"extend","contractVersion":1,"permissions":[]},
  {"extensionId":"measurements","point":"vyre.measurements","operation":"extend","contractVersion":1,"permissions":[]},
  {"extensionId":"panel","point":"vyre.ui","operation":"extend","contractVersion":1,"permissions":[]},
  {"extensionId":"prefs","point":"vyre.settings","operation":"extend","contractVersion":1,"permissions":[],"settings":[{"key":"enabled","label":"Enabled","type":"boolean","default":true}]},
  {"extensionId":"watch","point":"vyre.calibration","operation":"observe","contractVersion":1,"permissions":[],"events":["calibration.started","calibration.completed"]}
]
```

Do not enable `cross` and `range` simultaneously: crossover replacement conflicts with constraints. Each native replace stage and the measurement provider have at most one active owner. Multiple constraints and transforms are composed and checked as described above.

Illustrative **return object shapes**; real output must be derived from the supplied invocation and pass all conditions above. These are separate function-body fragments, not a complete plugin:

```js
// vyre.targetCurve / extend: frequencies are Hz and gains dB.
return {apiVersion:1, curves:[{id:'example', name:'Example', points:[[20,0],[20000,0]]}]};
```

```js
// vyre.ui / extend: declarative host-rendered tab, not HTML.
return {apiVersion:1, tabs:[{id:'info', title:'Info', view:{apiVersion:1, components:[
  {type:'paragraph', text:'Illustrative text'},
  {type:'input', id:'note', text:'Note', value:''},
  {type:'button', text:'Apply', action:'apply'}
]}}]};
```

For a UI button invocation, `input.tabId`, `input.action` and `input.values` identify the action and validated inputs; return `{apiVersion:1,view:{apiVersion:1,components:[...]}}`. The view's input IDs must be unique. Declarative settings do not execute a plugin: access their snapshot as `api.extensionSettings.prefs.enabled` in a separately invoked stage. For an observer return `{apiVersion:1}`. A constraints result may be `{apiVersion:1,minHz:80,maxHz:120}` only when the intersection contains supported receiver stages and safety rules permit it.

Crossover output is `{apiVersion:1,choices:[{channelId:'FL',frequencyHz:80},{channelId:'FR',frequencyHz:80}]}` only for an input with exactly these measured speakers and when 80 is supported and safe for both. Subwoofer individual output is `{apiVersion:1,channelId:'SW1',distanceM:3,levelDb:0,polarity:1,filters:[]}` only if the input's distance and safety limits permit it. Multi-sub returns `subwoofers` with one complete object per supplied ID. Aggregate returns `{apiVersion:1,scope:'aggregate-v1',channelId:'SWMIX',filters:[]}`. Real filters must comply with the bounds above. Speaker transforms must return **all** supplied speaker IDs and a complete finite `correctionDb` array on the supplied grid; the per-bin envelope applies. None of these examples determines a valid calibration result for a user's measurements.

For REW, for example, with the corresponding manifest permission and a running trusted local REW instance:

```js
const response = await api.rew.request({apiVersion:1, method:'GET', path:'/measurements'});
return response;
```

The bridge response is not itself a valid result for every extension contract; adapt it to the calling capability. `api.rew.importFile({apiVersion:1,format:'mdat'})` and `api.rew.exportFile({apiVersion:1,format:'mdat',measurementId:'1'})` additionally need `rew:files`. A plugin cannot bypass the user's file picker, provide paths, or obtain general network access.

## Independent Engine API 2

A full engine is independent of native stage replacement and owns its analysis, calibration and ADY production. Minimal declaration (not an implementation):

```json
{
  "id":"example-engine", "name":"Example Engine", "version":"1.0.0",
  "author":"Example Author", "description":"Engine contract illustration.",
  "apiVersion":2, "capabilities":["engine"], "permissions":[], "entry":"main.js"
}
```

Every invocation receives `{apiVersion:2,operation,state,files,...}`; `files` entries contain `{name,size,bytes}` with `bytes` as `Uint8Array` and lazily computed `base64`. The first project file is an ADY; additional user-selected files are transferred once in 1-MiB chunks. Maximum 32 files, 128 MiB per file and 256 MiB per session; renderer memory watchdog is 2 GiB where process metrics are available. State persists in the isolated renderer for the project, including typed arrays; it is lost after a crash or cancellation.

The lifecycle is `initialize`, `getCapabilities`, `getSettings`, `openProject`, `updateSettings`, `calibrate`, `getResults`, `exportProject`, `dispose`. Each returns `{apiVersion:2,state,...}`; `getSettings` and `getResults` may return `message` and a validated `view`. Engine views use `heading`, `paragraph`, `metric`, `button`, `chart`; a button action invokes its operation again with `input.action`. `exportProject` returns `file:{name,bytes}` with a valid `.ady` filename and nonempty output up to 128 MiB; `base64` is also accepted. The host saves the bytes unchanged and does not validate receiver compatibility or the plugin's acoustic calculations.

Engine invocations expose `api.settings`, `api.extensionSettings`, `api.storage`, `api.rew`, and progress/log functions. Measurement Bridge is not part of Engine API 2; the engine has its own input files. For `calibrate`, `api.progress(fraction,message)` accepts 0–1 or `null`; `api.status`, `api.log(message,level)`, `api.warn`, `api.error` report to the shared dashboard. Messages are bounded to 160 characters, 20 per second and 1000 per run, and late messages are discarded. Engine runs have no fixed timeout; cancel destroys the instance and requires reimport. `dispose` is bounded to five seconds. Plugin failure never silently invokes native processing.

Session engine choice is separate from **Set as Default Engine**. A new installation defaults to native; an unavailable or changed saved default stays unavailable until explicit user action. Switching while a project/session is open or a host operation is active is blocked. The native engine is never implicitly swapped in.

## Themes and plugin UI

Plugin controls are rendered by the host and follow the active theme. Plugins cannot inject theme CSS, HTML, scripts or modify the host DOM. Themes are separate packages, not plugin capabilities: their layouts and CSS are validated, and `layout.js` runs in an isolated renderer without access to the host DOM, filesystem, network or Electron bridge. Protected branding, version, navigation and functional controls remain subject to host validation. Plugin authors supply the declarative components in this handbook. The active theme and styling of those components are host responsibilities.

## Redistribution and third-party notices

The desktop package declares no production npm dependencies; Electron, electron-builder and Playwright are development dependencies. The inspected Windows distribution nevertheless ships the Electron runtime and its bundled Chromium, Node.js, V8 and other components. Preserve `LICENSE.electron.txt` (Electron MIT copyright and permission notice) and `LICENSES.chromium.html` (the bundled components' individual notices and terms) with the installed distribution, and review any component-specific obligations in that notice file. The inspected Windows unpacked output contains both files. This does not imply that the VYRE application itself must be open sourced.

Windows NSIS installers redistribute NSIS and additional plugins with distinct terms; see [Third-Party Notices](#third-party-notices), the accompanying license texts and the outstanding source and provenance checks before public distribution. `electron-builder` and `playwright-core` are packaging/development dependencies, not application runtime dependencies in `package.json`. According to the project owner, the coastal theme backgrounds were generated specifically for VYRE with ChatGPT/OpenAI; see the notices for the scope and limits of the visual review. Community-theme assets and fonts are supplied independently by their authors and must be appropriately licensed.

### Additional serialized shape and size reference

- Measurement `metadata` result is `{apiVersion:1,generation,source:'original',sampleRateHz,sampleRateSource,receiver,subwooferMode,subwooferLayout,subwooferNum,channels:[{id,role,positions:[{id,samples}]}]}`. `sampleRateSource` is `native-processing-assumption` or, for older explicitly selected projects, `user-selected`; use the returned rate and actual position lengths. An `impulse` query returns `{apiVersion:1,generation,source:'original',type:'impulse',channel,position,offset,total,samples}`; use the actual response field names and returned generation. Position IDs are strings, not filesystem paths.
- Target points are finite `[frequencyHz,gainDb]`, `0 < frequencyHz <= 100000`, `abs(gainDb) <= 1000`; no duplicate frequency and at least two points. Curve `name` is nonempty and at most 120 characters; optional `description` is at most 500.
- UI text is at most 1000 characters, metric value at most 300; legacy chart points have 2–512 finite points with absolute coordinates at most 1e9; multi-series limits are described in the chart contract above. Input string value is at most 500 characters; select has 1–100 unique options, each at most 200 characters and includes its current value. Tables have 1–20 headers, at most 100 rows, equal row width and strings at most 300 characters. Sliders require finite min/max/value/step, min < max and value on the declared step. Action input carries at most 30 values and at most 8192 serialized characters.
- Crossover replacement input is at most 1 MiB, 97 spectral bins, at most 20 channels and 16 positions per channel; choices cover every supplied speaker exactly once. Subwoofer replacement uses its separate 121-bin low-frequency input and topology-specific outputs described above. Neither accepts extra result fields.
- Manifest JSON and entry source are each at most 64 MiB (67,108,864 bytes). Short-lived ordinary API 1 inputs and serialized results are limited to 3,145,728 JavaScript code units. Universal results are normally limited to 32,768 units; speaker-EQ transforms have a 2-MiB serialized limit, and measurement-provider results have a limit of 25,165,824 serialized JavaScript string units. Engine API 2 non-file JSON results are bounded to 2 MiB.

### Measurement providers

`vyre.measurements` is a single-owner `extend` point (contract 1) under the existing `algorithm-replacement` capability. It supplies bounded, host-validated impulse responses to full native calibration while the loaded ADY retains receiver metadata. The plugin receives `api.stage === "measurement-provider-v1"`, `api.mode === "extend"`, and an `input` with `apiVersion`, `stage`, `receiver`, `routing` and channel `{id,index}` descriptors. It must return every requested channel with matching IDs, shared position IDs and valid waveform and timing data, or explicitly request the original ADY measurements as described below. The native engine continues to perform the calibration and export.

For the complete manifest and response contract, sample-rate conversion, shared reference semantics, limits and fail-closed behavior, see [Measurement provider](#measurement-provider-vyremeasurements-contract-1). Supplying data requires no `measurements:read` permission and does not grant network access; reading original measurements and using REW require their own permissions. This point does not replace an Engine API 2 engine.

## Per-channel targets in native calibration

VYRE Audio can assign separate target curves to measured speakers and supported independent subwoofer paths. Directional-to-SWMIX conversion instead uses a single independently assigned shared SWMIX target; preserved physical subwoofer assignments remain available when conversion is disabled. Switching from Global to Individual initializes unassigned channels from the selected global target, including subwoofers and SWMIX, while preserving explicit individual choices. `No target curve` retains the applicable native measurement-derived target behavior. Existing `vyre.targetCurve` providers may supply curves without changing their manifest or output format. The native host resolves each selected curve before calibration. Missing or disabled providers prevent calibration for the affected assignment. Crossover replacement channel records carry each channel's existing `targetDb` field; the top-level `targetDb` remains the shared legacy field. Plugins should use channel target data when supplied. Existing independent subwoofer and shared SWMIX routing rules continue to apply.

Engine API 2 owns its own project and settings workflow; the host does not assert support for these native per-channel assignments in alternative engines. The native per-channel mode cannot be run through an alternative engine unless a compatible contract is introduced.


## Native DSP smoothing

`vyre.dspSmoothing` (`replace`, v1) binds custom smoothing programs to the current native acoustic run. The [DSP smoothing contract](#native-dsp-smoothing-replacement-v1) specifies the frontend, fine response, broadband baseline, regularization and subwoofer envelope stages, supported instructions and failure handling. Existing crossover and subwoofer replacement declarations stay valid.

## Plugin UI and the current main tabs

`vyre.ui` tabs live in the Calibration navigation and retain their view when the user switches to AVR Suite and back. AVR Suite, the Measurement Wizard and native receiver controls stay host-owned. The standalone plugin tool and App Settings are accessible through the existing host controls. The Measurement Wizard and AVR preferences are host-only. A read-only measurement grant and a measurement provider are data contracts; neither creates wizard steps or grants receiver control. Use the existing settings declarations for plugin-specific preferences. Disabling or uninstalling a plugin removes its tabs and returns a selected plugin view to Overview. A refreshed declaration that removes the current tab has the same behavior. Background refreshes do not move focus into a hidden Calibration area.


## Package, capability and UI integration reference

### Create and load a package

1. Open VYRE Audio **App Settings → Plugins → Open plugins folder**. The opened location is authoritative on macOS, Windows and Linux.
2. Place one direct child folder containing UTF-8 `plugin.json` and `main.js`. The latter is a JavaScript function body receiving `input` and `api`. It can return a Promise. The host does not resolve imports or load other JS files from the plugin folder.
3. Refresh the plugin list and review the permission prompt before enabling. Manifest and code are hashed together. Any change requires approval for the new digest. Keep the plug-in ID stable across upgrades. To disable, use the Plugins page. To uninstall, remove the folder and refresh. Running work is cancelled for an invalidated owner, and its registrations are removed. A saved unavailable engine choice still requires explicit user action.

| Manifest field | Validation |
| --- | --- |
| `id` | Lowercase ASCII letters or digits at the start; remaining characters may also be hyphens. 1–48 characters; unique across installed packages. |
| `name`, `author`, `description` | Nonempty strings; at most 200 characters each, without C0 control characters. |
| `version` | Three decimal components `X.Y.Z`, without a prerelease suffix. |
| `apiVersion`, `entry` | API version `1` or `2`; entry must be `main.js`. Declare API `2` for an independent engine. Ordinary and universal callbacks use API `1` envelopes. |
| `capabilities` | Nonempty unique array of `analysis`, `ui`, `import`, `export`, `engine`, `algorithm-replacement`. Declaring the last requires at least one valid replacement or extension. |
| `permissions` | Unique array, normally `[]`. Supported grants are `measurements:read`, `rew:api`, `rew:write`, `rew:files`. The two write/file grants require `rew:api`. A universal declaration's own `permissions` remains `[]`. |
| `settings` | Optional legacy array of up to 32 fields with unique keys. |
| `formats` | Optional object indexed by `import` and/or `export`. Each declared capability can specify 1–8 unique extensions with `{extension,encoding}`. Extension is 1–8 lowercase ASCII letters/digits without a dot; encoding is `utf8` or `base64`. |
| `replacements` | Optional legacy array of 1–16 records `{replacementId,stage,apiVersion}`. It shares owner and conflict checks with universal declarations. |
| `extensions` | Optional array of 1–16 universal records `{extensionId,point,operation,contractVersion,permissions}`. Only `vyre.settings` adds `settings`, and only observers add `events`. |

Unknown manifest fields, symlinks, duplicate IDs and invalid declarations are rejected. Manifest and entry files are each limited to 64 MiB. The existing `native-dsp` experimental capability and `dspExtensions` manifest field are obsolete. Use the versioned Universal Extension API.

### Minimal installable plugin

Create a folder such as `source-notes` inside the Plugins folder. Put these two files directly inside it.

`plugin.json`

```json
{
  "id": "source-notes",
  "name": "Source Notes",
  "version": "1.0.0",
  "author": "Example Author",
  "description": "A small declarative Calibration tab.",
  "apiVersion": 1,
  "capabilities": ["algorithm-replacement"],
  "permissions": [],
  "entry": "main.js",
  "extensions": [
    {
      "extensionId": "notes",
      "point": "vyre.ui",
      "operation": "extend",
      "contractVersion": 1,
      "permissions": []
    }
  ]
}
```

`main.js`

```js
if (api.stage !== 'ui-content-v1' || api.mode !== 'extend') {
  throw new Error('Unsupported invocation');
}

return {
  apiVersion: 1,
  tabs: [{
    id: 'notes',
    title: 'Source Notes',
    view: {
      apiVersion: 1,
      components: [{type: 'paragraph', text: 'Keep a copy of the original calibration.'}]
    }
  }]
};
```

Refresh the list, review the permission prompt and approve the plugin. Open the **Source Notes** tab in Calibration. The example uses no permissions and has no button actions.

### Capability and point selection

| Capability / point | What the plugin receives and returns |
| --- | --- |
| API 1 `analysis`, `ui`, `import`, `export` | `input` is a string. `api.capability` selects the operation, `api.apiVersion` is `1`, `api.action` is a UI action or empty string, and `api.format` is the selected format or `null`. Return a string, or for `ui` a valid legacy view. |
| API 2 `engine` | Versioned operation objects and chosen project files, with engine state retained in the sandbox. Lifecycle and progress are described in [Independent Engine API 2](#independent-engine-api-2). |
| `vyre.crossover` · `replace` | `crossover-v1`. Replaces native choices for participating speakers. Output must agree with the supplied receiver and pairing constraints. One owner. |
| `vyre.crossover` · `constrain` | `crossover-constraints-v1`. Returns additional restrictions; the host intersects them across owners. Cannot run with crossover replacement. |
| `vyre.subwoofer` · `replace` | `subwoofer-optimization-v1`. One owner across supported single, independent multi-sub, Directional, Directional-to-SWMIX and preserved-receiver aggregate scopes. Branch on the supplied scope. |
| `vyre.dspSmoothing` · `replace` | `dsp-smoothing-v1`. One owner provides a bounded numerical program for each native stage/role, or explicitly requests native processing for an individual stage/role. [DSP smoothing payload and instructions](#native-dsp-smoothing-replacement-v1). |
| `vyre.speakerEq` · `transform` | `speaker-eq-transform-v1`. Multiple owners transform the validated acoustic speaker correction in order. The host checks original bounds at each step. |
| `vyre.targetCurve` · `extend` | `target-curve-content-v1`. Multiple owners contribute named curves to global and per-group Target Curve Studio choices. A selected missing curve blocks calibration. |
| `vyre.measurements` · `extend` | `measurement-provider-v1`. Supplies host-validated impulse data under a single owner at the native input boundary. It is separate from permission-gated reads and from starting measurements. |
| `vyre.calibration` · `observe` | `calibration-observe-v1`. Lifecycle notifications run asynchronously and cannot return decisions for the solver. |
| `vyre.ui` · `extend` | `ui-content-v1`. Contributes declarative host-rendered tabs and action views to Calibration. |
| `vyre.settings` · `extend` | `settings-schema-v1`. Static field declarations and optional host placements. Values are exposed in `api.extensionSettings`. |

Universal callbacks use `input.apiVersion` and `input.stage`, plus fields specific to the listed point. `api.capability` is `algorithm-replacement` for this shared execution path, regardless of `api.mode`. Dispatch on `api.stage` and `api.mode` rather than guessing from the shape of the data. Use the [Universal Extension API](#vyre-universal-extension-api) and [Algorithm Replacement SDK](#native-algorithm-replacement-contracts) for all detailed shapes, callback order and cross-stage constraints.

### UI with Calibration, AVR Suite and Measurement Wizard

| Need | Supported integration |
| --- | --- |
| Custom page with controls or charts | `vyre.ui` contributes tabs to the **Calibration** sidebar. A registered tab can stay selected while the user visits **AVR Suite**. Set a tab’s `placement` to `calibration` to render it instead as a host-styled, collapsed section in Calibration Settings; its title names the section. Returning to Calibration restores the active view. If refresh, disable or removal withdraws the selected tab, Calibration returns to Overview. Background refresh does not take focus from AVR Suite. |
| User-invoked ordinary view or converter | API 1 plugin tool from **App Settings → Plugins**. Its view is separate from `vyre.ui` tabs and obeys the legacy component schema. The same host actions expose import and export. |
| Persistent preference | Legacy fields appear under the owner in Plugins. `vyre.settings` supports the same basic field types, plus native placement of boolean, slider and select fields. Placements are exactly `calibration`, `advanced`, `target`, and `app` (General). Plugin-tab inputs are transient request values. |
| A receiver page, receiver preference, modal wizard step, custom terminal, automatic upload or scaler | The host owns these surfaces. There is no plugin registration location for AVR Suite pages, receiver graphics/commands, Quick Select actions, the Measurement Wizard, AVR upload, or App Settings → AVR Suite. A theme can style documented controls. A UI plugin can describe its own workflow on a Calibration tab. |
| Measurement integration | Use `vyre.measurements` for the supported data provider, or `measurements:read` for read-only access approved by the host. Native capture, receiver discovery/control, filter upload, wizard UI and microphone placement remain host-owned. |

#### Community links and Changelog

VYRE owns the AVS Forum and GitHub buttons and the Changelog page in App Settings. The buttons open fixed host-configured destinations in the user's browser; the Changelog fetches the latest published stable GitHub release notes for display. These are host UI features: they introduce no plugin action, callback, permission, manifest field or general browser/filesystem/network access. Release notes are informational and are not a signed update manifest. Plugins should provide their own supported UI and must not scrape, alter or invoke these host controls. Theme authors can consult the Theme SDK for palette and styling scope.

#### Current host receiver workflow and plugin boundaries

The AVR Suite is a host-owned desktop surface with capability-dependent Overview, Speakers, Amplifiers, Audio (including bass management), Inputs & HDMI, General (including network and zones) and Upload pages. The host selects supported modern or legacy receiver interfaces from actual responses. A particular page or setting may be absent, read-only or temporarily unavailable; no receiver model or complete cross-generation support is guaranteed. Availability is independent of the plugin's API version and of DEV versus Stable. Native measurement and upload can use the saved preferred receiver directly; a saved address is not proof of identity, compatibility or transport availability. Discovery and receiver selection remain host-owned.

Overview can show input and sound-mode selection, Movie/Music/Game/Pure receiver categories, and volume slider and step buttons. The Audio page can also show receiver-reported Auro parameters, Cinema EQ, Audio Delay and Audyssey settings when available. The host loads status asynchronously, may display loading or stale-value warnings, serializes writes, validates values and readback, and reserves receiver access against native measurement and upload. These behaviors are product UI semantics, not plugin callbacks, events, permissions or delivery guarantees. Do not scrape host DOM, inspect private IPC, rely on asynchronous timing or interpret an optimistically displayed volume as confirmed receiver state. The remote-category controls do not establish fixed sound modes.

The former Quick Start disclosure is no longer displayed on Start. The host-owned Load ADY, New Project and Measurement Wizard actions retain their existing plugin and receiver boundaries. The separate permission-gated plugin REW bridge remains available according to its documented contract. A native measurement can load an original ADY for calibration, but no plugin gains receiver discovery, AVR measurement, receiver configuration or upload authority from that fact. `vyre.measurements` supplies validated data to the existing host workflow and does not initiate a hardware capture.

The current host Measurement Wizard uses the dynamic 3D room for setup, microphone placement and live channel progress, with receiver-reported configuration choices and a separate measurement selection. The host refreshes receiver configuration after confirmed changes and enforces measurement-plan validation; missing layout control does not by itself establish that a requested configuration is executable. The native ADY workflow recognizes the documented Dolby, Height and Top identities where receiver and ADY evidence exists. These are host behaviors, not plugin APIs, and do not guarantee hardware support. Plugins must not infer receiver capabilities or write access from a channel name. The host achievement counters and secret achievements likewise expose no plugin extension point or event.

The native final speaker-level matcher quantizes requested trim to 0.5 dB and limits additional raises using `min(12, max(existingTrim, floor(2 * (12 - peakEqDb)) / 2))`; pre-existing higher sums are retained. The reported modeled digital headroom is a separate maximum of EQ peak plus trim and is not a measured AVR clipping threshold. This native policy is not a plugin permission or a new replacement contract; plugin-produced results remain subject to the applicable existing validation and export contracts.

No new receiver-control extension point, API method, permission, theme capability or manifest field was introduced by these UI and transport changes. Existing plugin settings, tools and Calibration tabs remain independent of receiver preferences and AVR Suite navigation. The existing permission whitelist, activation/digest checks, sandbox, data validation and session constraints documented here are unchanged; unsupported declarations continue to fail closed. Actual receiver compatibility and acoustic results require validation on the specific hardware.

#### Tab and view validation

Initial UI payload has no action fields. Return `{apiVersion:1,tabs:[{id,title,description?,view}]}`, using a unique tab ID per declaration (1–48 lowercase ASCII letters, digits or hyphens, starting with a letter or digit), a nonempty title of at most 120 characters, optional description up to 500, optional `placement: "calibration"`, and 0–64 tabs. A placed tab appears as a collapsible section in Calibration Settings instead of a sidebar tab; omit `placement` for the existing behavior. For an action the callback receives `tabId`, `action`, and `values`. Return `{apiVersion:1,view}`. The view is always `{apiVersion:1,components:[…]}` with 0–30 components. Replacing the result replaces that tab's view. The default application order is deterministic by plugin, extension and tab IDs.

| Component | Required fields besides `type,text` and limits |
| --- | --- |
| `heading`, `paragraph` | None. |
| `metric` | `value`, string up to 300 characters. |
| `button` | `action`, 1–64 lowercase letters, digits, underscores or hyphens. |
| `chart` | Legacy `points` or named `series`; see the multi-series and optional `xScale` contract above. |
| `input` | Unique `id` and string `value` up to 500 characters. |
| `select` | Unique `id`, string `value` and 1–100 unique string `options` (200 characters each). Value must occur in the options. Optional `action` runs on user change. |
| `checkbox` | Unique `id` and boolean `value`; optional `action` runs on user change. |
| `slider` | Unique `id`, finite numeric `value,min,max,step`. Min < max, positive step, endpoints within ±1e9, value within the interval and on the step measured from min. |
| `file` | Unique `id`; the host shows a user-controlled `.txt` / `.cal` file picker. |
| `table` | `headers`, 1–20 strings, and `rows`, at most 100 equally sized arrays matching header count. Strings are at most 300 characters. |

Each `text` is a string up to 1000 characters. Use 1–64 lowercase letters, digits, underscores or hyphens for input IDs and exclude `__proto__`, `constructor`, and `prototype`. Action values are strings up to 500 characters, finite numbers with absolute value at most 1e9, booleans, or a file value. A file value is `null` when no file was selected, otherwise `{name, text}`: a filename of at most 200 characters and user-selected UTF-8 text up to 2 MiB. There are at most 30 keys and 12,591,104 serialized JavaScript characters in total. The file is read only after the user selects it and invokes a plugin button. It grants no filesystem path or general filesystem access. Input, select, checkbox, slider, file and table are available in the extended tab view. Ordinary `ui` and Engine API 2 use heading, paragraph, metric, button and chart.

A file picker is transient. A plugin that needs the content in a later measurement-provider invocation must validate it and persist a suitably compact representation using `api.storage`; the existing 64 KiB storage quota and complexity limits still apply. The plugin decides how to interpret and apply a microphone calibration; the host does not automatically apply a file selected by a plugin. For example:

```js
// In the initial ui-content-v1 response's tabs array:
{ id: 'mic-settings', title: 'REW Bridge', placement: 'calibration',
  view: { apiVersion: 1, components: [
    { type: 'file', id: 'mic_file', text: 'Microphone calibration file' },
    { type: 'button', text: 'Save', action: 'save_mic' }
  ] } }

// In the corresponding action callback:
if (input.action === 'save_mic') {
  const file = input.values.mic_file;
  if (!file) throw Error('Select a calibration file first.');
  // Validate and compact file.text before api.storage.set(...).
}
```

The loaded ADY is a receiver and channel template for a measurement provider. When the provider replaces its impulse responses, the original ADY's native microphone-correction marker no longer describes the new impulses; VYRE does not automatically apply the receiver microphone profile to these external measurements. Providers remain responsible for their own correction and timing reference.

### Settings field schema

Each field uses a `key` starting with a lowercase ASCII letter, followed by up to 31 lowercase letters, digits or underscores. `label` is nonempty and at most 80 characters. Optional `group` and `description` are at most 80 and 300 characters respectively. Every field has a `type` and a matching `default`. Booleans require true or false. Strings allow up to 200 characters. Selects need 1–20 unique nonempty string options of at most 80 characters; their default must be an option. Number and slider values must be finite. Choose optional finite `min`, `max` and positive `step` for numbers, and supply both endpoints for a slider. A stepped value is measured from min, or from zero if no min was supplied. Other types cannot use numeric bounds. Universal settings reject the reserved object keys. Allowed extra field `placement` and the four native locations are described above. An editor action has no inherent authority to write a setting outside its own schema.

### Security and handling errors

- Manifest file formats pass text or canonical Base64 bytes through user-controlled file pickers. Without a declaration, import accepts UTF-8 TXT, CSV and JSON and export defaults to UTF-8 TXT. Ordinary plugin file input/output is limited to 2 MiB of decoded data. Ordinary API 1 strings and serialized results are limited to 3,145,728 JavaScript code units. Universal results are normally limited to 32,768 units, with the documented exceptions for speaker EQ and measurement providers. Engine API 2 has independent limits.
- Plugin code has no Node, Electron main process, host DOM, arbitrary filesystem, general network, shell or AVR control. Approved REW capabilities expose only a bounded local service. A plugin cannot supply a destination host, proxy or direct path. See the [REW contract](#local-rew-capability) and the [read-only measurement bridge](#read-only-measurement-bridge) before requesting permissions.
- Observe errors are isolated. A rejected or cancelled native replacement, provider or selected engine stops its affected operation. Missing permissions, stale digests, invalid geometry/data or control bounds never grant a larger runtime surface. Do not retry failed file or receiver-related actions without a fresh user action.
- Test enable/disable, removal while a tab is visible and while AVR Suite is active, an updated digest, invalid response data, and the declared target configurations. Test each required layout/viewport at user scale settings instead of assuming a fixed amount of sidebar space.

## Native DSP smoothing replacement v1

The Universal Extension API registers `vyre.dspSmoothing` with operation `replace`, contract version `1`, permissions `[]` and the existing `algorithm-replacement` capability. The stage is `dsp-smoothing-v1`. The stage has one owner. It can coexist with other stages, but a full subwoofer replacement may deliberately bypass native subwoofer stages.

The isolated plugin entry receives one `configure` call at the start of a full native acoustic calibration. `input` contains `apiVersion`, `stage`, `operation`, `points`, `roles` and `grid`. The grid is a 1,053-bin logarithmic raster, starting at 10 Hz with 96 bins per octave. `api` is the normal bound replacement API, including its validated settings and storage. The smoothing contract adds no file, network, DOM, measurement acquisition or AVR authority. The host checks cancellation, the bound plugin digest and storage, and verifies the owner again before accepting a result.

### Stages

| Point | Native operation and signal |
| --- | --- |
| `frontend` | Nine-bin Gaussian on the FFT magnitude in dB. The input is sampled before microphone compensation and per-channel normalization. Used for full and short-window analyses, training/validation spectra, crossover capability, recovery, level matching and the native result. |
| `fine` | Fine target-following response. Native speaker smoothing uses a 1/24-octave Gaussian across the full frequency range, including with aggressive filtering. For subwoofers, the pre-frontend-filter spatial mean uses the existing 1/48-octave Gaussian when available; otherwise the native role-dependent filter applies. Aggressive filtering narrows the native subwoofer window. |
| `broad` | Radius-32 Gaussian baseline on the spatial average used for broadband correction and to distinguish narrow nulls from broad response trends. |
| `regularization` | Fine and broad EQ proposals before modal separation. Native speaker regularization uses the tridiagonal minimum-roughness solver. Native subwoofer regularization is identity. The host clamps replacement EQ to the original per-bin cut and boost bounds. |
| `modal-envelope` | Confidence-gated positive correction envelope for independently measured conventional subwoofers. The existing per-bin headroom, seat-confidence and original proposal caps are applied after replacement. This point exists only for the subwoofer role. |

Speaker and subwoofer roles are selected by the native call site, including conventional, independent multi-sub, shared SWMIX and Directional processing where a native stage is reached. The bound result also reuses the same program for native speaker level matching after a correction-range edit. The calibration path does not pass its smoothing program to chart smoothing, microphone or target interpolation, raw measurement previews, electrical-only export, or a separately selected Plugin Engine. The DSP export checks, modal safety gates, receiver quantization and transfer are still applied by the host.

### Result contract

Return an object with exactly `apiVersion: 1` and `programs`. For **each** point, supply exactly `speaker` and `subwoofer`. A role can be the string `native` to explicitly preserve that calculation, or an ordered array of zero to eight instructions. An empty array replaces smoothing with identity. `modal-envelope.speaker` must be `native`. At least one reachable point/role must be replaced for calibration to succeed.

Each instruction reads a `source`, either `input` or the zero-based index of an earlier instruction. The last vector is the output. Composition supports independent branches that combine later and separate algorithms for each role and stage. The following instruction fields are required in addition to `op` and `source`.

| `op` | Fields and behavior |
| --- | --- |
| `kernel` | `weights` is an odd-length array of 1–97 finite, nonnegative weights up to 1,000,000. The center must be positive. The kernel is applied in ascending bin order, with available weights renormalized at the edges. |
| `quantile` | `radius` is an integer from 1 to 48. `quantile` is from 0 to 1. Sorts the available window values and interpolates intervening ranks. |
| `bilateral` | `radius` is 1–48 bins. `sigmaBins` is 0.1–48 and `sigmaDb` is 0.1–100. Uses distance and dB similarity in the normalized Gaussian weights. |
| `ema` | `alpha` is 0.01–1. `direction` is `forward` or `backward`. Starts with the first sample in that traversal direction. |
| `math` | `operator` is `add`, `subtract`, `multiply`, `min` or `max`. `operand` is a scalar from −500 to 500 or an object containing exactly `source` to select another vector. |
| `mix` | `other` selects a second vector using the same reference rules. The result changes linearly from the first vector at `fromHz` to the second vector at `toHz`. Both values must be within 10–20,000 Hz and ordered. |

The sandbox configures the program in JavaScript. The solver interprets the returned data through a bounded numerical instruction set, so custom algorithms can be composed without running untrusted JavaScript inside the synchronous DSP loops. Arbitrary host callbacks and recursive instructions are outside this contract. The existing sandbox limits the JSON response to 32,768 JavaScript code units. Every intermediate vector must be finite and within ±1,000 dB, and the engine caps aggregate evaluation work at 250,000,000 estimated units per bound program. A step costs 1,053 × window width, with a factor of eight for a quantile. Non-window operations count as width one. The work bound also applies when a correction-range edit reuses the result. Invalid instructions, non-finite/out-of-bounds output, cancellation, ownership changes or failure at a replacement stage abort the calibration. Native processing is used only when there is no enabled owner or a role expressly requests `native`.

## Additional Universal Extension contracts

The universal API exposes `vyre.crossover`, `vyre.subwoofer` and `vyre.dspSmoothing` with operation `replace`, `vyre.crossover` with `constrain`, `vyre.speakerEq` with `transform`, `vyre.targetCurve`, `vyre.ui`, `vyre.settings` and `vyre.measurements` with operation `extend`, and `vyre.calibration` with `observe`; all use contract version 1. They use the existing native integrations, sandbox and mandatory safety checks. Reading existing measurements through `api.measurements` requires the separate `measurements:read` permission; supplying measurements through `vyre.measurements` does not grant that read permission. Unsupported points, operations, versions and permissions fail closed.

Declare the extension in the existing plugin manifest (other required metadata omitted):

```json
{
  "capabilities": ["algorithm-replacement"],
  "permissions": [],
  "extensions": [
    {"extensionId":"my-crossover", "point":"vyre.crossover", "operation":"replace", "contractVersion":1, "permissions":[]}
  ]
}
```

Ownership comes from the validated plugin ID and is bound to the existing manifest/code digest. `extensionId` is unique within the owning plugin. The plugin entry and values passed to it are exactly the existing [crossover contract](#native-algorithm-replacement-contracts): in particular `api.stage` remains `crossover-v1`, `api.mode` is `replace`, and the input and output retain version 1. The entry point is sandboxed as before, with the existing timeout, cancellation, memory and digest checks.

For the subwoofer stage, use `point:"vyre.subwoofer"` with `operation:"replace"` and `contractVersion:1`; the existing `subwoofer-optimization-v1` contract and topology restrictions apply. Both universal points may be declared in the same manifest with distinct extension IDs.

#### Measurement provider (`vyre.measurements`, contract 1)

This single-owner `extend` point supplies acoustic impulse responses for **full native calibration**. A loaded ADY is still required and remains authoritative for receiver metadata, channel identities and routing. Native VYRE performs calibration, optimization and ADY generation. The provider does not select or replace the engine, run for analysis-only operations, or provide an independent import workflow for Engine API 2.

When VYRE recognizes one shared acoustic subwoofer measurement for several receiver outputs, the provider is asked for the measured channel only, using its ADY ID and index (for example `SW1`). Empty output slots are not independent measurement requests. For an unambiguous shared input whose ADY mode is `N/A`, the provider receives `routing: "Standard"`; the original ADY mode and receiver records are retained at this input boundary. Providers must return the exact requested channel IDs and indices rather than inventing additional output measurements.

A complete illustrative `plugin.json` declaration is:

```json
{
  "id": "example-measurements",
  "name": "Example Measurements",
  "version": "1.0.0",
  "author": "Example Author",
  "description": "Measurement provider contract example.",
  "apiVersion": 1,
  "capabilities": ["algorithm-replacement"],
  "permissions": [],
  "entry": "main.js",
  "extensions": [
    {"extensionId":"measurements","point":"vyre.measurements","operation":"extend","contractVersion":1,"permissions":[]}
  ]
}
```

Place `plugin.json` and `main.js` in a plugin folder and enable the approved plugin through Settings. The entry is a sandboxed function body invoked with `input` and `api`. For this invocation, `api.capability` is `algorithm-replacement`, `api.mode` is `extend`, `api.stage` is `measurement-provider-v1`, and `api.extensionId` identifies the declaration. `input` contains:

```json
{"apiVersion":1,"stage":"measurement-provider-v1","receiver":"Receiver model","routing":"Standard","channels":[{"id":"FL","index":0},{"id":"FR","index":1},{"id":"SW1","index":2}]}
```

`routing` is `Standard` or `Directional`. Channel IDs and indices are examples; return the exact supplied descriptors, not an assumed channel order or a reconstructed receiver layout. The host requests up to 32 unique channels with unique indices in 0–63. It requests one logical SWMIX path for a shared measurement and omits additional SWMIX placeholders and the preserved electrical output. Individually measured SW1–SW4 paths remain distinct when requested. Actual receiver/layout eligibility remains subject to native validation; the provider does not invent individual responses from an aggregate measurement.

Return exactly this structure, with one channel per requested descriptor:

```js
// Shape only: obtain real samples and reference IDs from your measurement source.
return {
  apiVersion: 1,
  reference: {clockId: 'shared-clock', levelReferenceId: 'shared-level'},
  channels: input.channels.map(({id, index}) => ({
    id, index,
    positions: [{id: '0', sampleRateHz: 48000,
                 startTimeSeconds: 0, samples: measuredSamples[id]}]
  }))
};
```

`measuredSamples` in this fragment represents data supplied by the developer; the fragment is not a complete plugin. Every requested channel must appear exactly once with the matching `id` and `index`. Each channel supplies 1–8 positions with the **same set** of unique position IDs across all channels, including `"0"`. Channel IDs, position IDs and both reference IDs use 1–48 ASCII letters, digits, `_` or `-`; `constructor`, `prototype` and `__proto__` are reserved. Unknown fields are rejected in the result, reference, channel and position objects.

Each position contains an integer `sampleRateHz` from 8,000 through 192,000 Hz, a finite signed `startTimeSeconds` in −1 to +1 seconds, and 64–262,144 numeric `samples`. Every sample must be finite with absolute value at most 1,000,000, and each impulse must contain at least one nonzero sample. Total input samples must not exceed 1,048,576. The common `clockId` and `levelReferenceId` declare the shared time and level reference across all responses; they are identifiers, not proof that measurements are physically synchronized or calibrated. Sample values are passed as linear impulse amplitudes, not decibels. Timing is the start of each response relative to the shared clock; preserve real relative delays rather than independently realigning each channel.

The host resamples responses to 48 kHz and aligns their starts against the earliest provided start time, including fractional-sample alignment. After conversion and alignment, each response must still contain 64–262,144 samples, and the total must not exceed 1,048,576; large rates or timing offsets can therefore be rejected even if the original arrays fit. The JSON-serialized sandbox result is limited to 25,165,824 JavaScript string units. The execution timeout is five seconds, or 120 seconds for an approved `rew:api` plugin; the memory watchdog, cancellation, plugin enablement and digest checks also apply.

The declaration's `permissions: []` does not itself grant access to host measurements, files or the network. Reading the original measurement snapshot through `api.measurements.query` additionally needs the manifest-level `measurements:read` permission; the provider input above contains receiver/channel metadata, not waveforms. Host-mediated REW access has separate `rew:api`, `rew:write` and `rew:files` permissions and limits.

When the provider deliberately wants VYRE to use the loaded ADY measurements—for example, because REW is closed or has no measurements—it may return exactly:

```js
return { apiVersion: 1, useOriginalAdy: true };
```

This explicit response leaves the original ADY measurement samples, microphone-correction metadata, receiver information and calibration configuration intact. VYRE logs the selected source and continues with the native ADY measurement path. The provider remains bound to the run: cancellation, disabling, removal or a digest change still aborts it. This return value is supported by versions containing this change; older versions reject it. It is an alternative to the full measurement response, not an additional field on that response. Do not return `null`, an empty channel list, a false flag or extra fields.

Multiple enabled providers conflict rather than selecting one. Invalid or incomplete data, unsupported routing, owner or digest changes, errors, timeout and cancellation abort the run without a silent fallback to the ADY's acoustic measurements. A plugin that wants the fallback must explicitly return the response above; thrown errors do not trigger it. Without an enabled provider, the previous native measurement path remains in use. Native post-import checks and receiver limits continue to apply.

## Replacement composition and implementation boundaries

For the current release contract, including the `directional-to-swmix-v1` subwoofer replacement scope, see [VYRE Plugin and Engine SDK](#directional-to-swmix-subwoofer-stage-api-1). This document's aggregate restriction concerns aggregate-only input and does not describe that separately supported conversion scope.

Engine API 2 runs an independent whole-engine project. Algorithm replacements instead run one registered native stage inside the existing isolated plugin renderer; the native engine orchestrates calibration and exports the receiver data. The implemented stages are `crossover-v1` and `subwoofer-optimization-v1`. Separate phase, delay, level and EQ stages are not implemented.

For the optional general declaration of the crossover adapter, see [Universal Extension API – Phase 1](#vyre-universal-extension-api). The legacy declaration below remains supported.

### Composition and failure semantics

Legacy `replacements` and universal `extensions` normalize to the same stage ownership. A second owner for the same stage cannot be enabled. Crossover replacement conflicts with crossover constraints. Smoothing may coexist with a crossover replacement, a speaker EQ transform or a full subwoofer replacement, but can change only native smoothing points actually reached. Full replacement can bypass native subwoofer processing. Use the supported DSP smoothing role and stage matrix to choose the right boundary. Electrical-only projects reject native replacements. The standalone Engine API 2 does not consume them.

Review the [Directional-to-SWMIX request and result](#directional-to-swmix-subwoofer-stage-api-1) when a Directional topology will be converted. Its output is a shared filter bank with independent timing, trim and polarity recommendations, distinct from the ordinary Directional scope. Binding, timeout, invalid response, disabled owner or safety mismatch aborts the affected calibration. A missing enabled replacement follows the native path as usual.

## Deutschsprachiger Einstieg mit Engine-Dashboard-Beispiel

Plugins werden als Ordner `userData/plugins/<Ordner>/` mit `plugin.json` und `main.js` erkannt. Ein Plugin wird erst nach ausdrücklicher Aktivierung ausgeführt. Manifest und Code sind an einen Hash gebunden; nach Änderungen ist eine erneute Aktivierung erforderlich. `permissions` ist gewöhnlich `[]`; für lesenden Zugriff auf originale ADY-Messdaten kann ein Plugin ausdrücklich `["measurements:read"]` deklarieren. Die Freigabe wird beim Aktivieren angezeigt; Details und Grenzen stehen im Abschnitt [Universal Extension API](#vyre-universal-extension-api). Die Funktionen `analysis`, `ui`, `import`, `export` und `engine` bleiben kombinierbar. Engine API 2 arbeitet mit eigenen Projektdateien und erhält keine lesende Measurement Bridge.

### Unabhängige Engine-API 2

Eine Engine deklariert `apiVersion:2`, `capabilities:["engine"]` und `entry:"main.js"`. Der Inhalt von `main.js` ist ein JavaScript-Funktionsrumpf mit den Parametern `input` und `api`; ein Promise darf zurückgegeben werden. `examples/Demo Engine/` zeigt den vollständigen Lebenszyklus. Diese Demo führt **keine Kalibrierung** durch und gibt die Eingabedatei unverändert zurück.

Jeder Aufruf erhält `{apiVersion:2,operation,state,files}`. `operation` ist `initialize`, `getCapabilities`, `getSettings`, `openProject`, `updateSettings`, `calibrate`, `getResults`, `exportProject` oder `dispose`. Die Rückgabe ist `{apiVersion:2,state,...}`. Ein isolierter Renderer bleibt für die gesamte Projektsitzung bestehen; `state` verbleibt darin und kann beispielsweise typisierte Binärdaten enthalten. Er wird nicht zwischen Aufrufen als JSON kopiert. Nach Abbruch oder Absturz ist ein erneuter Projektimport erforderlich.

`files` enthält die originale ADY und alle zusätzlich vom Nutzer ausgewählten Dateien. Jeder Eintrag stellt `{name,size,bytes}` bereit; `bytes` ist ein `Uint8Array`. Für bestehende API-2-Plugins ist `base64` als bei Bedarf berechnete Kompatibilitätseigenschaft verfügbar. Der Host überträgt Dateien einmalig in 1-MiB-Chunks, ohne Dateipfade zu übergeben. Limits: 128 MiB pro Datei, 256 MiB pro Sitzung und höchstens 32 Dateien. Der Host überwacht den Renderer-Arbeitsspeicher mit einem 2-GiB-Budget, sofern die Plattform Prozessmetriken bereitstellt.
`api.settings` enthält die persistierten Werte des optionalen Manifest-Arrays `settings` (`string`, `number`, `boolean`, `select`, `slider`); `api.progress(fraction,message)` meldet Fortschritt von 0 bis 1. Die Sidebar-Settings stellen deklarierte Werte und eine Mehrfach-Dateiauswahl bereit. Änderungen werden beim nächsten Lauf über `updateSettings` übergeben. Auf `getSettings` und `getResults` kann ein `message`-String und optional `view:{apiVersion:1,components:[...]}` folgen. Die geprüften Komponenten sind `heading`, `paragraph`, `metric`, `button` und `chart`; Buttons rufen dieselbe Operation mit `input.action` erneut auf. HTML oder beliebiges Plugin-DOM wird nicht im Hauptfenster ausgeführt.

#### Gemeinsames Dashboard

Während `calibrate` stehen zusätzlich `api.status(message)`, `api.log(message, level)`, `api.warn(message)` und `api.error(message)` zur Verfügung. `level` ist `info`, `warning` oder `error`. `api.progress(fraction, message)` bleibt kompatibel; `fraction` ist eine Zahl zwischen 0 und 1 oder `null` für unbestimmten Fortschritt. Ohne Fortschrittsmeldung zeigt der Host ebenfalls einen unbestimmten Zustand. Status, Fortschritt und Logs erscheinen im vorhandenen Calibration-Dashboard mit dem Namen der gewählten Engine. Start, Abschluss, Fehler und Abbruch werden vom Host angezeigt.

```js
if (input.operation === 'calibrate') {
  api.status('Preparing measurements');
  api.progress(null, 'Waiting for input');
  api.log('Processing started');
  api.warn('Check the measurement setup');
  return new Promise(resolve => setTimeout(() => {
    api.progress(0.5, 'Half of the work completed');
    resolve({apiVersion: 2, state: input.state});
  }, 250));
}
return {apiVersion: 2, state: input.state};
```

Dieses Beispiel demonstriert nur die Meldungen und implementiert keine Kalibrierung. Während des aktiven `calibrate`-Aufrufs nimmt der Host höchstens 20 Nachrichten pro Sekunde und 1000 pro Aufruf an. Nachrichten müssen nicht leer und höchstens 160 Zeichen lang sein; Steuerzeichen werden entfernt. Die Ausgabe erfolgt als Text; Fehlertexte aus einer fehlgeschlagenen Engine-Operation werden vor der IPC-Übergabe auf 500 Zeichen begrenzt. Ereignisse nach Aufrufende, Abbruch, Sitzungsende oder aus einem älteren Lauf werden verworfen. Fortschrittsmeldungen sind best effort und dürfen nicht zur Übermittlung von Ergebnissen verwendet werden.

`exportProject` gibt `{apiVersion:2,state,file:{name:"name.ady",bytes:Uint8Array}}` zurück; alternativ wird weiterhin `base64` akzeptiert. Der Host prüft Namen, Endung, übertragene Chunks und Größe, zeigt die verantwortliche Engine und öffnet auf Nutzeraktion den Speicherdialog. Er schreibt die empfangenen Bytes unverändert; er prüft nicht, ob die Datei für einen Receiver fachlich korrekt ist. Plugins sind für Interpretation, Berechnung, Export und Receiver-Kompatibilität verantwortlich. Der native Parser, Solver und Serializer sind am Plugin-Pfad nicht beteiligt. Engine-Wechsel erfordert das Schließen und erneute Importieren des Projekts.

Engine-Läufe besitzen kein festes Zeitlimit. Ein manueller Abbruch zerstört die isolierte Instanz; die reine `dispose`-Aufräumoperation wird nach fünf Sekunden beendet, damit ein Engine-Wechsel nicht hängen bleibt; Fehler und Abstürze lösen keinen nativen Fallback aus. Fortschritt ist auf 20 Nachrichten pro Sekunde begrenzt. Die Sandbox besitzt keinen Node-Zugriff, keine Netzwerkberechtigung und keinen pauschalen Dateisystemzugriff. Isolation und Größenlimits reduzieren Risiken, sind aber keine Garantie gegen Chromium-Schwachstellen oder Ressourcenverbrauch.

### Weitere Fähigkeiten

Analyse-, UI-, Import- und Export-Werkzeuge können weiterhin API 1 verwenden. Optional `formats` deklariert je Fähigkeit bis zu acht `{extension,encoding}` mit `utf8` oder `base64`; Ein- und Ausgabe erfolgen über vom Benutzer ausgelöste Dialoge. Die zulässigen UI-Komponenten sind dieselben wie oben. Für diese kurzlebigen Werkzeuge gilt weiterhin ein separates Fünf-Sekunden-Sicherheitslimit. Native VYRE-Module und deren ADY-Verarbeitung sind unabhängig von diesen Plugins.

Manifest-Einstellungen unterstützen bis zu 32 Einträge. `select` verwendet ein Array `options`; `slider` benötigt numerische `min` und `max` und kann `step` angeben. Optionale `group`- und `description`-Texte werden in den Plugin-Settings angezeigt. Der Host validiert Werte und Bereiche vor dem Speichern.

### Austausch nativer Teilalgorithmen

`algorithm-replacement` ersetzt einen freigegebenen nativen Teilalgorithmus vollständig. Implementiert sind `dsp-smoothing-v1`, `crossover-v1` und `subwoofer-optimization-v1` für einen bis vier unabhängig akustisch gemessene Subwoofer sowie unterstützte SWMIX-Aggregate mit gemeinsamer EQ-Kurve und unabhängig gemessene Directional-Layouts. Die [Replacement-Dokumentation](#native-algorithm-replacement-contracts) beschreibt Vertrag, Topologiegrenzen, Validierung und Sandbox. Weitere Stufen sind nicht implementiert.

### DSP-Smoothing und aktuelle Plugin-Oberfläche

`vyre.dspSmoothing` ergänzt die Universal Extension API um eine gebundene Replacement-Stufe. Lautsprecher- und Subwoofer-Pfade lassen sich getrennt konfigurieren. Die [Vertragsreferenz](#native-dsp-smoothing-replacement-v1) beschreibt fünf native Punkte, die Programmanweisungen und Fehlerbehandlung.

Plugin-Tabs gehören zur Calibration-Navigation. AVR Suite, Measurement Wizard und die nativen Receiver-Einstellungen bleiben Host-Oberflächen. App Settings enthält weiterhin die Plugin-Verwaltung und die zuvor registrierten Plugin-Einstellungen.

## Third-party notices

Review redistribution rights for each dependency, asset, font and sample included in your package. A plugin that uses the local REW capability depends on the user's own REW installation. VYRE supplies the host and permission boundary. VYRE's runtime and installer notices apply to distributions of those components, while plugin authors remain responsible for their own source, assets and dependencies.


### Calibration report and result actions

The Calibration tab provides **Open Web Report** and **Download HTML Report** directly for an eligible completed native result. There is no separate Export & Report page. Result-placement plugin actions remain registered in the same host result-action container, alongside the report controls, and retain their existing permissions, result-generation checks and lifecycle. The direct report controls do not change saved-calibration, export-path or upload event contracts.

Plugin result actions appear in the upper Calibration action bar and retain their existing availability and lifecycle. There is no separate lower plugin-results surface. Subwoofer polarity guidance remains in the process log.

Host-rendered plugin checkbox inputs use the shared theme-aware checkbox presentation. Their existing boolean values, events, permissions and lifecycle are unchanged.

The Acoustic Studio dashboard presents the existing host result and PEQ interactions; its channel and graph layout does not add plugin permissions, result fields, or lifecycle events. Existing plugin results and result actions retain their documented host placement.


### Receiver overview presentation

The AVR Suite overview retains the existing host controls and receiver bindings. Its four surfaces and illustrative channel visualization are host-owned; the new theme roles do not add plugin receiver access, control permissions, or a plugin extension point. The room reflects active reported channel identifiers and the current receiver snapshot, not measured physical locations.

### Receiver session coordination

AVR Suite operations, receiver background reads, native ADY upload and the Measurement Wizard are coordinated by the host. A receiver operation can temporarily be busy while another workflow owns the session. Discovery, web control and Audyssey transport availability are distinct; discovery alone does not establish upload readiness. A saved receiver address is used directly; identity remains unconfirmed when no current identity evidence is available, and an observed mismatch is rejected. Receiver search is an explicit user action. An unconfirmed transfer or measurement cleanup requires the user to check the receiver before retrying. These host safeguards do not add plugin receiver access, networking permissions, theme requirements or SDK extension points.

### Calibration preset settings and session scope

Loading a calibration preset or importing calibration settings applies its validated plugin and extension settings to the current session. It does not overwrite the plugin preferences explicitly saved in App Settings. Preset snapshots capture the effective session values; unloading the preset or starting a new project without loaded calibration settings clears the preset overrides. On a new application session the persisted plugin preferences remain available, while preset overrides are not restored automatically. Existing plugin settings, permissions, activation and digest validation are unchanged.

### Directional conversion with no SWMIX preference target

For the native Directional-to-SWMIX path, an explicit `none` SWMIX assignment derives a single in-room target from the complex sum of the original physical measurements at their original receiver distance and trim settings. The native half-octave target policy and common training-position split are used, with the subwoofer 25–100 Hz reference band. This target is fixed for the candidate search and shares the existing acoustic target reference; individual physical SW target preferences are not added. The behavior does not add a plugin callback or change native Directional mode.

### Compatibility review against 3.6.0

See [Plugin compatibility audit](PLUGIN-COMPATIBILITY-AUDIT.md) for the source baseline, reviewed surfaces, fixes and static-review limitations. Plugin UI registrations are refreshed after settings changes; an active calibration retains its bound settings snapshot. Engine API 2 views use the same validated chart renderer as other plugin views. A valid session preset override is used when reporting extension setting validity, without rewriting stored plugin preferences.
