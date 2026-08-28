# Publishing and marketplace

## Identity: didlix, and only didlix

Public plugin releases go out under the **didlix** GitHub account, fully
anonymous — author, LICENSE, and commits all say `didlix`, never a real
name or other account.

- Repo-local git identity (set at scaffold time, verify before pushing):
  `didlix <101367+didlix@users.noreply.github.com>`. History that went out
  under the wrong identity has had to be rewritten before — don't repeat it.
- `gh` has both accounts. `gh auth switch --user didlix`, do the GitHub work,
  then **switch back to your default account** when done.
- Marketplace replies (issue comments, review follow-ups) must also come from
  the didlix account.

## Release checklist

1. `./tests/run` passes; `omarchy plugin validate .` passes; CI is green.
2. `manifest.json` `version` and a `vX.Y.Z` git tag move together — the
   marketplace and version badges read tags.
3. A repo-root preview image for the marketplace (the panel) and
   `screenshots/bar.png` for the README. The accepted preview filenames,
   formats, and size limits are upstream spec — check SUBMISSION.md for the
   current ones rather than assuming.
4. The repo meets the marketplace's **current** listing requirements — re-read
   publish.html and SUBMISSION.md and check the repo against them at
   submission time. House style already covers the usual ones (install *and
   removal* instructions, a Dependencies and privileges section, LICENSE at
   root), but the upstream list is the one that counts.
5. `gh auth switch --user didlix` → create the public repo
   (`gh repo create didlix/omarchy-plugin.<name> --public`), push, tag.
6. Re-point the installed clone if it was tracking the local dev repo, or
   keep local-origin for dev and let users clone from GitHub.

## Marketplace submission

The marketplace is **omarchyplugins.com**, backed by
`HANCORE-linux/omarchy-plugin-marketplace` on GitHub. Read the current rules
at submission time — they change:

- https://omarchyplugins.com/publish.html — repo requirements and listing
  metadata (category, tags).
- `SUBMISSION.md` in the marketplace repo — the exact title/body format for
  submitting from the CLI or an AI agent without the issue form.
- Issue-form route:
  https://github.com/HANCORE-linux/omarchy-plugin-marketplace/issues/new?template=submit-plugin.yml
- `SECURITY.md` (scanner policy, exact-SHA rules) and `VERIFICATION.md`
  (the Verified badge) in the same repo, if the automated validation or
  verification status needs understanding.

Submit in whatever format SUBMISSION.md specifies *today* — the required
metadata, title/body format, and validation steps are its contract to define,
not this file's to remember. One durable principle worth knowing going in:
the marketplace validates listings, not security — plugins run unsandboxed
and the author stays responsible for the code. Track the submission issue and
reply as didlix.

Once listed, the plugin page is currently
`https://omarchyplugins.com/plugin.html?id=<plugin-id>`; a listing badge in
the README is the ecosystem norm:

```html
<a href="https://omarchyplugins.com/plugin.html?id=<id>"><img alt="On omarchyplugins.com" src="https://img.shields.io/badge/omarchyplugins.com-listed-8b5cf6"></a>
```

## After shipping

- Record the ship in the originating project's ROADMAP/notes if it grew out
  of one (the chess plugin came from pgn-tui's roadmap).
- Remember the deploy gotcha for the locally installed copy: `git -C
  ~/.config/omarchy/plugins/<id> pull` **and `omarchy restart shell`**.
- New releases: bump `manifest.json` version, tag `vX.Y.Z`, push both. The
  marketplace re-validates on update; keep the id forever.
