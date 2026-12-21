# Contributing to ARA 2799 — 27xx Family Catalog

Thanks for helping improve the hub that catalogs the other 99 agents (`ara2700`–`ara2798`).

## Principles
- **Local-first:** the catalog must work offline from `index.html`; no trackers, no uploads, no account. Favorites and preferences stay on the device.
- **i18n parity:** every user-facing string exists in English, Portuguese and Spanish with the same meaning. Never add a label, role name or help text in only one language.
- **Catalog accuracy:** exactly 99 agents, numbers `ara2700`–`ara2798`, each with correct role, theme/group and link. A wrong number or dead link is a bug, not a detail.
- **Stable identifiers:** agent numbers never change meaning; cite `araNNNN` in issues and commits.

## Layout
- `index.html` — the catalog page (search, group filters, favorites, EN/PT/ES).
- `docs/guide.md` — detailed trilingual catalog guide; `docs/banner.svg` — banner.
- `examples/scenarios.md` — catalog usage scenarios with PT/ES summaries.
- `tests/run.mjs` — automated checks (including the 99-agent count). `.github/workflows/ci.yml` runs them on Node 20; `pages.yml` deploys GitHub Pages.

## Before you commit
1. Run the tests: `node tests/run.mjs` — all checks must pass, including the agent count.
2. Open `index.html` locally: search by number/role/theme, filter by group, favorite an agent, clear filters back to 99, and switch EN → PT → ES checking parity.
3. If you touched docs, keep `docs/guide.md` trilingual and `examples/scenarios.md` summaries in PT and ES.
4. Keep commits small and descriptive (one logical change per commit).

## Catalog changes
- Adding/correcting an agent entry: update number, role, theme/group and link together, in all three languages, in the same commit.
- Role names must match the agent's own repository About line.
- Translations: natural language, not word-for-word; agent numbers and scientific names stay unchanged.

## Reporting issues
Include language, browser, the agent number involved, what you expected and what happened (for search/filter bugs, the exact query and group selected).
