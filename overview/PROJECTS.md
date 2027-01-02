# Projects using the shrippen design system

Tracking list: which landing pages follow the shared design. The central stylesheet is
`https://shrippen.github.io/v1/shrippen.css` (see [README](README.md)).

**GUI rule.** Every project's GUI is generated from Kante, not inspired by it; missing elements are added to Kante first. Kimai plugins are the exception: they use Knust, Kante's spinoff for Kimai. Text for each project's `agent.md`: [`AGENT-RULE.md`](https://github.com/shrippen/Kante/blob/main/AGENT-RULE.md) in Kante.

**Status legend**

- `central` — links the central stylesheet
- `palette` — uses the shared palette and badge colors, but not yet the central stylesheet
- `todo` — not yet checked or migrated

| Project | Page | Status | Notes |
|---|---|---|---|
| Plasmai | https://shrippen.github.io/Plasmai/ | central | Extended page in `Plasmai/docs/index.html` (showcases, flow, FAQ, roadmap); on branch `landing-page-redesign` |
| Kurrent | https://shrippen.github.io/Kurrent/ | central | Extended page in `Kurrent/docs/index.html` (views, Quick Add, flow, FAQ, roadmap; v0.4.0); on branch `landing-page-redesign` |
| PaperTTY | https://shrippen.github.io/PaperTTY/ | central | Extended page in `PaperTTY/docs/index.html` (three inline SVG graphics, modes, how it works, install, options, FAQ); no photos yet |
| FrameWidge | https://shrippen.github.io/FrameWidge/ | central | Extended page in `FrameWidge/docs/index.html` (tab showcases, tray, flow, install, config, FAQ); notices are `.callout` |
| PaperNinja | https://shrippen.github.io/PaperNinja/ | central | Extended page in `PaperNinja/docs/index.html` (scoring, screens, flow, config, security, FAQ; two screenshots); not listed on the overview page (removed from `projects.json` on request) |
| dolphin-davinci-audio-tools | https://shrippen.github.io/dolphin-davinci-audio-tools/ | central | Migrated locally; conversions table uses `.table`; has a "Why this exists" section (Resolve on Linux has no AAC) |
| kimai-holiday-bundle | https://shrippen.github.io/kimai-holiday-bundle/ | central | Extended page in `Kimai Holiday Plugin/docs/index.html` (absences, working times, calendar, holidays, install, FAQ); permissions table and API `.codeblock` |
| companion-mpris | https://shrippen.github.io/companion-mpris/ | central | New page in `companion/mpris/docs/`; one screenshot |
| kader (formerly darktable-auto-crop) | https://shrippen.github.io/kader/ | central | Extended page in `kader/docs/` (status banner "Work in progress", standalone web UI first, targets table, darktable plugin as one option, three install routes incl. Windows/Linux packages, placeholder graphics instead of screenshots, FAQ) |
| kimai-abrechnung-bundle | https://shrippen.github.io/kimai-abrechnung-bundle/ | central | Extended page in `Kimai Abrechnung/AbrechnungBundle/docs/` (workflow, billing levels, FAQ) |
| kimai-drehzettel-bundle | https://shrippen.github.io/kimai-drehzettel-bundle/ | central | New page in `Kimai Drehzettel/docs/index.html` (status banner "Early development", features with ready/planned tags, timesheet showcase, flow, TV FFS rules `.table`, phases, FAQ); mockup SVG instead of a screenshot; page is on `main`, not on `landing-page-redesign` |
| kimai-anfahrten | https://shrippen.github.io/kimai-anfahrten/ | central | New page in `Kimai Anfahrten/docs/index.html` (callout "calculation aid, not tax advice", features, Dawarich, logbook, tax, team showcases with the README screenshots, flow, install, permissions `.table`, FAQ); `page_live` false, the roadmap postpones Pages |
| Hansei | https://shrippen.github.io/hansei/ | central | Page in `hansei/docs/index.html` (callout "built with AI assistance and still young", demo screenshots `board.webp`, `review.webp`); repo made public and mirrored to GitHub in October 2026 |
| Leuchtfeuer | https://shrippen.github.io/leuchtfeuer/ | central | Page in `Leuchtfeuer/docs/index.html` (callout on flashing the Invoke, features, devices, demo screenshots `overview.webp`, `settings.webp`) |
| klang | https://shrippen.github.io/klang/ | central | Page in `klang/docs/index.html` (callout "early preview", modes, install on Arch, demo screenshots in both languages); GitHub Pages from `main`, `/docs` since 0.1.0 |
| Kontor | https://shrippen.github.io/Kontor/ | central | Page in `Kontor/docs/index.html` (callout "early version, changes music files, have a backup", features, flow, safety, install in six steps, demo screenshots); GitHub Pages from `main`, `/docs` since 0.1.0 |
| Kladde | https://shrippen.github.io/Kladde/ | central | Page in `Kladde/docs/index.html` (callout "built with AI assistance, still young, needs your own HealthLog", features, flow, install, demo screenshots of the app); GitHub Pages from `main`, `/docs` since 0.1.0 |
| Klappe Companion | https://shrippen.github.io/klappe-companion/ | central | Page in `klappe-companion/docs/index.html` (features, flow, install, demo screenshots of the app); GitHub Pages from `main`, `/docs` since 0.1.0 |
| resolve-linux-vst | https://shrippen.github.io/resolve-linux-vst/ | central | Page in `resolve-vst/docs/index.html` (local folder `resolve-vst`) (callout "independent, relies on Resolve internals, built with AI assistance", features, flow and gaps `.table`, install, FAQ); no own GUI, so no demo mode and no screenshots |
| Immich Photo Widget | https://shrippen.github.io/immich-photo-widget/ | central | Page in `immich-photo-widget/docs/index.html` (callout "young version, not affiliated with Immich", features, setup in three steps, install, FAQ, demo screenshots); fork of Plasma-Immich-Gallery |

"central" means the page links the central stylesheet and script. **Not live yet**: every project has the new page on the branch `landing-page-redesign` (pushed to the Gitea `origin`, based on `main`, or `master` for kimai-holiday-bundle), so nothing goes live before it is merged. The stylesheet only resolves once GitHub Pages is enabled for the repo `shrippen.github.io` (Settings → Pages → `main`, `/docs`) and the built `docs/v1/` is pushed; do that first, then merge the branches.

## Website material (`docs/`)

Rule: screenshots, the logo (`icon.svg`) with its monochrome twin (`icon-mono.svg`) and everything else the page uses live in the project's own `docs/` folder.

| Project | Logo | Screenshots in `docs/` |
|---|---|---|
| Kurrent | Check and wave (A) | yes (4, plus 3 detail crops) |
| Plasmai | Half ring clock (B) | yes (3, plus 1 detail crop) |
| PaperNinja | Mask badge (E) | yes (2: suggestion, linked; document thumbnails and titles pixelated) |
| PaperTTY | Ink drop (F) | no. Upstream photos exist in `pics/` but are not this fork's own |
| FrameWidge | Chip with fan (B) | yes (4, one per tab; cropped from `dist/1-4.png`, taskbar removed) |
| kimai-holiday-bundle | Umbrella (C) | yes (3: absence page, working times, absence calendar; names and hours pixelated) |
| dolphin-davinci-audio-tools | Fin (B) | yes (2: context menu with the KDE Connect device name pixelated, progress dialog with file names pixelated) |
| companion-mpris | Key cap (C) | yes (1: button page; track info pixelated) |
| kader | Film cell (F) | no. Four placeholder SVGs (`placeholder-*.svg`) stand in for before/after, detection debug image, results by label and the darktable panel |
| kimai-abrechnung-bundle | Receipt (A) | yes (1: billing overview; customers, projects, tasks and employees pixelated) |
| kimai-drehzettel-bundle | Film frame with check (E) | no. `timesheet-preview.svg` (made-up data, A4 landscape mockup of the PDF) stands in for a screenshot |
| kimai-anfahrten | Route to a pin (new, not from Logo Studio) | yes (5 of 6 used: trips, detected trips, logbook, tax report, team; test data) |
| Hansei | Sheet with cut corner, old and new side by side | yes (2 demo shots: board, review) |
| Leuchtfeuer | Beacon with rays (`icon.svg`, formerly `logo.svg`) | yes (2 demo shots: overview, settings) |
| klang | Letter k of level bars (`icon.svg`) | yes (12 demo shots, each in both languages) |
| Kontor | Books on a shelf, one leaning (`icon.svg`) | yes (7 demo shots, each in both languages) |
| Kladde | Notebook with a pulse line (`icon.svg`) | yes (3 of 4 demo shots used: home, history, more) |
| Klappe Companion | Viewfinder corners around a clapper (`icon.svg`) | yes (3 demo shots: start, take, splat) |
| resolve-linux-vst | Hook caught in a waveform (`icon.svg`) | no (no own GUI; it adds plug-ins to Resolve) |
| Immich Photo Widget | Picture frame with a flower of five petals (`icon.svg`) | yes (5 demo shots: desktop, large, setup, photos, look) |

Every project also has `docs/social-preview.png` (generated by `overview/tools/make-social.py`, referenced by `og:image`). Logos were picked from the Logo Studio artifact. Each has `icon.svg` and `icon-mono.svg` in `docs/`. Old landing-page logos are removed (`PaperNinja/docs/logo.png` and `social.png`; its README and DESIGN.md point to the new files). App icons are separate. Plasmai (`contents/images/icon.*`, `icons/`) and PaperNinja (`app/static/`) show the new logo. Kurrent's `icons/` show the new two-colour logo (the old `logo.png` in the repo root was removed). FrameWidge's tray icon is the monochrome new logo and its app icon the accent version.

### Screenshots from demo data

Screenshots come from the shared demo world "Studio Weber" (see [demo/README.md](demo/README.md)), not from real
data, so nothing needs pixelating. Every project has `demo/shots.json`; `demo/tools/screenshots.py` starts the demo and
writes `docs/shots/<name>-<lang>[-<theme>].webp`, and `demo/tools/use-shots.py` swaps them into `docs/index.html`
(DE/EN pairs via the language switch). The table above describes the older hand-made images that are still on
the pages where no demo shot replaces them. Still by hand: the Dolphin context menu and progress dialog
(native KDE windows) and the Companion button page (companion-mpris does not start as a dev module in
Companion 5.0.6). Kintsugi is known but stays internal, so it has no demo and no page; `sites.json` lists it without `url`, only for `docs/versions.json`.

## Changelog on every landing page

Every landing page has a `#changes` section (Kante `.changelog`, see `templates/landing.html` in Kante), linked from the nav and the footer. Each release adds an entry at the top, in every language of the page:

- a lead: what the release is about, in one or two sentences
- the changes grouped as New, Improved, Fixed and Note (breaking changes, steps the user must take), each point with what changed for the user and why
- graphics wherever possible: a screenshot from the demo world per visible change (`docs/shots/release-<version>-<name>-<lang>.webp`), a diagram (`.flow` or inline SVG) for changes inside
- a link to all changes (the compare view between the two tags)

The source is `CHANGELOG.md` at the repo root: one section `## [X.Y.Z] — YYYY-MM-DD` per release, newest first, holding exactly the release notes (`### English` and `### Deutsch`, each with the lead, `####` groups and the compare link). The same text goes into the release notes on Gitea and GitHub: a release workflow takes the section for the tag's version as the GitHub notes and stops when it is missing. Every repo's `agent.md` states this rule. The tool is `scripts/release-notes.sh` (`X.Y.Z` prints the notes, `--check` checks the headings in CI on every push), a copy of Kante's `tools/release-notes.sh`, synced with `tools/sync-release-notes.sh` there. Write the section before the tag. From the fourth entry on, the oldest move into `details.changelog-more`. Bump the footer version (linked to `#changes`). A release is done when the landing page shows it.

Releases from before this rule are backfilled from the history and the old notes, without graphics. Pages of projects without a release (the overview, Hansei) get the section with their first release.

| Project | Changelog from |
|---|---|
| Andon | 0.4.0 |
| Companion MPRIS | 1.0.0 |
| Dolphin Davinci Audio Tools | 1.0.0 |
| FrameWidge | 1.0 |
| Immich Photo Widget | 0.1.0 |
| Kader | 0.1 |
| Kante | 1.27 (no tags; older versions in the README) |
| Kimai Abrechnung | 1.0.0 |
| Kimai Anfahrten | 0.10.0 |
| Kimai Drehzettel | 0.1.0 |
| Kimai Farbfächer | 0.1.0 |
| Kimai Holiday Bundle | 1.0.0 |
| Knust | 1.5.0 (Gitea/GitHub releases only for 1.5.0) |
| Kladde | 0.1.0 |
| Klappe Companion | 0.1.0 |
| klang | 0.1.0 |
| Kontor | 0.1.0 |
| Kurrent | 0.1.0 |
| Leuchtfeuer | 1.0.2 (1.0.0 and 1.0.1 never built) |
| Mitori | 0.1.0 |
| PaperTTY | 1.0.0 (the fork's own; upstream history below it) |
| Plasmai | 1.0.0 |
| resolve-linux-vst | 1.0.0 |
| Hansei, overview | no release yet |

## Adding a project

1. Start from [`templates/landing.html`](https://github.com/shrippen/Kante/blob/main/templates/landing.html) in Kante and link the central stylesheet.
2. Add a row to the table above.
3. Add the project to `overview/sites.json` (id, name, folder, page URL) and to `overview/projects.json` (group, tagline, `page_live`), then run `./build.sh` so it appears on the overview page. Set `page_live` to `true` once its GitHub Pages site is enabled and merged.
4. Give it a demo mode on the shared demo world (`demo/tools/sync-demo.py`, add the project to `TARGETS`) and a `demo/shots.json`, then take the screenshots with `demo/tools/screenshots.py <id>`.
5. Give the page a `#changes` section (see "Changelog on every landing page") and fill it with the first release.
