# Architecture — MadAi.es

Website for **MadAi**, the Madrid AI Engineering tech community. It is a small, content-driven, bilingual (ES/EN) static site whose main job is to surface the next community event and link to the Lu.ma calendar where events are managed.

## Stack

| Concern | Choice |
|---|---|
| Static site generator | [Hugo](https://gohugo.io/) (`extended`), pinned to `0.148.2` for builds (Netlify), `0.161.0+extended` observed locally |
| Templating | Hugo's Go templates (`html/template`) |
| Markup | Markdown via Goldmark (`defaultMarkdownHandler = 'goldmark'`) |
| Styling | SCSS compiled by Hugo Pipes (`dartsass` transpiler, requires the `sass` binary in PATH) on top of vendored Bootstrap 5 |
| CSS framework | Bootstrap 5 SCSS sources, vendored in-repo under `vendor/bootstrap/` (not a package dependency) |
| Fonts | Google Fonts — Crimson Text (headings) + Open Sans (body), loaded via `<link>` in `site-style.html` (per DESIGN.md) |
| Hosting / CI | Netlify, auto-deploy from git; build command `hugo --minify` |
| External event platform | Lu.ma (embedded calendar + ticket links) |

There is **no Node/npm toolchain, no package manager, and no JS framework**. The only "dependency" is the Bootstrap SCSS source checked directly into `vendor/`.

## Build & deploy

- **Local dev:** `hugo server` (see `readme.md`).
- **Production build:** `hugo --minify` → output to `public/` (gitignored).
- **Netlify** (`netlify.toml`): pins `HUGO_VERSION = "0.148.2"`, publishes `public/`.
- SCSS pipeline (`layouts/partials/site-style.html`): uses the `dartsass` transpiler (Dart Sass, not the deprecated LibSass), so the build environment must have the `sass` binary available (locally via Homebrew; on Netlify set `HUGO_VERSION` to a Dart-Sass-bundled extended build or install `sass` in the build step). Our own SCSS is Dart-Sass-clean (module system, no deprecated globals); the only remaining deprecations originate **inside vendored Bootstrap 5.3.3** (slated to be fixed in Bootstrap 6, can't be touched per the no-edit rule on `vendor/`). Rather than silence specific deprecation IDs, Bootstrap is loaded as a **dependency**: `includePaths` adds `vendor/bootstrap` as a Sass load path (so partials `@use "bootstrap"` instead of a relative path), and `silenceDependencyDeprecations: true` suppresses warnings from dependency stylesheets only — our own code stays fully warned. In production, CSS is compiled `compressed`, fingerprinted, and served with a Subresource-Integrity hash; in dev it is `expanded` with source maps and no fingerprint. Production vs. dev is branched on `hugo.IsProduction`.

## Site configuration (`hugo.toml`)

- `baseURL = "https://madai.es"`.
- **Multilingual:** default language `es` (no subdir), secondary `en`. Both enabled. Language is selected per content file via the `*.es.md` / `*.en.md` filename suffix convention.
- Markup handler: Goldmark.
- **Output formats:** the home page emits `html` + a custom `llms` plain-text format (`[outputFormats.llms]`, `mediaType = text/plain`, `baseName = llms`) → renders `/llms.txt` (and `/en/llms.txt`) from `layouts/index.llms.txt`, a machine-readable site summary for LLM agents that auto-lists events.

## Content organization (`content/`)

Content drives everything; there is very little hardcoded copy in templates.

```
content/
  _index.{es,en}.md          # home page body (intro text)
  info/about.{es,en}.md      # "About us" page  → rendered by page.html
  events/                    # one file per language per event
    _index.{es,en}.md        # section index — activates /events and /en/events list routes
    202605-asier-marques.{es,en}.md
    202602-carlos-lopez.{es,en}.md
```

Each language variant is a sibling file with the matching `.es.md` / `.en.md` suffix. Hugo links them as translations of one logical page.

### Event front matter contract

Events live in section `events` and carry the data the home page and speaker page render. Key front-matter fields (TOML, `+++`):

- `layout = 'speaker-detail'`, `type = 'event'`
- `title`, `speaker`, `tagline`, `image` (speaker photo under `assets/img/speakers/`)
- `day`, `time`, `where` — event logistics shown on the event card
- `map` — Google Maps embed URL (rendered in an `<iframe>` with a `title` from the `map_title` i18n string for accessibility)
- `ticketsUrl` — Lu.ma ticket link; when absent the CTA renders disabled (`join_cta_pending`)
- `date` — drives ordering and "upcoming" status; the home page features the nearest event dated today or later (see `index.html` below)
- `[social]` — optional table of the speaker's links (`linkedin`, `github`, `website`, `x`, `bluesky`); each present key renders a brand-icon chip under the bio (see `speaker_bio.html`)

Event bodies use two custom shortcodes (see below) plus freeform Markdown (e.g. an agenda table).

## Templating / layouts (`layouts/`)

```
layouts/
  index.html                  # home: intro + featured next event + "more upcoming" card grid
  _default/
    baseof.html               # HTML skeleton; defines header/main/footer blocks
    page.html                 # generic content page (renders Title + .Content)
    speaker-detail.html       # event/speaker detail page (back-to-events link + two-column .Content / sticky .event-info aside)
  events/
    list.html                 # events list page: responsive card grid, sorted by date desc
  partials/
    site-style.html           # fonts + SCSS→CSS pipeline (+ "styles" block)
    site-meta.html            # per-page <title>/description, canonical, hreflang alternates, OG/Twitter cards
    schema.html               # JSON-LD structured data (Organization+WebSite on home, Event on event pages)
    site-header.html          # logo, About link, Events link, language switcher
    site-footer.html          # "give a talk" CTA (mailto) + manifesto (cached)
    event-info.html           # date/location/map/CTA card; ctx: dict "page" "kicker" (home + speaker-detail)
    event-card.html           # compact event card (events list + home "more upcoming")
  _shortcodes/
    speaker_talk.html          # renders the talk title + description
    speaker_bio.html           # renders speaker photo (resized→webp) + bio + social brand-icon chips
```

Notable template behavior:

- **`baseof.html`** composes the page from `header` / `main` / `footer` blocks, and includes `site-style`, `site-meta`, and `schema` partials in `<head>`. Footer uses `partialCached` since it's identical across pages. For accessibility: `<html lang>` is set per language (`.Site.Language.Lang`), a `.skip-link` (`skip_to_content` i18n string) is the first focusable element, and the `main` block is wrapped in a `<main id="main">` landmark that the skip link targets.
- **`site-meta.html`** is SEO-aware: per-page `<title>` (`Page title | MadAI`, site title on home), `<meta description>` from the page's `description` front matter (falling back to the `meta_description` i18n string), `<link rel="canonical">`, and `<link rel="alternate" hreflang>` for each translation plus an `x-default` pointing at the home page.
- **`schema.html`** emits JSON-LD built as Go maps and serialized with `jsonify | safeJS` (the `safeJS` is required — `html/template` otherwise re-escapes `<script type="application/ld+json">` content as a JS string). Home pages get `Organization` + `WebSite`; event pages (`.Type == "event"`) get an `Event` whose `startDate` is parsed from the `day` (`DD.MM.YYYY`) + `time` front matter (not the `date` field), with `location` (Madrid), `performer` (speaker), `organizer` (MadAI), and a free `Offer` when `ticketsUrl` is set.
- **`index.html`** supports several future events. *Upcoming* = events whose `date` is today or later (`where … "Date" "ge" (time.AsTime (now.Format "2006-01-02"))`, so an event stays upcoming its whole day), sorted `.ByDate` ascending. The nearest one is **featured** with the full layout (`.Content` + `event-info.html` card) under the `next_event` eyebrow; the rest render below as an `event-card.html` grid in `#upcoming-events` under the `more_upcoming_events` eyebrow. The grid column width follows the card count: a lone card uses `col-12 col-md-7` (aligned with the featured content column), two use `col-md-6`, three or more `col-md-6 col-lg-4`. With no upcoming events, it falls back to the most recent past event under `latest_event`. "Today" is evaluated **at build time**, so the home only rolls over to the next event after a rebuild/deploy.
- **`events/list.html`** is an editorial archive: a `.events-intro` header (`events_kicker` eyebrow, `h1`, `events_lead`, and a `<dl>` of stat figures — total talks, upcoming count (hidden when zero), and the first year under `events_stat_since`) followed by one `.events-year` chapter per year via `.RegularPages.GroupByDate "2006"` (groups and pages newest-first). Each chapter opens with a top hairline (the page's only structural rule; the first one also closes the intro), then an `h2` year with a pluralized `events_count` right-aligned on its baseline, then a Bootstrap grid of `event-card.html` cards rendered with `(dict "page" . "heading" "h3" "compact" true)`. Years before the current one get `events-year--past` (muted year).
- **`partials/event-card.html`** (context: an event page, or `dict "page" <page> "heading" "h2"|"h3" "compact" <bool>` — title outline level, default `h2`; `compact` renders the archive variant, default false) — a tear-off calendar "leaf" (`<time>` with localized month band via `time.Format "Jan"`, serif day, year), a weekday · `time` eyebrow (`time.Format "Monday"`, localized), the talk title, the speaker (round avatar from `.Params.image` via `resources.Get` → `Fill "96x96 webp q75 Top"`, name, tagline), and a footer with the venue (`where`) and the `event_card_cta` affordance. The speaker markup is a shared inner template, `event-card-speaker` (`dict "page" … "avatar" <bool>`), placed below the title with a portrait on the full card and above it without one on the compact card. Events dated before today (build time) get the `event-card--past` modifier, which mutes the leaf. The **compact** variant (`event-card--compact`, used by the events list) keeps only the leaf (month · day, no year), a text-only speaker byline above the title (name + full tagline, no portrait), and the title: the year is the chapter heading, venue/time repeat on every event and the whole card is already the link. The full variant stays on the home page, where time, venue and the CTA help plan attendance.
- **`speaker-detail.html`** includes a "back to events" link pointing to the events section index (`site.GetPage "/events"`), and lays the page out in two columns (`.event-detail`): the talk/bio/agenda `.Content` and a location + registration `.event-info` aside (the shared `event-info.html` partial, same card as the home `#next-event`, with `kicker` on → `event_info_kicker` eyebrow). The aside is `position: sticky` on desktop and, on phones, follows the event content (same order as the home `#next-event`). Date, location, map and the CTA each render only when their front-matter param is present (`ticketsUrl` absent → disabled `join_cta_pending` CTA).
- **`speaker_bio.html`** uses Hugo image processing: `resources.Get` + `.Resize` to emit a `webp q70 lanczos` image, rendered as a responsive `<img class="speaker-photo">` (full image, `width:100%`/`height:auto`, never cropped). The image path is passed via the `image` shortcode parameter. Below the bio it renders the speaker's social links from the page's `[social]` front-matter table: a fixed network order (LinkedIn, GitHub, website, X, Bluesky), each present key emitting a `.speaker-social__link` chip with an inline brand SVG (coloured via `currentColor`). Styling lives in `_speaker-social.scss`; labels use the `social_aria` / `social_website` i18n strings.
- **Header navigation** (`site-header.html`) links Home / About / Events; each gets a `current` class for the active section (`.IsHome`, RelPermalink match for About, `Section == "events"` for Events), rendered as an underline indicator.
- **Language switcher** (`site-header.html`) iterates `Site.Home.AllTranslations`, marking the active language `current`. It is rendered as plain `ES` / `EN` text links (`.lang-switch`) styled to match the nav, not as pills. The events link is resolved via `site.GetPage "/events"` (Hugo resolves the permalink per active language).

## Internationalization

Three complementary mechanisms:

1. **UI strings** — `i18n/es.toml` and `i18n/en.toml`, looked up in templates via `{{ T "key" }}` (e.g. `latest_event`, `next_event`, `more_upcoming_events`, `join_cta`, `event_info_kicker`, `meta_title`, `meta_description`, `home_h1`, `home_lead`, `talk`, `talk_title_pending`, `event_card_cta`, `events_kicker`, `events_lead`, `events_stat_since`, plus the pluralized tables `events_count`, `events_stat_talks`, `events_stat_upcoming` (TOML tables with `one`/`other`, kept at the end of each file below the flat keys), plus the accessibility strings `skip_to_content` and `map_title`). `about_speaker` uses a `%s` placeholder filled with the speaker name. The home hero `h1` (`home_h1`, keyword-focused) and lead paragraph (`home_lead`) are kept separate from the `meta_description` so the page heading and the meta tag can be optimized independently.
2. **Page content** — per-language Markdown files (`*.es.md` / `*.en.md`).
3. **Manifesto block** — `assets/i18n/{lang}/manifesto.md` is loaded by the footer via `resources.Get` and `markdownify`, keyed on `.Lang`.

## Styling (`assets/scss/`)

- The SCSS uses the Sass **module system (`@use`/`@forward`), not `@import`** — required because `@import` is deprecated in Dart Sass. Entry point `assets/scss/main.scss` is an **orchestrator only**: it `@use`s `variables` (as `*`), then loads Bootstrap **with configuration** — `@use "bootstrap" with (...)` (resolved via the `vendor/bootstrap` load path set in `site-style.html`) passes the brand overrides (grayscale palette derived from the brand blue, `$primary`, `$link-color`, `$font-family-sans-serif`, `$headings-font-family`, rounded `$border-radius`, etc.) into Bootstrap's `!default` variables — then `@use`s the region partials (`base`, `header`, `hero`, `body-details`, `footer`, `events-list`). Bootstrap must be configured (the `with` load) before any partial `@use`s it unconfigured.
- Because `@use` is file-scoped, **each region partial declares its own `@use "variables" as *`** to access the MadAi tokens. `_header.scss` additionally `@use`s `sass:color` (for `color.adjust(..., $lightness: 6%)`, replacing the deprecated global `lighten()`) and `bootstrap as bs` (for `bs.media-breakpoint-down(sm)`).
- `_variables.scss` holds **only the DESIGN.md brand tokens** (calm/editorial, brand blue `#2a6f97`, soft `#e2eef2`, Crimson Text headings + Open Sans body, fonts, `$base-space`). The Bootstrap variable overrides are no longer kept here — they live in main.scss's `@use ... with (...)` configuration block.
- The region partials carry the project-specific rules. `_base.scss` has the element resets, link/button rules, focus ring, the `.skip-link` (off-screen until focused, then pinned top-left as white-on-brand), and the `a.back` link. `_header.scss` + `_hero.scss`: the **header + `#description` form one continuous brand-blue hero**: `header` (same-hue vertical gradient `light → primary`, faint white radial dot motif masked to fade in) carries white nav links with a `.current` underline indicator and a text-link language switcher (`.lang` / `.lang-switch`, `.current` = bright white + underline); `#description` continues the surface below (gradient `primary → primary-dark`, white `h1` + light accent rule, matching dot texture, `margin-top: -1px` to hide the seam). `_body-details.scss` holds `#body-details` / `#next-event` (event content + the `.event-info` card — date/location as an icon-chip list, an embedded map in a rounded frame, and a full-width primary CTA at the bottom; `next_event` eyebrow with a brand dot), the standalone `#next-event` agenda table, the `.event-detail` two-column layout for the speaker-detail page (content + a `position: sticky` `.event-info` aside that stacks below the content on phones, with an `&__kicker` eyebrow), plus `#page`. The **header + `#description` form one continuous brand-blue hero**: `header` (same-hue vertical gradient `light → primary`, faint white radial dot motif masked to fade in) carries white nav links with a `.current` underline indicator and a text-link language switcher (`.lang` / `.lang-switch`, `.current` = bright white + underline); `#description` continues the surface below (gradient `primary → primary-dark`, white `h1` + light accent rule, matching dot texture, `margin-top: -1px` to hide the seam). Then `#body-details` / `#next-event` (event content + the `.event-info` card — date/location as an icon-chip list, an embedded map in a rounded frame, and a full-width primary CTA at the bottom; `next_event` eyebrow with a brand dot). The `.talk` block (eyebrow label via `> h2:not(.talk-title)` + sentence-case `.talk-title` on a fluid `clamp` scale) is defined directly under `#body-details` so the home (`#next-event`) and the speaker-detail page (`#page`) render the talk headline identically. Page titles use a fluid `clamp` scale — `#page h1` uses `clamp(2.2rem, 5vw, 3.4rem)`; the events archive `h1` (in `.events-intro`) is slightly larger, `clamp(2.4rem, 6vw, 3.8rem)`. Mobile-first: nav links are `white-space: nowrap` and a `media-breakpoint-down(sm)` block tightens nav/lang gaps so the header stays on one line on phones. The vertical rhythm is tuned for phones via `@media (max-width: 575.98px)` blocks in the region partials: the hero (`#description`) drops its desktop-scale top/bottom padding (and shrinks the clip), `#body-details` reduces its section padding plus the `.talk` / `.speaker-bio` / image margins, the footer trims its padding (together shrinking the trailing gap before the footer), and `#events-list .event-card` switches to `height:auto` (so single-column cards hug their content instead of stretching to equal grid heights) while its grid `row-gap` tightens to `$base-space*.75` (the year chapters already separate the groups). The separation between card rows lives on `#events-list .row` as a `row-gap` (`$base-space*1.25` on desktop), not on the card: the card is `height:100%`, so a card margin would fall outside the stretched column and the rows would touch. Bootstrap rows whose columns stack on phones but carry no trailing margin of their own (`.speaker-bio` photo→bio, the footer `.row` calendar-iframe→manifesto) get an explicit `row-gap: $base-space` in the same phone media query, so stacked columns separate as consistently as the rest of the vertical rhythm (~`$base-space` between major blocks). Links rendered as buttons (`.btn`) get an explicit `text-decoration:none` reset so they don't inherit the global underline. `#events-list` (card grid `row-gap`), `.events-intro` (two-column intro: text + serif stat figures separated by spacing only, stacking below `lg`; one staggered fade-up entrance disabled under `prefers-reduced-motion`) and `.events-year` (top `$madai-border` hairline + chapter spacing, flex head of serif year + right-aligned uppercase count on the baseline; `--past` mutes the year); `.event-card` (BEM; a CSS **size container** — `container-type: inline-size` — laid out as a grid of leaf | head, speaker, and a bottom-pinned footer; an `@container (min-width: 34rem)` rule indents the speaker under the title for the wide single home card; **no border or inner rules** — a soft tinted surface `$event-card-bg` (`color.mix($madai-light, $madai-white, 55%)`) separates it by background contrast, and the footer by spacing; the calendar leaf is a white tile with a brand month band and a soft ink shadow; hover lifts the card, deepens the surface to `$madai-light`, turns the title brand, tilts the leaf and slides the CTA arrow; `--compact` collapses the grid to a single `leaf | head` row, with the speaker byline rendered inside the head above the title (smaller name/tagline sizes; the tagline wraps, never truncates); `--past` mutes the leaf; transitions are disabled under `prefers-reduced-motion`) is a **top-level** block in `_events-list.scss` so the home `#upcoming-events` grid reuses it; the site embeds it and links tickets via `ticketsUrl`. Event registration is not handled on-site.
- `archetypes/default.md` is the scaffold for `hugo new` content (defaults `draft = true`).
- `public/` and `resources/_gen` are build output and are gitignored; `.hugo_build.lock` is a Hugo lockfile.
