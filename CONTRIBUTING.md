# Contributing to NOVAX9

Thanks for helping. NOVAX9 is a community firmware mod for the Panasonic LUMIX **GX9 (model MC282) only**.
Everyone is welcome - photographers, translators, testers and developers.

Before you start, read [IMPORTANT_NOTICE.md](docs/IMPORTANT_NOTICE.md) (safety) and [DEVELOPER.md](docs/DEVELOPER.md)
(how the project fits together and what is public today).

## What we welcome right now

- **Website, docs and i18n** improvements (this repo) - copy, design, accessibility, SEO, and new translations.
- **Hardware testing and reports** - install on your own GX9, tell us what worked, and share recovery experiences.
- **Film suggestions** - film stocks or looks to add to the library.
- **Bug reports and FAQ additions.**

The firmware's reverse-engineering source is not public yet (it opens up in stages, for safety - see
docs/IMPORTANT_NOTICE.md), so we cannot accept RE-level code contributions at this time. That will change as the
project opens up.

## Reporting issues

Open a GitHub issue with:

- Your camera: confirm it is a **GX9 / GX7 Mark III (MC282)** and its firmware version.
- For a bug: what you did, what you expected, and what happened (steps to reproduce).
- For a feature or a film request: a short, concrete description.

## Pull requests

1. Fork, then branch from `main`.
2. Keep each PR focused on one thing.
3. For site copy, change **both** the inline HTML and the matching `data-i` entry in **both** the `en` and `vi`
   dictionaries, so the two languages stay in sync.
4. Reuse the existing CSS classes; do not invent new elements for something a class already covers.
5. Commit messages follow **Conventional Commits**: `feat:`, `fix:`, `docs:`, `style:`, `chore:`, `refactor:`.
6. Read [DOCS_GUIDE.md](DOCS_GUIDE.md) first, and update the matching doc in the same change - see
   [docs/SAFE_RULE.md](docs/SAFE_RULE.md). Docs matter as much as code.
7. No emoji; use a short dash " - " (never an em dash); keep everything GX9-only and honest.
8. Open the PR against `main` with a short description of what and why.

## Safety and secrecy boundaries

- **Never post reverse-engineering internals** - firmware addresses, hook sites, keys, or the loader/payload
  mechanism - in an issue or a PR. Those stay private for now, for safety.
- **Never post an unverified flash or recovery procedure.** A wrong one can brick someone's camera.

## Licence

By contributing, you agree your contribution is licensed under **MIT with the Commons Clause** - the same licence
as the project (use, modify, share and port; do not sell the software itself).

## Be kind

Be respectful and helpful. NOVAX9 is an unofficial community project, GX9 only, not affiliated with or endorsed
by Panasonic, with no warranty.
