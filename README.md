# omarchy-plugin-creator

A [Claude Code](https://claude.com/claude-code) plugin carrying one skill:
how to create and publish an [Omarchy](https://github.com/basecamp/omarchy)
(Quattro/Quickshell) shell plugin, the way the
[didlix plugins](https://github.com/didlix?tab=repositories) are built.

The skill walks the whole arc:

- **Search first** — query the [omarchyplugins.com](https://omarchyplugins.com)
  catalogue before writing anything, so you don't rebuild what exists, and
  confirm the intended plugin ID is free (IDs are permanent).
- **Read the current rules** — the upstream development guide, publishing
  guide, and marketplace submission contract are fetched at their source
  rather than trusted from memory, because they change.
- **Conventions** — repo layout, `manifest.json` shape, the
  BarWidget/Panel/Service/Model.js split, panel handshake, IPC verbs,
  settings, theming tokens (no hard-coded colours), polling etiquette,
  dependency-free tests, CI, and README structure, distilled from
  [omarchy-plugin.chess](https://github.com/didlix/omarchy-plugin.chess) and
  its siblings.
- **Publishing** — release checklist, marketplace submission, and versioning.

## Install

```sh
claude plugin marketplace add didlix/omarchy-plugin-creator
claude plugin install omarchy-plugin-creator@omarchy-plugin-creator
```

Or from within Claude Code: `/plugin marketplace add didlix/omarchy-plugin-creator`.

## Uninstall

```sh
claude plugin uninstall omarchy-plugin-creator
claude plugin marketplace remove omarchy-plugin-creator
```

## Licence

MIT — see [LICENSE](LICENSE).
