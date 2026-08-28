# Plugin conventions

Distilled from `omarchy-plugin.chess` (reference), `omarchy-plugin.pact-clock`,
`omarchy-plugin.pact-bar`, and `omarchy-openrgb`. Chess is newest; where the
repos disagree, do what chess does.

## Repo layout

```
manifest.json           # the contract
BarWidget.qml           # bar entry point: Service + Panel Loader + IpcHandler + button
Panel.qml               # popout: KeyboardPanel → PanelKeyCatcher → Flickable → Column
Service.qml             # headless Item: Process + StdioCollector + Timer + notify
Model.js                # Qt-free pure functions (all the logic worth testing)
bin/<name>-<verb>       # python3 stdlib-only helpers, executable, no extension
tests/run               # executable bash, headless, no frameworks
tests/model.test.js     # plain node:assert
.github/workflows/ci.yml
README.md  LICENSE  .gitignore  preview.png  screenshots/bar.png
```

Repo name `omarchy-plugin.<short-name>`; install directory is the manifest
`id`, not the repo name.

## manifest.json

The required fields, plugin kinds, kind → entry-point mapping, and ID rules
are **upstream spec, not house convention** — read them fresh from
https://omarchyplugins.com/develop.html and let `omarchy plugin validate .`
be the judge. Don't work from a remembered or transcribed copy of the schema
(including anything in this file). What *is* house convention:

- Start from `omarchy-plugin.chess`'s manifest and keep its field order.
- `author` is `didlix`, `license` is `MIT`, and the description explains the
  behaviour ("the knight goes green when it is your move"), not a feature
  list.
- Add `"omarchy": { "clonedFrom": "omarchy.<widget>" }` when forking a stock
  widget.

## Interface (QML)

Everything in this section describes the shell's APIs *as the reference
plugins used them* (August 2026). Quattro moves — before relying on any
component name, property, or handshake detail below, verify it against the
installed tree at `$OMARCHY_PATH/shell` and its stock `plugins/`.

Standard imports: `QtQuick`, `Quickshell`, `Quickshell.Io`, `qs.Commons`,
`qs.Ui`, `import "Model.js" as Model`.

**BarWidget.qml** — root is `BarWidget` with `moduleName` = the plugin id.
Children: a `Service {}` fed the settings, a
`Loader { source: Qt.resolvedUrl("Panel.qml"); visible: false }`, an
`IpcHandler`, and a `WidgetButton`/`BarIconButton`. Handle vertical bars
(`Column` of glyphs, `fixedHeight: lines.length * Style.bar.iconSlot`).

**Panel handshake** (the shell's `Bar.findPanelWidget` contract): the
bar-widget root must expose `opened`, `open()`, `close()`, `togglePanel()`,
plus `popoutSwitchClosing`/`closeForPopoutSwitch()` forwarding. Inject
context into the loaded panel with an `injectPanel()` that sets `bar`,
`settings`, `anchorItem`, `hostWidget`, `service` — called from
`Loader.onLoaded` (plus `Qt.callLater`), `onBarChanged`, and
`onSettingsChanged`.

**Panel.qml** — `Panel { moduleName; ipcTarget; manageIpc: false }` wrapping
`KeyboardPanel` (with `focusTarget`, `contentWidth:
panel.fittedContentWidth(...)`) → `PanelKeyCatcher` (`onCloseRequested`,
`onTabRequested → bar.switchPanelFrom`, `onTextKey` for shortcuts like `r` =
refresh) → `Flickable` → `Column`. Section headers: uppercase `Text`,
`letterSpacing: 2`, bold, dim colour. Hover rows: `Rectangle { radius:
Style.cornerRadius; color: hovered ? Style.hoverFillFor(...) : "transparent" }`
with `MouseArea { hoverEnabled; cursorShape: Qt.PointingHandCursor }` and a
`PanelToolTip`. Use the shared components (`PanelActionButton`, `TextField`,
`BorderSurface`) rather than reinventing.

**IPC** — one `IpcHandler { target: "<plugin id>" }` on the bar widget, with
the Panel's own management off. Typed QML signatures. Always provide the five
routing verbs plus `refresh` and domain verbs:

```qml
function refresh(): void { ... }
function open(): void; function close(): void
function show(): void;  function hide(): void
function toggle(): void
function colours(mode: string): void   // domain verbs as needed
```

Consumers call `omarchy-shell <id> <verb>` from keybindings and menus. A
plugin with no custom verbs can skip the handler — the default `manageIpc`
gives `open/close/toggle` for free.

**Mouse:** left = toggle panel, middle = refresh/secondary, right = domain
action (open website, toggle hardware, cycle format).

**Theming — never hard-code colours.** Pull every colour through the theme:
`Color.pick("bar.<token>", fallback)` (so a theme's `[bar]` table can retint),
`bar.foreground`/`bar.barForeground`/`bar.urgent`, `Qt.darker(fg, 1.55)` for
dim text. Spacing and fonts: `Style.space(n)`, `Style.font.*`,
`Style.cornerRadius`, `Style.bar.iconSlot`, `bar.fontFamily`. When colour
carries meaning (green = go), ship alternative palettes — red/green is
exactly the pair colour blindness erases — and a mono mode that carries the
signal in text markers instead.

**Notifications** — `Quickshell.execDetached(["notify-send", "-a", "<App
Name>", title, body])`, `-u critical` for the urgent tier. Don't cry wolf:
suppress the first-fetch flood after a shell restart (known-set starts null
until one successful fetch), but never suppress genuinely critical alerts.
Open links with `Quickshell.execDetached(["omarchy-launch-browser", url])`.

## Settings

The house pattern: settings are keys on the plugin's `shell.json` bar entry,
read with `setting(key, fallback)`, **clamped defensively** with the reason
in a comment:

```qml
readonly property int refreshIntervalSec: Math.max(300, Number(setting("refreshIntervalSec", 300)) || 300)
```

Written back local-first so the UI responds on the click, then persisted:

```qml
function persistSettings(values) {
  var entry = { id: root.moduleName }
  for (var key in root.settings) if (key !== "id") entry[key] = root.settings[key]
  for (var name in values) entry[name] = values[name]
  root.settings = entry            // what the bar shows is what shell.json stores
  root.bar.shell.updateEntryInline(root.moduleName, entry)
}
```

Edit them from an in-panel settings cog; on first run with nothing
configured, show the settings themselves, not a hint at them. Document every
key in a README table (key / default / meaning).

The ecosystem alternative — declarative `barWidget.defaults` + `schema` in
the manifest so the shell renders the settings UI — is fine too; check
develop.html for the current schema field types before using it. Heavier
plugins may instead use an external state file
(`~/.local/state/<name>/state.json` watched via
`FileView { watchChanges: true }`) as single source of truth.

## Polling and processes

`Service.qml` holds `Process` (+ `StdioCollector` with `waitForEnd: true`)
and `Timer { triggeredOnStart: true; repeat: true }`. Rules:

- **Floor the interval at the upstream API's own cache rate** (chess.com ≈ 5
  min → 300 s floor) and say in the README why faster buys nothing. State the
  etiquette in the helper's docstring too.
- Helpers send a real User-Agent: `omarchy-didlix-<name>/1.0 (github.com/didlix)`.
- Single-flight (`if (proc.running) return`); a generation token so late
  replies for a changed account/config are dropped.
- **Stale data survives errors** — a dropped wifi beat should dim the panel,
  not empty it. Track `state: "loading"|"ok"|"error"` + `message`.
- For write-heavy hardware: optimistic updates, latest-wins coalescing of
  pending commands, and spare device flash on drags (`--no-save`).
- Resolve helper paths with
  `Qt.resolvedUrl("bin/x").toString().replace(/^file:\/\//, "")`.

**On-disk last-good cache** (ecosystem pattern, from `oma.chess`): persist
the last successful payload to `~/.cache/<plugin-name>/` and load it via
`FileView` at startup, so the widget renders instantly after a shell
restart, works offline, and a restart costs no API hit. This also makes
notification suppression honest — the known-items set survives the restart
instead of being rebuilt by a "skip the first fetch" heuristic. Rules that
make it safe:

- Validate before trusting: reject a cache written for a different
  account/config; never let a failed fetch overwrite previously-good data.
- Bound everything — HTTP bodies are untrusted input into a long-lived
  shell, so cap response size at the transport (`curl ... | head -c N`),
  re-check before parsing, and cap cache writes too.
- The README's uninstall instructions must remove the cache directory.

Related: if the plugin only *displays* (no notifications), skip the
background timer entirely — fetch while the panel is open, with a backoff
after failures.

## Testing

The load-bearing split: **`Model.js` is Qt-free** so it runs under node.
Export for node behind a guard at the bottom:

```js
if (typeof module !== "undefined") {
  module.exports = { buildModel, anyCritical, /* every pure fn */ }
}
```

`tests/model.test.js`: plain `node:assert`, no framework, fixture factory,
section comments per function, ends `console.log("model tests passed")`.

`tests/run`: executable bash — `set -euo pipefail`, `cd "$(dirname "$0")/.."`,
then three phases: `node tests/model.test.js`, `python3 -m py_compile bin/*`,
and an inline-python manifest assertion (id, kinds, entry point). Ends
`echo "ALL PASS"`. QML needs a live Quickshell, so CI covers logic, helpers,
and manifest — if QML coverage is truly needed, `omarchy-openrgb` has the
stubbed-Quickshell + `QT_QPA_PLATFORM=offscreen` pattern (borrowed from
basecamp/omarchy-basecamp-plugin).

## CI

`.github/workflows/ci.yml`, identical across the repos:

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - uses: actions/setup-node@v4
        with: { node-version: "22" }
      - name: Test suite
        run: ./tests/run
```

If the plugin forks upstream shell code, add pact-bar's
`upstream-lock-watch.yml` pattern: a daily cron diffing
`gh api repos/basecamp/omarchy/commits?path=<upstream path>` against a
committed baseline SHA, opening an issue on drift.

## README

Order: `# <plugin id>` → bar screenshot → prose that explains *why* it
behaves as it does, not just what it does → feature bullets → interaction
notes (clicks, notifications) → data source + polling rationale →
`<img src="preview.png" width="380">` of the panel → **Dependencies and
privileges** (name every binary, every network call and when it happens,
that `notify-send`/`omarchy-launch-browser` are used) → Install (git clone
into the id-named dir + the `shell.json` snippet, or `omarchy plugin add
<repo-url> --enable`) → Settings table → Tests. Forked plugins add a
Provenance section matching the LICENSE's "Portions copyright (c) Omarchy
contributors" line.

Voice: British English throughout (colour, licence), reasons over feature
lists. Commit subjects sentence-case and explanatory ("First run: show the
settings themselves, not a hint at them").
