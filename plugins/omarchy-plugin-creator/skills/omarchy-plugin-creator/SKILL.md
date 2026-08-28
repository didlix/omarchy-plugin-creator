---
name: omarchy-plugin-creator
description: >
  Create a new Omarchy (Quattro/Quickshell) shell plugin the way the
  existing didlix plugins are built — from "is this worth building?" through
  scaffolding, conventions, tests, and marketplace publication. Use when
  starting a new bar widget, panel, service, menu, or overlay plugin, or when
  adding marketplace-readiness to an existing one. Triggers: new omarchy
  plugin, bar widget, quickshell plugin, omarchyplugins.com, plugin
  marketplace, manifest.json, publish plugin, submit plugin.
  NOT for customizing or tweaking installed plugins (use the omarchy skill)
  or for pure shell.json/theme edits.
---

# Creating an Omarchy Plugin

Reference plugin: `~/Projects/omarchy-plugin.chess` (`io.github.didlix.chess`)
— the newest and most refined. When in doubt, copy its shape.

Detailed patterns live in [conventions.md](conventions.md) (structure,
interface, settings, testing, CI, README). Release and marketplace mechanics
live in [publishing.md](publishing.md).

## Step 0 — search the marketplace before any work

Never start building until you've checked whether a plugin already does the
same thing. The marketplace catalogue is machine-readable:

```sh
curl -s https://omarchyplugins.com/catalog.json | \
  python3 -c '
import json, sys
q = sys.argv[1].lower()
for p in json.load(sys.stdin)["plugins"]:
    hay = " ".join([p["id"], p["name"], p["description"], " ".join(p.get("tags", []))]).lower()
    if q in hay:
        print(f"{p['id']}  {p['name']}  {p['repo']}\n  {p['description']}")
' "SEARCH-TERM"
```

Try a few terms (the thing, its protocol, its brand name). `catalog.json` is
the site's generated build output, so if its shape has drifted from this
snippet, fall back to browsing https://omarchyplugins.com itself (Ctrl-K
search by tags, text, authors). If a match
exists, tell the user what it is and what it covers **before** writing anything —
they may prefer to install, fork, or build anyway, but that's their call.

Also confirm the intended plugin ID is free — search the catalogue for it. IDs
are permanent, globally unique marketplace identifiers; retired IDs cannot be
reused, and renaming later breaks installs, keybindings, and the listing (the
`didlix.case-rgb` lesson: that id is kept forever).

## Step 1 — read the current upstream rules (they change; don't trust memory)

Fetch the latest before scaffolding. Locations, not contents — the contents
move:

- **Development guide** (manifest schema, plugin kinds, entry-point mapping,
  validation checklist): https://omarchyplugins.com/develop.html
- **Publishing guide** (repo requirements, listing metadata):
  https://omarchyplugins.com/publish.html
- **CLI/AI submission contract**: `SUBMISSION.md` in
  https://github.com/HANCORE-linux/omarchy-plugin-marketplace (that repo's
  `SECURITY.md` and `VERIFICATION.md` define the scanner policy and the
  Verified badge)
- **Local authority**: `omarchy plugin validate .` (wraps
  `omarchy-plugin-validate`, which mirrors the shell's `PluginRegistry.qml`).
  Run it before every commit that touches `manifest.json` or entry points.
- **Live component APIs**: Quattro is young and its QML components shift —
  verify `Panel`/`BarWidget`/`KeyboardPanel`/etc. signatures against the
  installed tree at `$OMARCHY_PATH/shell` and its stock `plugins/`, not
  against memory or old code.

## Step 2 — scaffold

- Dev repo: `~/Projects/omarchy-plugin.<short-name>`, git from the start.
- Plugin ID: reverse-DNS `io.github.didlix.<short-name>`, lowercase. This is
  the install directory name and the `omarchy-shell` IPC target — choose it
  as if it can never change, because it can't.
- Author/identity: everything public is **didlix**, never a real name.
  Set repo-local git identity immediately:

  ```sh
  git config user.name didlix
  git config user.email 101367+didlix@users.noreply.github.com
  ```

- Start from the chess repo's file set: `manifest.json`, `BarWidget.qml`,
  `Panel.qml`, `Service.qml`, `Model.js`, `bin/` helpers, `tests/run`,
  `tests/model.test.js`, `.github/workflows/ci.yml`, `README.md`, MIT
  `LICENSE` (`Copyright (c) <year> didlix`), `.gitignore`.
- Dependencies: stdlib-only Python helpers preferred; never vendor GPL code.
  Anything heavier gets a `bin/<name> setup` command that builds a venv, and
  the README documents it under Dependencies and privileges.

## Step 3 — build to the conventions

Follow [conventions.md](conventions.md). The non-negotiables:

- `Model.js` is Qt-free and tested under node; QML owns fetching/rendering.
- No hard-coded colours — `Color.pick("bar.<token>", fallback)` so themes can
  retint. If colour carries meaning, ship a colourblind mode + text marker.
- Poll no faster than the upstream API's own cache; keep stale data on error.
- Settings readable via `setting(key, default)`, clamped, documented in a
  README table.
- IPC handler on the plugin id with `open/close/show/hide/toggle` + domain
  verbs.

## Step 4 — dev-install and iterate

Install as a clone of the dev repo, named by the **id**:

```sh
git clone ~/Projects/omarchy-plugin.<name> \
  ~/.config/omarchy/plugins/io.github.didlix.<name>
```

Deploy loop after each change: commit in `~/Projects/...`, then
`git -C ~/.config/omarchy/plugins/<id> pull` **and `omarchy restart shell`** —
the shell logs "Local plugin changed, reloading" but keeps the old widget
mounted until restarted. Exercise via IPC: `omarchy-shell <id> <verb>`.

## Step 5 — publish

When it works and `./tests/run` passes, follow [publishing.md](publishing.md):
switch `gh` to didlix, create the public repo, push, tag, screenshot, submit
to the marketplace, and switch `gh` back to your default account.
