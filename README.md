# The Universe (`/universe`) — H&H Studios

Lore hub and navigation gate for **H&H Studios** on `hollerandhellfire.net`, built for static hosting via **GitHub** (GitHub Pages or a GitHub-connected static host).

## Palette & Visual System
* **No teal**—strictly dark-brass, antique gold, umber/brown, oxblood/crimson, and molten hellfire/ember tones.
* **Tokens:** `--bg: #0b0806`, `--surface: #16110d`, `--surface-2: #211812`, `--ink: #f4eadb`, `--muted: #c2b098`, `--line: rgba(214, 166, 86, 0.28)`, `--gold: #dfb35c`, `--brass: #b5833b`, `--crimson: #7c1d18`, `--hellfire: #e25822`, `--ember: #ff9436`.
* **Spoiler mode:** Controlled via `data-spoiler="true" | "false"` on `<body>` and `[data-spoiler-btn]`.

## Assets (`/assets/`)
Place these files in `/assets/` at the repo root (or adjust paths if using a project-page subpath):
* `hh-banner-corridors.png` — Wide hero banner (*The Corridors Are Open*)
* `hh-poster-corridors.png` — Vertical poster / alt hero art
* `hh-emblem-badge.png` — Sticky header emblem & badge
* `hh-crest-gold.png` — Gold-on-black crest (*Theology Bible*)
* `hh-sigil-bone.png` — Monochrome sigil (*Factions Bibles*)
* `codex-seal.png` — Round raven seal (*Codex* cover / *Canon Bible*)
* `hh-records-corridors.jpg` — *H&H Records* mark (*Music for the Corridors*)
* `creator-kaylin-renea.png` — Creator/author portrait (Angela Kay Smith / Kaylin Renea)

## Route Map (`hollerandhellfire.net/universe`)
* `/universe` — Universe landing hub
* `/universe/sagas` — Hub for the original saga, *Universe Beyond*, and future sagas
  * `/universe/sagas/theholler` — Original 84-book saga
  * `/universe/sagas/universe-beyond` — Second, in-progress saga
* `/universe/bibles` — Reference bibles hub
  * `/universe/bibles/canon` — Canon Bible
  * `/universe/bibles/theology` — Landing page for Theology Bible, Cosmological Stack, and Ascension & Awareness Stack
  * `/universe/bibles/factions` — Landing page indexing individual faction bibles
* `/universe/spin-offs` — Hub for *Penitent Road*, *Children of the Compact*, and future spin-offs
  * `/universe/spin-offs/penitent-road`
  * `/universe/spin-offs/children-of-the-compact`
* `/universe/beyond-creation` — Crossover campaign hub
* `/universe/archives` — Master catalog index
  * `/universe/archives/theholler`
  * `/universe/archives/universe-beyond`
  * `/universe/archives/penitent-road`
  * `/universe/archives/children-of-the-compact`
  * `/universe/archives/beyond-creation`

## GitHub Hosting Notes
* **Custom domain (`hollerandhellfire.net`):** Keep a `CNAME` file at the repository root containing `hollerandhellfire.net` and configure DNS per GitHub Pages docs.
* **Subdirectory routing:** Because routes use clean paths (`/universe/sagas/theholler`), either publish matching `index.html` files per folder (e.g., `universe/index.html`, `universe/sagas/theholler/index.html`) or configure rewrites if deploying through a CDN/host in front of GitHub.
* **Repo hygiene:** Keep large raster assets under `/assets/` rather than base64-encoding them into HTML so diffs stay readable.
