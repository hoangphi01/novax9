# Safe rules

The rules that keep this repository and its live site healthy. Follow them for every change. GX9 only
(model MC282). For firmware and service-mode risk, read [IMPORTANT_NOTICE.md](IMPORTANT_NOTICE.md) first.

This file starts with the rules that stop the public site from breaking. The hardware-side DANGEROUS rules -
the operations that can brick a camera - are ported in here in stages, as the project opens up, so there is one
place to look before any risky change.

## 0. Read `DOCS_GUIDE.md` first, and keep docs current

- **Start every task by reading [DOCS_GUIDE.md](../DOCS_GUIDE.md)** - the dictionary of every file here - so you
  touch the right files and know where each kind of change is recorded. This applies to the private firmware
  repo too: read its `DOCS_GUIDE.md` first.
- **When a task changes something, update the matching doc in the same change.** Docs are as important as code,
  not an afterthought - a change that is not written down did not happen. A fix updates the lessons log, a
  feature updates the changelog/diary, moved files update `DOCS_GUIDE.md` and the structure listings, and so on.

## 1. Do not break the live site

The site is served by GitHub Pages from `main`, folder `/`. The published URLs (for example
`install.html`, linked from the release notes) must keep working.

- **Never move or rename a `.html` page, `assets/`, `robots.txt` or `sitemap.xml`.** Moving any of them changes
  a public URL and breaks every link already shared. They stay at the repo root.
- **Keep the GitHub-standard files at the root:** `README.md`, `LICENSE`, `CONTRIBUTING.md`. GitHub shows them
  in its own tabs only from the root.
- **Developer docs live in `docs/`.** This file, `IMPORTANT_NOTICE.md`, `DEVELOPER.md` and `WEB_STATUS.md` are
  reference, not pages, so they go under `docs/` and never need a stable URL.
- **When you do move a `.md`, fix every link in the same change.** Update the cross-references, then run a
  broken-link check before you commit:

  ```
  # fails loudly if any relative .md link points at a missing file
  python3 - <<'PY'
  import re, os, glob
  bad = []
  for f in glob.glob("*.md") + glob.glob("docs/*.md"):
      base = os.path.dirname(f)
      for m in re.finditer(r'\]\((?!https?://)([^)#]+\.md)(?:#[^)]*)?\)', open(f, encoding="utf-8").read()):
          p = os.path.normpath(os.path.join(base, m.group(1)))
          if not os.path.exists(p): bad.append((f, m.group(1)))
  print("BROKEN:", bad or "none")
  PY
  ```

- **New pages go in `pages/`,** never at the root - the root is only the already-published pages, which never
  move. Copy `pages/_template.html` (or `pages/blog/_post-template.html`). A new page starts `noindex` and out
  of the sitemap; when it is finished and linked, flip robots to `index, follow`, add it to `sitemap.xml` and the
  footer nav, and list it in `DOCS_GUIDE.md`. See `pages/README.md`.
- **Blueprint / reverse-engineering internals never go on the site.** They stay in the private repo
  (`BLUEPRINT.md`); when a piece is safe to share it becomes a blog post written at story level, not raw
  internals.

## 2. Writing and docs

- **English** for all docs, commits and code. (User-facing site copy is bilingual EN/VI through the site's own
  i18n; these repo docs are English.)
- **No emoji.** Use GitHub alerts or the site's Lucide icons instead.
- **Short dash** ` - `, never an em dash.
- **Never publish reverse-engineering internals** on the site or in a public doc: firmware addresses, hook
  sites, keys, and the loader/payload mechanism stay private until they are safe to share. See
  [DEVELOPER.md](DEVELOPER.md) for what is public today.
- **Strip EXIF/GPS from every photo before committing it.** Phone photos carry GPS location and device details -
  re-encode them clean (the home-page `demo/` shots were stripped this way) so publishing never leaks where or on
  what they were taken.

## 3. Commits

- **Conventional Commits:** `feat:`, `fix:`, `docs:`, `style:`, `chore:`, `refactor:`.
- **No attribution or "generated with" lines** in commits, PRs or the README.

## 4. DANGEROUS rules (hardware)

These are the operations that can brick a camera or damage hardware. They are ported here in stages, from the
private firmware project, as each becomes safe to share.

- Never flash without a full battery and owner approval - a half-flash can brick the camera.
- `card out = stock GX9` is the safety net: the runtime lives on the SD card, never only in flash. Keep it
  that way so a bad card is always recoverable by removing it.
- **Boot loop + clicking/clunking sound = IBIS actuation. Stop immediately.** A repeated click during a boot
  loop means power is cycling the IBIS (sensor-stabiliser) actuator over and over and can damage the hardware
  for good. Pull the battery and the SD card out together at once, wait ~20 seconds, then reinsert only the
  battery. Never knowingly ship a card build that can trip this.

_More DANGEROUS rules are ported in with each release._
