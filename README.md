# Sound State Guide

An independent educational site about sound-based tools, brainwave entrainment, and the Dr. Jeffrey Thompson neuroacoustic lineage.

## Pages

- `/` — homepage (six-route picker + baseline FAQ)
- `/guide/` — core guide (entrainment basics, lossless FLAC/ALAC vs. MP3, safe pacing, FAQ)
- `/thompson-lineage/` — lineage page (Dr. Jeffrey Thompson, CNR, Scientific Sounds, Skye Collective, Skye Lounge)
- `/tools/` — tools and affiliate comparison (four tiers, verified starting points, disclosure, FAQ)
- `/share/` — first-hand experience log & submission guidelines
- `/about/` — publisher bio (Chris Bruyette), editorial verification standard, and affiliate independence policy
- `/llms.txt` — machine-readable entity summary and page index for AI crawlers

## Design direction

- calm, grounded, human tone
- subtle motion, brass fog bottom band on homepage, shared `.fog-lid` echo on inner pages
- emphasis on responsibility, clarity, and self-control
- warm neutral palette with soft blue-gray, muted green, and brass accents
- simple navigation, visible prose links, responsive tables, and zero-JS `<details>` accordions

## Deployment

GitHub Pages is configured to deploy from `main`.

## Entity Register & Node Mapping (Veracity Architecture)

Base IRI: `https://focusingpulse.github.io/Sound-State-Guide/`

### Owned Entities (Global Core defined on Homepage `/`)

| Entity | `@type` | Permanent `@id` | Fact Owner / Role |
|---|---|---|---|
| Website | `WebSite` | `.../#website` | `publisher` → `/#organization` |
| Publication | `Organization` | `.../#organization` | Independent publisher (**Sound State Guide**); `founder` → `/#person` |
| Publisher / Author | `Person` | `.../#person` | **Chris Bruyette**; `url` → `/about/#chris-bruyette`; `sameAs` → `https://github.com/Focusingpulse` |

### Verified External Subject Entities (Zero Ownership Claimed)

| Entity | `@type` | Permanent `@id` | Official Anchor (`url` / `sameAs`) |
|---|---|---|---|
| Dr. Jeffrey Thompson | `Person` | `.../thompson-lineage/#person-dr-jeffrey-thompson` | `centerforneuroacousticresearch.com/the-creator/`, `scientificsounds.com/about-us/` |
| Center for Neuroacoustic Research | `Organization` | `.../thompson-lineage/#organization-cnr` | `https://centerforneuroacousticresearch.com/` |
| Scientific Sounds | `Organization` | `.../thompson-lineage/#organization-scientific-sounds` | `https://scientificsounds.com/` |
| Skye Collective | `Organization` | `.../thompson-lineage/#organization-skye-collective` | `https://skye-collective.com/` |

### Page-to-Node Ownership Map

| Page URL | Page Node (`@type` + `@id`) | `mainEntity` | Secondary Linked Nodes |
|---|---|---|---|
| `/` | `WebPage` (`/#webpage`) | `/#organization` | `WebSite`, `Organization` (core), `Person` (core), `FAQPage` (`/#faq`) |
| `/guide/` | `WebPage` (`/guide/#webpage`) | `/guide/#article` | `Article`, `FAQPage` (`/guide/#faq`), minimal refs + `mentions` Dr. Thompson & CNR |
| `/thompson-lineage/` | `WebPage` (`/thompson-lineage/#webpage`) | `/thompson-lineage/#article` | `Article`, `FAQPage`, connected external subject nodes (Dr. Thompson, CNR, Scientific Sounds, Skye Collective) |
| `/tools/` | `CollectionPage` (`/tools/#webpage`) | `/tools/#itemlist` | `ItemList` (on-page `#anchors` only—never affiliate URLs), `FAQPage`, `mentions` Scientific Sounds & Skye Collective |
| `/share/` | `WebPage` (`/share/#webpage`) | `/#organization` (`about`) | Minimal refs for `WebSite`, `Organization`, `Person` |
| `/about/` | `AboutPage` (`/about/#webpage`) | `/#organization` | Single `AboutPage` node (no duplicate `WebPage`), `about` → `/#person` |

### Rules & Caveats

- **Affiliate link hygiene:** Every Scientific Sounds referral link (`https://scientificsounds.com/ref/18/` and `https://scientificsounds.com/sound-store/ref/18/`) carries `target="_blank" rel="sponsored nofollow noopener"` and clear adjacent disclosure. Affiliate URLs are never placed inside JSON-LD.
- **Ring 3 (`sameAs`) expansion:** `Person.sameAs` currently links to `https://github.com/Focusingpulse`. Update that GitHub profile's Name, Bio, and Website URL (`https://focusingpulse.github.io/Sound-State-Guide/`) to close the bidirectional loop. Add additional `sameAs` URLs (YouTube, LinkedIn, Substack, etc.) only once those public profiles exist and link back here.
- **Domain `@id` caveat:** Every `@id` is anchored to `focusingpulse.github.io/Sound-State-Guide/`. `@id`s are permanent—when migrating to an owned custom domain later, treat this register as a migration ledger and update every `@id`, canonical tag, `sitemap.xml`, and `llms.txt` in one atomic commit.
- **Dedicated inbox for `/share/`:** Once a dedicated Sound State Guide email is created, uncomment the FormSubmit form in `share/index.html`, insert the inbox address, submit once to verify, and add the inbox to `about/index.html`.

## Paths — read before adding a link or an asset

**Every internal path in this site is relative, and it has to stay that way.**

- On the homepage, paths are bare: `assets/css/styles.css`, `guide/`
- On a subpage, they go up one: `../assets/css/styles.css`, `../guide/`, `../about/`
- Never write a leading `/` in `href` or `src`.

Check with:
```bash
grep -rohE '(href|src)="/[^"]*"' --include='*.html' .
```
It must return nothing.

## Notes

- Educational only, never medical advice or clinical claims.
- Keep schema 100% aligned with visible on-page content.
- Keep the Thompson, CNR, Scientific Sounds, and Skye Collective surfaces distinct from Sound State Guide.
- **Content rule (Chris, 2026-10-12): no claims. First-hand experience only.** Share what is verified or actually experienced; never promise outcomes.
