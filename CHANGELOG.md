<!--
+ Authors: 	Ran# <ran.hash@proton.me>
+ Created: 	2026/12/22 09:53:30.942878
+ Revised: 	2026/12/23 23:16:57.617411
-->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- CI: the Pages workflow uses actions/checkout v7, upload-pages-artifact v5 and deploy-pages v5, which run on Node 24 (GitHub warned that the Node 20 ones are deprecated) (2026-12-22)

### Fixed

- Fixed site deploys that failed when GitHub hadn't listed the uploaded files yet: the Pages workflow now tries again after 10 and 60 seconds

### Removed

- Removed the GitLab Pages copy of the page; GitHub Pages publishes it

## [0.2.0] — 2026-12-22

### Added

- Web: Breren's mark with BREREN under it, top left, links back to breren.com (taking the page's language and theme along); it grows a little and lights up on hover, as on every Breren site.
- Web: the language and theme handed over by breren.com (`?lang=&theme=`) are kept and dropped from the address bar, as on every Breren site; until a theme is picked, the page follows the system's light or dark setting live, and a saved theme is set before the first paint (2026-12-22)
- Enter in the quantity or total field draws, on the web page and in the desktop app (2026-12-22)
- Persist language selection across sessions via `localStorage` (web) and `page.client_storage` (desktop) (2026-05-20)
- Persist quantity, total, and replacement toggle across sessions (2026-05-20)
- `[project.scripts]` entry `tyche = "main:run"` for pip-installed invocation (2026-05-20)
- Migrate persistence layer from `client_storage` to `shared_preferences` async API (2026-05-20)
- `run()` wrapper function; `__main__` block delegates to it (2026-05-20)

### Changed

- Web: the Breren mark and the language and theme buttons sit in the same 960 px column as on every Breren page, 24 px from the top, instead of at the window's edges; the buttons have the breren.com sizes, and the title moved down to leave them room.
- Quantity is capped at 1000 and total at 1 000 000 000, with a message in every language, so a huge draw can't freeze the page or the window (2026-12-22)
- Web: muted text (labels, subtitle, hint) uses Gruvbox's fg3 instead of fg4, to reach a 4.5:1 contrast in both themes (2026-12-22)
- Restyle web UI with the Gruvbox palette and a breren-style light/dark toggle (2026-08-05)
- Rework language picker to breren's trigger + listbox pattern, with browser-language auto-detection (2026-08-05)
- Light mode uses a neutral white/grey page instead of Gruvbox's cream `bg0`, keeping accents (orange, chip colors) authentically Gruvbox (2026-08-05)
- Draw button switched from the orange accent to an inverted ink/page fill, keeping orange reserved for smaller accents (2026-08-05)

### Fixed

- Web: a decimal quantity or total (`2.7`) is refused as not a whole number instead of being cut down to `2` without a word (2026-12-22)
- A large total no longer builds the whole 1…M pool in memory before drawing, on the web page and in the desktop app (2026-12-22)
- Web: the page keeps working when the browser refuses storage (blocked cookies, some private modes) instead of stopping with blank labels; a theme value saved by hand that isn't `light` or `dark` is ignored (2026-12-22)
- Desktop: a saved language that isn't one of en, gl, es, eo no longer stops the app at start; the window icon is found whatever folder the app is started from (2026-12-22)
- Desktop: a failure to brand the web loading screen is logged instead of silently swallowed (2026-12-22)
- Web accessibility: errors are announced (`role="alert"`), new results are read out (`aria-live`), the replacement switch shows a focus ring, the language list has a name in every language, Escape or a pick in the language list puts focus back on its button, and decorative icons are hidden from screen readers (2026-12-22)
- Relax Pillow constraint for Pyodide compatibility (2026-05-19)
- Exclude Pillow from web build (2026-05-19)
- Drop `--flutter-path` flag, unsupported in flet 0.84.0 (2026-05-19)

### Build

- `pyproject.toml`: add PEP 621 metadata — readme, license, authors, keywords, classifiers, project URLs, ruff config (2026-05-20)
- GitHub Pages: fix workflow trigger branch `master` → `main` (2026-05-20)
- GitLab Pages: fix pipeline rule branch `master` → `main` (2026-05-20)
- GitHub Pages: simplified workflow to upload pre-built `web/` dir, removing Flutter/Python build steps (2026-05-20)
- GitLab Pages: switched to `alpine:3.21` image, serving pre-built `web/index.html` without flet/uv (2026-05-20)
- Added pre-built `web/index.html` to repository (2026-05-20)
- GitLab Pages deployment via `flet publish` (2026-05-19)
- Switch build backend from virtual to hatchling; add `[build-system]` and `[tool.hatch.build.targets.wheel]` (2026-05-20)
- Drop Pillow dependency (2026-05-20)
- Set `[tool.uv] package = true` (2026-05-20)
- Bump `line-length` from 88 to 120 (2026-05-20)

### Documentation

- README: the web page at tyche.breren.com, how it's built (a static page, apart from the Flet app), the limits and the keyboard shortcuts (2026-12-22)
- `[Unreleased]` merged into one section per kind of change (2026-12-22)
- README title linked to GitHub repository (2026-05-20)
- `pyproject.toml` description filled in (2026-05-20)

## [0.1.0] — 2026-04-27

### Added

- Initial random number draw application (2026-04-26)
- GitHub Pages deployment via `flet build web` (2026-04-27)
- Esperanto language support (2026-04-27)
- Languages section in README with keyboard shortcut docs (2026-04-27)

### Changed

- Fixed-width container alignment in layout (2026-04-26)
- Desktop launch via `python main.py` (2026-04-27)
- Languages table with flags, Galician listed first (2026-04-27)

### Documentation

- README: name, description, run commands (2026-04-27)
