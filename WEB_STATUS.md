# WEB_STATUS - NOVAX9 public landing site

Living tracker for the public site (`github.com/hoangphi01/novax9`, served at
<https://hoangphi01.github.io/novax9/>). This is the PUBLIC teaser repo only - no reverse-engineering,
addresses, loader/payload internals, service-mode specifics or keys live here. When in doubt, leave it out.

**Last updated:** 2026-12-09

## Hosting

- GitHub Pages, source = branch `main`, folder `/` (legacy build, not Actions).
- Custom domain: none. HTTPS enforced.
- `index.html` is the home; `documentation.html` and `faq.html` are standalone pages sharing the header,
  footer, CSS and i18n.

## Pages

| Page | Purpose | Status |
|---|---|---|
| `index.html` | Home: hero, "what it does", GX80 gallery, roadmap, open/free, disclaimer, credits, Fotollection promo | Live |
| `documentation.html` | Public-safe docs: the GX9, why a community mod, what NOVAX9 is/does, how it loads, compatibility, licence | Live |
| `faq.html` | 11 public-safe Q&A (EN/VI) with `FAQPage` structured data | Live |

## What the site has

- **Design system** (unchanged): fonts Bitter + Be Vietnam Pro; CSS vars (`--bg #1c1712`, `--surface`,
  `--ink`, `--muted`, `--line`, `--brand #c98a52`, `--accent #e3a067`, `--radius 18px`); 3D "lip" buttons;
  radial glow background; Lucide icons via unpkg. Now extracted to `assets/css/site.css`.
- **i18n**: EN + VI for every string via `data-i` + `I18N` dict + `setLang()` (now in `assets/js/site.js`;
  each page defines its own `window.I18N`). Language is remembered in `localStorage` and auto-picked from
  the browser on first visit.
- **Navbar**: logo + Documentation + FAQ + Sponsor + Ko-fi + EN/VI. Collapses into a hamburger menu at
  <=860px; buttons go full width; the language toggle stays reachable.
- **Mobile**: responsive at <=820px (hero stacks), <=860px (nav collapses) and <=480px (tighter spacing,
  full-width buttons, stacked note/promo/spec rows, single-column grids via `auto-fit`).
- **SEO / social**: per-page `<title>`, meta description, canonical, Open Graph + Twitter cards, theme-color.
  `WebSite` JSON-LD on home, `FAQPage` JSON-LD on the FAQ. `robots.txt` + `sitemap.xml` (all three pages).
- **Analytics**: GA4 tag `G-6S9X5DN7GL` on all three pages.
- **Structure**: all media under `assets/img/` (`banner.png`, `favicon.svg`, `favicon-256.png`,
  `sim_menu.png`, `sim_menu_bw.png`, `shots/`); shared CSS/JS under `assets/css` + `assets/js`.
  OG image absolute URL updated to `.../assets/img/banner.png`.

## Honesty guardrails (keep)

- "Coming soon" - nothing to install yet; experimental; at your own risk.
- GX9 only (MC282 / GX7 Mark III); explicitly NOT for GX80 / GX85 / GX7 Mark II.
- Not affiliated with / endorsed by Panasonic.
- Rich UI screenshots are the GX80 NOVA app ("the look coming to the GX9"); the menu preview is a simulator
  render - not GX9 captures. Stated on every page that shows them.
- Last official GX9 firmware fact: Version 1.5, July 2020 (verified via Panasonic support).

## NEXT / TODO

- [ ] Replace GX80 app screenshots + the simulator menu preview with **real GX9 captures** once the on-camera
      UI is camera-ready (update `assets/img/shots/`, `sim_menu.png`, and the "shown on the GX80" notes).
- [ ] Add a **Download / Releases page** for launch (packaged build, checksums, step-by-step flash + a
      "restore stock / card-out" note). Link it from the navbar once there is something to download.
- [ ] Plan the repo to also host the code + releases later:
      `src/` (public source at launch, MIT + Commons Clause), `releases/` (or GitHub Releases for binaries),
      keeping the site at the root so Pages keeps serving `index.html`.
- [ ] Changelog / release-notes page once there are versions.
- [ ] Consider a tiny "notify me" / GitHub watch call-to-action for launch.
- [ ] Optional: self-host the Lucide script and pin a version (currently `lucide@latest` via unpkg) for
      reproducibility and resilience.
- [ ] Add real OG image dimensions check if the banner is ever re-exported (meta says 1920x1080).

## Do NOT publish here (secrecy / be-first)

Firmware RAM addresses or hooks; the loader/payload mechanism; how auto-run / the mount-hook works;
service-mode entry combos or USB IDs; anything from BLUEPRINT.md or the RE "how"; keys. The crown-jewel
reverse-engineering stays private until the first release so the open-source launch can be the first working
GX9 custom firmware.
