<p align="center">
  <img alt="NOVA X9 - Custom Firmware for LUMIX GX9" src="assets/img/banner.png" width="820">
</p>

<h3 align="center">NOVAX9 - film looks, Real-Time LUTs and an on-screen film menu for the Panasonic LUMIX GX9</h3>

<p align="center"><b>[PUBLIC VERSION]</b> · landing page: <a href="https://hoangphi01.github.io/novax9/">hoangphi01.github.io/novax9</a></p>

<p align="center">
  <img alt="For GX9 / GX7 Mark III (model MC282)" src="https://img.shields.io/badge/for-GX9%20%2F%20GX7%20Mark%20III%20(MC282)-FEB518?style=flat-square">
  <img alt="Status: core runtime running on GX9, UI work in progress" src="https://img.shields.io/badge/status-runtime%20live%20on%20GX9%20%C2%B7%20UI%20WIP-orange?style=flat-square">
  <img alt="Announced 9 Dec 2026" src="https://img.shields.io/badge/announced-9%20Dec%202026-c98a52?style=flat-square">
  <img alt="Based on NOVA by frxncyyy" src="https://img.shields.io/badge/based%20on-NOVA%20by%20frxncyyy-blueviolet?style=flat-square">
  <img alt="Licence: MIT + Commons Clause (not for sale)" src="https://img.shields.io/badge/licence-MIT%20%2B%20Commons%20Clause-blue?style=flat-square">
</p>

---

> **[PUBLIC VERSION]** - This is the public, teaser copy of the project. The full reverse-engineering notes,
> the loader/payload source and the build & flash instructions are kept private until the first release, so that
> the open-source launch can be the first working custom firmware for the GX9. **Coming soon.**

> [!WARNING]
> **This project is ONLY for the Panasonic Lumix GX9** (also sold as the Japanese **GX7 Mark III**;
> internal model code **`MC282`**).
>
> - **Do NOT install this on a GX80 / GX85 / GX7 Mark II** (model `MC262`). For those cameras use the
>   original project: **[frxncyyy/nova](https://github.com/frxncyyy/nova)**.
> - The **original GX80 NOVA does NOT work on the GX9**, and this GX9 work does not run on the GX80 family.
>   The firmwares are different builds; installing the wrong one can harm the camera.
> - Always check your camera's model before doing anything here.

> [!NOTE]
> **The core runtime now RUNS on a real GX9**, but this is **not a finished, installable release yet.**
> Working on hardware: a card-side payload applies a film / Real-Time LUT to live view on every boot, with an
> on-screen film menu (tabbed by brand) and GX80-style button input (hold DISP to open). Still in progress: the
> full film library, polish, and a packaged "download and flash" release.

## What this is

A port of **NOVA** - film simulations, Real-Time LUTs and extra video/exposure tools - from the Lumix GX80
family to the **GX9**. The GX9 runs the same Panasonic firmware code base as the GX80 (same RTOS, same display
stack, same Photo Style menu), which is what makes the port feasible: finished NOVA on the GX80 is the template.

- **Landing page:** [hoangphi01.github.io/novax9](https://hoangphi01.github.io/novax9/)
- **Documentation:** [documentation.html](https://hoangphi01.github.io/novax9/documentation.html) - what the GX9 is, why a community mod, what NOVAX9 does, how it loads, the licence.
- **FAQ:** [faq.html](https://hoangphi01.github.io/novax9/faq.html) - common questions from GX9 owners.
- Full technical docs, source and build/flash instructions will accompany the open-source release.

## Site structure

This repo is the public landing site (served by GitHub Pages from `main`, folder `/`). It is laid out so
the NOVAX9 code and releases can live here too later (see [WEB_STATUS.md](WEB_STATUS.md)).

```
.
+- index.html            Home (hero, features, gallery, roadmap, credits)
+- documentation.html    High-level, public-safe project documentation
+- faq.html              Frequently asked questions (EN/VI, FAQ structured data)
+- assets/
|  +- css/site.css       Shared design system (one stylesheet for every page)
|  +- js/site.js         Shared EN/VI i18n, mobile nav, year, icons
|  +- img/               banner, favicons, sim_menu*, shots/ (all media)
+- robots.txt  sitemap.xml  LICENSE  README.md  WEB_STATUS.md
```

Every page shares the same header, footer, fonts, CSS variables and EN/VI i18n pattern
(`data-i` attributes + an `I18N` dictionary + `setLang()`).

## The look NOVAX9 brings

Real-time film-emulation looks applied live to the image you frame and shoot, chosen from a full-screen film
menu - on both the rear screen and the electronic viewfinder.

<p align="center">
  <img alt="NOVAX9 on-screen film menu (simulation preview)" src="assets/img/sim_menu.png" width="760">
</p>

The menu above is rendered by the project's own simulator; it will be replaced with on-camera captures as the
release nears.

## Credits and licence

- **GX9 port and reverse-engineering:** **[hoangphi01](https://github.com/hoangphi01)** - the work of bringing
  NOVA to the GX9 (MC282): firmware RE, the flash-resident loader, the runtime-from-card payload, and the
  input/overlay port.
- Based on the original **NOVA** by **[frxncyyy](https://github.com/frxncyyy/nova)** (GX80 / GX85 / GX7 Mark II)
  - the template this port follows.
- GX9 firmware reverse-engineering references: the Panasonic Lumix firmware research community, including
  `flickering-star/lumix-firmware-research` and `iampaulc/open-camera-firmware`.
- Licence: **MIT with the Commons Clause** (free to use, modify and share; not for sale), same as upstream NOVA.
  Third-party data and fonts keep their own licences.

<p align="center"><sub>Unofficial community project. Not affiliated with or endorsed by Panasonic. No warranty. Use at your own risk.</sub></p>
