# Developer guide

A developer's map of NOVAX9: how it is built, what is public today, and where you can help. GX9 only
(model MC282). Please read [IMPORTANT_NOTICE.md](IMPORTANT_NOTICE.md) first - firmware and service-mode work
carry real risk.

## How NOVAX9 is put together

NOVAX9 installs in two parts:

- **A one-time firmware step** - a tiny flash-resident loader plus one hook, applied once. It does nothing on
  its own.
- **The card-side runtime** - the engine that lives on the SD card (`GX9LDR.BIN` + the film pack
  `NOVALUTS.BIN`) and loads on every cold boot. It applies the film LUTs and draws the on-screen menu.

Because the engine lives on the card, the camera stays reversible: **card out = a stock GX9**.

## What is public today, and why

The project **opens up in stages**, because the GX9 is far harder and riskier to modify than the GX80. Sharing
the hardened, proven parts first means opening up never puts anyone's camera at risk.

- **Public now:** this landing site (edit it freely), the install guide, the 0.1.0 release binaries + the
  one-time unlock tool, and the first field notes in [IMPORTANT_NOTICE.md](IMPORTANT_NOTICE.md).
- **Private for now:** the reverse-engineering internals - firmware addresses, hook sites, the loader/payload
  source and mechanism, and keys. These open up with each release once they are safe to share.

## Where you can help now (focus areas)

| Area | What that looks like |
|---|---|
| **The website** (this repo) | Copy, design, accessibility, SEO, bug fixes. Static HTML/CSS/JS - no build step. |
| **Translations** | Add a language to the per-page `window.I18N` dictionaries (currently EN + VI). |
| **Docs + guides** | Clarify the install guide, FAQ, or field notes; fix mistakes. |
| **Hardware testing** | Try the install on your own GX9 and report what worked, including recovery experiences. |
| **Film looks** | Suggest film stocks / LUTs to add to the 96-film library. |
| **Firmware source** | Not public yet; it opens up in stages - watch the repo and the Changelog. |

## Working on the site

The site is plain static files - open any `.html` in a browser to preview; no toolchain required.

- Every page shares the header, footer, `assets/css/site.css`, `assets/js/site.js`, and an EN/VI i18n pattern:
  text carries a `data-i` key and comes from a per-page `window.I18N = { en:{...}, vi:{...} }` dictionary applied
  by `setLang()`. Change BOTH the inline HTML and the matching dictionary entries, and keep EN and VI in sync.
- Reuse the existing design-system classes (`.callout`, `.button`, `.card`, `.badge`, `.prose`, `.spec`, ...)
  rather than inventing new ones. Callouts are full-border boxes: `.callout` (info), `.callout.warn` (amber),
  `.callout.danger` (red), `.callout.ok` (green).
- House rules: no emoji; short dash " - " (never an em dash); keep everything GX9-only and honest; never claim
  Panasonic endorsement.

See [`DOCS_GUIDE.md`](../DOCS_GUIDE.md) for a map of every file, and [`CONTRIBUTING.md`](../CONTRIBUTING.md) for the
issue/PR flow.
