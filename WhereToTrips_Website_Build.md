# WhereToTrips Website — Build & Progress Tracker

> **Living document.** Single source of truth for the marketing-site rebuild: plan, progress, decisions, Q&A, and direction. Update this as work happens — every session should read this first.

| | |
|---|---|
| **Project** | WhereToTrips marketing website (informational only — booking happens in the app) |
| **Repo** | `vinnyfratto/WhereToTrips-Website` · local: `D:\_Apps\WhereToTrips_Website` |
| **Live domain** | https://wheretotrips.com (GitHub Pages, CNAME) |
| **Source spec** | `C:\Users\vfrat\Downloads\WhereTo_Sitemap_Content_Architecture.docx` — "Site Map & Content Architecture" |
| **Stack** | Eleventy v3 (Nunjucks) → `_site/` → GitHub Actions deploy on push to `main` |
| **CMS** | Sveltia CMS (self-hosted `/admin`) — **decided** |
| **Overall status** | 🚀 **LIVE & CMS working** — wheretotrips.com serving the full 38-page site (`main`). Sveltia `/admin` verified: PAT login + all 14 pages / 3 collections / legal / settings, icons fixed. Next: Phase 3 polish, legal review, Q3 founders, optional OAuth worker |
| **Last updated** | 2026-06-24 |

---

> **▶ Resume here (next session).** Site is live and the CMS works end-to-end. Open items, rough priority:
> 1. **Phase 3 polish** — real per-page photography (vibe/destination/insight leaves currently reuse 4 stock images); the proprietary "by the numbers" stat page; more destination lists; **Google Search Console + Bing Webmaster Tools verified 2026-09-27** (GSC Domain property via DNS TXT; Bing imported from GSC; sitemap submitted). Next SEO step: publish the Vibe Engine guides/destinations as pages.
> 2. **Legal review** — have counsel check `/legal/privacy` + `/legal/terms` (drafts).
> 3. **Q3** — decide whether founder names appear on `/about` (currently omitted).
> 4. **Optional** — deploy `sveltia-cms-auth` Cloudflare Worker + GitHub OAuth for multi-user CMS login (Chris); currently single-user PAT. Then uncomment `base_url` in `src/admin/config.yml`.
> 5. **At launch** — flip `launchMode` `pre → post` in Settings + add real App Store / Google Play URLs; add `favicon.ico` + `apple-touch-icon.png`.
>
> Workflow: CMS edits (or local commits) to `main` auto-deploy in ~1 min via GitHub Actions. Bump `package.json` version on code changes.

## 0. How to use this doc

- **Status legend:** `☐ Not started` · `◐ In progress` · `☑ Done` · `⛔ Blocked`
- Tasks use checkboxes — tick them as you go: `- [ ]` → `- [x]`.
- New decisions go in **§10 Decisions & Q&A log** (append, don't overwrite — keep the history).
- Progress notes / dated entries go in **§13 Changelog**.
- When site code changes, bump `package.json` version (see [versioning rule](#14-reference)).

---

## Table of contents
1. [Project snapshot](#1-project-snapshot)
2. [Locked decisions](#2-locked-decisions)
3. [Current state → target](#3-current-state--target)
4. [CMS plan — Sveltia](#4-cms-plan--sveltia)
5. [Information architecture](#5-information-architecture)
6. [Page specifications](#6-page-specifications)
7. [Technical architecture](#7-technical-architecture)
8. [Build phases & task checklists](#8-build-phases--task-checklists)
9. [Inputs needed from stakeholder](#9-inputs-needed-from-stakeholder)
10. [Decisions & Q&A log](#10-decisions--qa-log)
11. [Known issues / tech debt](#11-known-issues--tech-debt)
12. [Do NOT touch](#12-do-not-touch)
13. [Changelog / progress log](#13-changelog--progress-log)
14. [Reference](#14-reference)

---

## 1. Project snapshot

**What we're building:** a multi-page marketing/discovery website that sells the WhereTo concept (budget + vibe in → destination out) and converts visitors to an app download (or early-access signup pre-launch). The website is **informational only** — no booking, no live pricing, no transactions. Every "action" hands off to the iOS/Android app.

**Audiences (in priority order):** travelers (overwhelming majority), content creators/influencers, travel-industry partners, plus press/investors.

**Why GitHub (not WordPress):** decided to stay on the existing static Eleventy + GitHub Pages stack and add a git-based CMS rather than migrate. Zero hosting cost, versioned content, fast, fully owned.

---

## 2. Locked decisions

| # | Decision | Choice | Date |
|---|---|---|---|
| D1 | Platform | **Stay on GitHub Pages + Eleventy** (no WordPress migration) | 2026-06-24 |
| D2 | CMS | **Sveltia CMS**, self-hosted at `/admin`, GitHub auth via Cloudflare Worker. NOT Pages CMS, NOT Decap (neglected/insecure). | 2026-06-24 |
| D3 | Launch state | **One switchable flag**, default **pre-launch** ("Join Early Access"); flips to post-launch ("Get the App" + store badges) in one edit. Never run both at once. | 2026-06-24 |
| D4 | Architecture | Single landing page → **~30-page hub/leaf** site; collections for repeatable leaves; reorderable typed-section blocks for page composition. | 2026-06-24 |
| D5 | Domain | Use **wheretotrips.com** everywhere. Spec's `whereto.com` is a placeholder. | 2026-06-24 |
| D6 | Branding | Keep **Wander Together™** and **Travel Vibes™**. Public "Travel Vibes" pages are distinct from the internal Vibes Engine tool. | 2026-06-24 |

---

## 3. Current state → target

**Today:** one long single-page site (`src/index.njk`) — Header → Hero → Vibes Engine → Wander Together → Conversational Search → Download CTA → Footer. Content in `src/_data/{copy,site,theme}.json`. All CSS inline in `base.njk`. Legal pages exist as static HTML.

**Target:** ~30 routes (hub + leaf), CMS-managed, with GEO/AI-crawler readiness, pre/post-launch toggle, and a flexible section-block page builder.

**Gap = this project.**

---

## 4. CMS plan — Sveltia

**What it is:** free, open-source, git-based headless CMS — the actively-maintained successor to Netlify/Decap CMS (v0.167.x, GA targeted mid-2026; ships multiple times/week). Reads a Decap-compatible `config.yml`. Strong support for typed-block lists (our flexible page builder), media library with Pexels/Unsplash search built in.

### 4.1 How it works / auth

```
src/admin/index.html + config.yml   → served at wheretotrips.com/admin
Editor → /admin → "Log in with GitHub"
Cloudflare Worker (sveltia-cms-auth) → handles GitHub OAuth handshake   ← the one piece of infra
Save → commits to repo via GitHub API → existing Action rebuilds → live in ~1 min
```

- **Auth worker:** deploy Sveltia's official `sveltia-cms-auth` to Cloudflare Workers (free tier, one-time ~10 min). Register a GitHub OAuth app, set `base_url` in config. Single-editor fallback: personal-access-token mode (no worker).
- Content stays versioned in git — every edit is a commit, fully reversible.

### 4.2 Collections (repeatable → add/remove pages from the CMS)

| Collection | Folder | Generates | Notes |
|---|---|---|---|
| Travel Vibes | `src/content/travel-vibes/` | `/travel-vibes/{slug}` | 10 to start; fixed leaf template |
| Destinations | `src/content/destinations/` | `/destinations/{slug}` | curated lists; cross-link to a vibe |
| Insights | `src/content/insights/` | `/insights/{slug}` | byline + "Last updated"; category field |
| Creator Directory | `src/content/creators/` | listed on `/partners/creators/directory` | profile cards |
| FAQ items | `src/content/faqs/` | accordion on `/faq` | category field |
| Press items | `src/content/press/` | listed on `/press` | logo + link |
| Pages (generic) | `src/content/pages/` | arbitrary new routes | for brand-new pages |

### 4.3 Section block palette (flexible page builder)

Marketing pages are a **reorderable `list` of typed blocks** the editor can add / delete / drag. Each maps to a Nunjucks partial in `src/_includes/sections/`. Initial palette:

- `hero` — split headline (pre/accent/post), lede, primary + secondary CTA, image, optional floating badge
- `feature_split` — eyebrow, title, lede, body, image, optional stat badges, L/R flip
- `tile_grid` — eyebrow, title, intro, tiles[] {label, icon/image, href, blurb} (vibes grid, use-case tiles, benefit cards, partner-types grid)
- `steps` — numbered step list (How It Works 4 steps)
- `stat_band` — "by the numbers" citable stats (GEO asset)
- `chat` — conversational-search example bubbles
- `faq_accordion` — pulls FAQ items
- `cta_band` — download/early-access band
- `store_badges` — App Store / Google Play + QR (respects launch flag)
- `email_capture` — early-access OR "email me the link" (tagged)
- `gallery` — screenshots / images
- `rich_text` — freeform markdown

> **Honest boundary:** editors add/remove/reorder from this palette. A brand-new *kind* of section (new layout) is a dev task — true of every git CMS. This is "component-based page building," not a blank canvas.

### 4.4 Media

Uploads land in `src/media/` (passthrough-copied). Drag-drop, paste-screenshot, plus built-in Pexels/Unsplash/Pixabay search. **Migrate current hot-linked Pexels images into `src/media`** during Phase 0.

### 4.5 Editor access

GitHub collaborators on the repo can log in. Add Chris (`ccupero@…`) as a collaborator at launch.

---

## 5. Information architecture

### 5.1 Sitemap tree

```
wheretotrips.com
├─ /                          Home                     [page + sections]
├─ /app                       Get the App              [page]   ← #1 CTA target site-wide
├─ /how-it-works              How It Works             [page + sections]
├─ /wander-together           Wander Together™         [page + sections]
├─ /travel-vibes              Travel Vibes (hub)       [auto-lists collection]
│   └─ /travel-vibes/{slug}   10 vibe leaf pages       ▶ COLLECTION
├─ /destinations             Destinations (hub)        [auto-lists collection]
│   └─ /destinations/{slug}   curated list leaves       ▶ COLLECTION
├─ /insights                  Insights (hub, paged)    [auto-lists collection]
│   └─ /insights/{slug}       editorial posts          ▶ COLLECTION
├─ /partners/creators         For Creators             [page]
│   └─ …/creators/directory   Creator Directory        ▶ COLLECTION
├─ /partners/industry         For Industry Partners    [page + inquiry form]
├─ /faq                       FAQ (accordion)          ▶ COLLECTION
├─ /about                     About Us                 [page]
├─ /press                     Press & Media            [page + collection]
├─ /contact                   Contact (segmented)      [page + form]
├─ /legal/privacy             Privacy Policy           [markdown]
├─ /legal/terms               Terms of Service         [markdown]
├─ /robots.txt                AI-crawler policy (§7.4)
└─ /sitemap.xml               auto-generated
```

### 5.2 Navigation

**Primary (traveler-facing):**
`Home | How It Works | Travel Vibes | Destinations | Wander Together™ | Insights | Partner With Us ▾ | [CTA button]`

- **Partner With Us ▾** dropdown → For Content Creators & Influencers · For Travel Industry Partners
- **CTA button** = launch-flag driven: pre-launch "Join Early Access" → post-launch "Get the App". Never both.

**Footer:** Get the App (badges) · About Us · Press & Media · Contact · FAQ · Privacy Policy · Terms of Service

### 5.3 Page inventory & status

| Page | Route | Model | CTA | Status |
|---|---|---|---|---|
| Home | `/` | page+sections | Get the App | ☑ |
| Get the App | `/app` | page | install / email | ☑ |
| How It Works | `/how-it-works` | page+sections | Get the App | ☑ |
| Wander Together | `/wander-together` | page+sections | Start a Group Trip | ☑ |
| Travel Vibes hub | `/travel-vibes` | hub | Explore a Vibe | ☑ |
| Travel Vibes leaves ×10 | `/travel-vibes/*` | collection | Find My [Vibe] Trip | ☑ (10) |
| Destinations hub | `/destinations` | hub | See My Matches | ☑ |
| Destinations leaves | `/destinations/*` | collection | See My Matches | ◐ (4 sample lists; add more in P3) |
| Insights hub | `/insights` | hub | — | ☑ |
| Insights posts | `/insights/*` | collection | — | ☑ (3) |
| For Creators | `/partners/creators` | page | Apply | ☑ |
| Creator Directory | `/partners/creators/directory` | collection | — | ◐ (empty-state pre-launch) |
| For Industry | `/partners/industry` | page+form | Become a Partner | ☑ |
| FAQ | `/faq` | page+accordion | — | ☑ |
| About | `/about` | page | — | ☑ (founder names TBD, Q3) |
| Press & Media | `/press` | page | — | ☑ (no coverage yet) |
| Contact | `/contact` | page+form | — | ☑ |
| Privacy | `/legal/privacy` | markdown | — | ☑ (draft — needs counsel) |
| Terms | `/legal/terms` | markdown | — | ☑ (draft — needs counsel) |
| robots.txt | `/robots.txt` | generated | — | ☑ |
| sitemap.xml | `/sitemap.xml` | generated | — | ☑ |

---

## 6. Page specifications

> Content blocks pulled from the spec. CTAs use **discovery-oriented** language ("see your matches in the app"), never "book now."

### 6.1 Home `/`
- Hero: headline, subheadline, primary CTA (Get the App), secondary CTA (Join Early Access — pre-launch only)
- Problem framing: "Where do you want to go?" vs. what people actually know (budget, dates, who, vibe)
- How It Works preview: 4 steps (Budget → Vibe → Discover → Book in the app) → `/how-it-works`
- Wander Together™ teaser → `/wander-together`
- Why Travelers Love WhereTo: 4 cards (Travel More, Stay On Budget, Discover Hidden Gems, Easy Group Travel)
- Featured Travel Vibes: tile grid → vibe leaves
- App download badges near footer (+ early-access form pre-launch)
- **SEO:** conversion-focused, not a keyword leaf. State plainly + early that WhereTo is an iOS/Android app.

### 6.2 Get the App `/app`  (interstitial — most important conversion page)
- Hero: "Get the WhereTo App" + App Store & Google Play badges, above the fold
- "What you can do in the app" list (personalized matches, Wander Together, book flights/hotels/activities)
- 2–3 screenshots or short demo
- **QR code** for desktop visitors → store listing (resolves the #1 drop-off without a form)
- Secondary (below fold): "Not ready yet? Email me the download link" — single field, distinct from early-access
- One-line cost statement (free to download; in-app booking) → full detail in FAQ
- **Design principle:** store badges first, email capture as fallback — do NOT gate badges behind email.
- **Retargeting flags:** tag this submission distinctly from Early Access + Insights newsletter (3 intents, 3 sequences); suppress install reminders after first-open; resend at ~1h and ~3 days.

### 6.3 How It Works `/how-it-works`
- Budget First (reframe destination-first search)
- Travel Vibes™ (how preference input works)
- Smart Recommendations (inputs: flights, hotels, seasonality, weather, events, budget)
- Where booking happens: explicit closing — recommendations/flights/hotels/booking all happen **in the app** + store badges. Do not simulate a booking flow.
- **SEO:** canonical home for "how does WhereTo work" / "AI travel planning". State app requirement plainly & early.

### 6.4 Wander Together™ `/wander-together`
- Problem framing (too many opinions, budgets, interests, departure cities)
- How it works: invite friends → everyone shares prefs in the app → AI finds overlap → group votes → book together in the app
- Use-case tiles: Friends Trip, Family Vacation, Bachelor/Bachelorette, Couples Getaway, Reunion, Corporate Retreat
- CTA: Get the App to Start a Group Trip
- **SEO:** each tile is a future leaf candidate (e.g. `/wander-together/bachelorette-trip-planning`) once traffic justifies.

### 6.5 Travel Vibes hub `/travel-vibes`
- Grid of all vibes: Adventure, Beach Escape, Foodie, Romantic, Hidden Gems, Family Fun, Luxury, Outdoor Explorer, Culture & History, Nightlife
- Each tile → its leaf. **Cross-link every vibe to 3–5 matching destinations.**
- Intent: experience-led ("romantic getaway ideas").

**Leaf template `/travel-vibes/{slug}`** (fixed, repeats per vibe):
- Hero: vibe name, evocative imagery, one-line description
- "What makes this a [Vibe] trip" — 3–4 defining characteristics
- Sample destinations (cards → destination leaves)
- Budget ranges typical for this vibe (e.g. "$800–$1,500 for a long weekend")
- CTA: Get the App / Find My [Vibe] Trip

### 6.6 Destinations hub `/destinations`
- Curated lists: Trending Under $2,000, Best Beach Destinations Under $1,500, Hidden Gems From Texas, Weekend Escapes From San Antonio, Best Fall Getaways
- Filter/sort entry points by budget, origin airport, season
- Intent: constraint-led. **Frame lists as illustrative/inspirational, not live bookable inventory.** Cross-link each back to a Travel Vibe.

### 6.7 Insights `/insights`
- Hub + categories: Travel Inspiration, Budget Travel, Group Travel, Hidden Gems, Travel Trends, AI & Travel
- Posts: byline + credentials + **visible "Last updated" date** (GEO recency signal)

### 6.8 For Creators `/partners/creators`
- Why Partner With WhereTo
- Benefits: affiliate revenue, co-branded destination collections, featured creator profiles, audience engagement tools, early feature access
- Link to Creator Directory (social proof)
- CTA: Apply To Become A Creator Partner

### 6.9 For Industry Partners `/partners/industry`
- The Problem (suppliers compete only after destination chosen; WhereTo engages earlier)
- Platform overview: AI Discovery Engine, Wander Together™, Booking Integration
- Why Partner: earlier-funnel access, incremental demand, group travel, data-driven recs
- Partner types grid: Airlines, Hotels, Vacation Rentals, Cruise Lines, Tourism Boards, Activity Providers, Booking Technology Partners
- Contact form · CTA: Become A Partner

### 6.10 FAQ `/faq`
Cover: how recommendations are generated · where booking happens (app, not website) · free to download + how WhereTo makes money (commission, if applicable) · what "early access" means + when the app opens · cancellation/change policy (in-app) · Wander Together privacy for group members · how budgets/prices stay accurate.

### 6.11 About `/about`
- Headline: "Reimagining How The World Plans Travel"
- Story: traditional travel search hasn't changed in decades; WhereTo starts with possibility, not a destination
- Founders: Vinny Fratto, Chris Cupero — **⚠ public names TBD (see Q3)**
- Vision: make travel discovery as intelligent as travel booking

### 6.12 Contact `/contact`
Segmented routing: Travelers (questions/support) · Creators (→ 6.8) · Travel Industry (→ 6.9)

### 6.13 Press & Media `/press`
Singleton intro + press-item collection (logo, outlet, link, date).

### 6.14 Legal
- **Privacy `/legal/privacy`** — covers website data (email, departure airport, prefs via forms) + relationship to the app's own privacy policy.
- **Terms `/legal/terms`** — website is informational only; no purchases/bookings on the website; booking governed by the separate app ToS (linked).

---

## 7. Technical architecture

### 7.1 Proposed Eleventy structure

```
src/
  _data/
    site.json        brand, nav, footer, contact, launch flag, form endpoints, store URLs
    theme.json       colors, fonts, maxWidth
  _includes/
    layouts/   base.njk · page.njk (renders sections[]) · vibe.njk · destination.njk · insight.njk
    sections/  hero · feature-split · tile-grid · steps · stat-band · chat · faq-accordion ·
               cta-band · store-badges · email-capture · gallery · rich-text
    partials/  header · footer · meta (title/desc/canonical/og) · store-buttons · qr · app-disclaimer
  content/
    pages/ · travel-vibes/ · destinations/ · insights/ · creators/ · faqs/ · press/
  media/             uploaded images
  admin/index.html   Sveltia CMS
  robots.njk → robots.txt
  sitemap.njk → sitemap.xml
  index.njk          home
```

- Refactor the inline CSS in `base.njk` into a shared stylesheet (or section-scoped partials). Keep the existing design tokens.
- Hubs use Eleventy collections + pagination to auto-list leaves.

### 7.2 Pre/post-launch toggle
- `site.launchMode: "pre" | "post"` (CMS select field).
- Templates branch on it: nav CTA label/href, hero secondary CTA visibility, `/app` lead (badges-first vs email-first), all `cta_band`/`store_badges` blocks.
- Store URLs + early-access endpoint live in `site.json`. Flip = one CMS edit.

### 7.3 Forms (static site → no-backend service)
- Provider: **Web3Forms or Formspree (free tier)** — endpoints in `site.json`.
- Submission tags (3+ distinct intents → distinct email sequences): `early_access`, `app_link`, `contact_traveler`, `contact_creator`, `partner_industry`, `insights_newsletter`.

### 7.4 GEO / AI discoverability (spec §6)
- ✅ Eleventy is statically rendered → satisfies "no JS-gated content" (the one hard AI-crawler requirement).
- **robots.txt** (corrected sitemap host):

```
# WhereTo — AI crawler policy
# Review GPTBot (training) as a deliberate decision — left allowed below.
User-agent: GPTBot
Allow: /

User-agent: OAI-SearchBot
Allow: /

User-agent: ChatGPT-User
Allow: /

User-agent: Google-Extended
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

# Keep partner/admin/account areas out of all crawlers
User-agent: *
Disallow: /admin/
Disallow: /account/
Disallow: /api/

Sitemap: https://wheretotrips.com/sitemap.xml
```

- Auto **sitemap.xml**; per-page `<title>`/meta/canonical/OG via the `meta` partial.
- **Visible** "WhereTo is an iOS/Android app — the website doesn't support booking" statement on every recommendation/booking page (not just metadata).
- Discovery-oriented CTAs only ("see your matches in the app").
- **No** Product/Offer/booking schema (there's no web transaction to describe).
- "Last updated" on Insights; refresh cornerstone Vibes/Destinations quarterly.
- Submit to **Bing Webmaster Tools** (ChatGPT search uses Bing's index) + **Google Search Console**.
- Do NOT pair `Disallow` with page-level `noindex` on the same path.
- **Skip** (per spec §6.5): llms.txt, artificial chunking, schema-stacking, paid brand mentions.

### 7.5 Design system / tokens (keep existing)
- Colors: cream `#F0EBE0`, card `#FDFAF6`, navy `#1C3649`, navyLight `#2A4D65`, rust `#B85C38`
- Fonts: DM Serif Display (headings) + Nunito Sans (body); maxWidth 1080px
- Matches the app's WanderSkin. All tokens stay CMS-editable in `theme.json`.

---

## 8. Build phases & task checklists

### Phase 0 — Foundation  `◐ In progress (build done, hand-off pending)`
- [x] Refactor `index.njk`/`base.njk` → layouts + section partials; extract CSS → `src/assets/styles.css`
- [x] Build `page.njk` that renders a `sections[]` block list (dynamic `{% include %}` by `type`)
- [x] Fix corrupted `nav`/`footerCols` in `site.json`; build primary nav (+ Partner dropdown) & footer
- [x] Add `launchMode` flag + wire CTA/badge branching (header CTA + `cta_band` switch pre/post)
- [x] Localize Pexels images → `src/media` (hero/vibes/together/chat)
- [x] Add `robots.txt` + `sitemap.xml` (vibes-engine excluded from sitemap; served verbatim)
- [x] Stand up Sveltia: `src/admin/index.html` + `config.yml` (collections + 9-type section palette + media)
- [x] Home page converted to section system; build verified green locally (`npm run build`, 0 errors, 0 template leaks)
- [x] Bump `package.json` version → **1.1.0**
- [x] Wire form provider in `site.json` — Web3Forms **live key in place** (`a7729135…`); verified rendered into form HTML
- [x] **Pushed `rebuild/phase-0` → `main`** (fast-forward, 89af2ce) → GitHub Pages deploy triggered (run 28148964130). **Site is live.**
- [~] CMS auth — config now PAT-first (no worker needed for single editor). OAuth `sveltia-cms-auth` Cloudflare Worker is the optional multi-user upgrade (see Q4).

### Phase 1 — Traveler pages  `☑ Built & verified locally`
- [x] Home — rebuilt to full §6.1 (hero, how-it-works steps, vibes, benefit cards, featured-vibes grid, Together, chat, CTA)
- [x] How It Works (`/how-it-works/`) — steps + Smart Recommendations split + "where booking happens"
- [x] Wander Together™ (`/wander-together/`) — problem framing, steps, 6 use-case tiles
- [x] Get the App (`/app/`) — launch-aware install band, "what you can do", QR for desktop, "email me the link" fallback
- [x] Travel Vibes hub + **10 leaf pages** (collection `vibe`, fixed `vibe.njk` template, sorted by `order`)
- [x] Destinations hub + **4 curated-list leaves** (collection `destination`, `destination.njk`) — more lists added as needed
- [x] FAQ (`/faq/`) — accordion with 8 Q&As (recs, booking-in-app, cost, early access, cancellation, group privacy, accuracy, devices)
- [x] Cross-link vibes ↔ destinations (destination leaves link back to a related vibe)
- New infra: `collection_grid` section + `vibe.njk`/`destination.njk` layouts + `vibe`/`destination` collections in `.eleventy.js`
- ⚠ Per-vibe/destination **photography reused from the 4 Phase-0 images** — real per-page curation deferred to Phase 3 (or drop via CMS)

### Phase 2 — Partner / Company / Legal  `☑ Built & verified locally`
- [x] For Creators (`/partners/creators/`) + Creator Directory (`/partners/creators/directory/`, honest pre-launch empty-state)
- [x] For Industry Partners (`/partners/industry/`) — problem, platform, why, 7 partner types, inquiry form
- [x] About (`/about/`) — story, principles, vision (founder names omitted pending Q3)
- [x] Press & Media (`/press/`) — boilerplate, brand assets (logo link), media-inquiry form
- [x] Contact (`/contact/`) — segmented audience cards + traveler support form
- [x] Insights hub (`/insights/`) + **3 posts** (collection `insight`, byline + "Last updated", `insight.njk`)
- [x] Privacy & Terms at `/legal/privacy/` + `/legal/terms/` (website-scoped, link to the app policies at `/privacy/` `/terms/` which stay untouched)
- New infra: `contact_form` section (Web3Forms, configurable intent), `insight.njk` + `legal.njk` layouts, `insight` collection
- ⚠ **Legal copy is a first draft — have counsel review before launch.** ⚠ Founder names omitted (Q3 open).

### Phase 3 — Content + GEO polish  `☐ Not started`
- [ ] Seed real content into all collections
- [ ] Per-page meta/canonical/OG pass + visible app-only statements
- [ ] "By the numbers" citable stat (GEO asset)
- [ ] Submit to Bing Webmaster Tools + Google Search Console
- [ ] Add Chris as repo collaborator; CMS walkthrough

---

## 9. Inputs needed from stakeholder

| Needed by | Input | Status / default |
|---|---|---|
| End of Phase 0 | Cloudflare account (free) + GitHub OAuth App for auth worker | ✅ Plan set: I prep everything; stakeholder does a ~10-min deploy+OAuth handoff at the auth step (see Q4). |
| Phase 0 | Form handler | ✅ **Web3Forms** (free tier) confirmed |
| Phase 1–2 | Founders' names public? (see Q3) | ☐ — default: omit until confirmed |
| At launch | Real App Store + Google Play URLs | ☐ |
| At launch | 2–3 app screenshots for `/app` | ☐ |
| Phase 3 | The "average savings" / proprietary stat | ☐ |

---

## 10. Decisions & Q&A log

> Append new entries; keep history. ✅ answered · ⏳ open.

- **Q1 — CMS approach?** ✅ *Sveltia CMS* (self-hosted). User initially leaned toward Decap/Sveltia; after comparison, chose Sveltia (Decap is neglected/insecure; Pages CMS weaker on section-blocks + third-party-hosted). — 2026-06-24
- **Q2 — Launch state?** ✅ *Build switchable, default pre-launch.* One flag flips the whole site. — 2026-06-24
- **Q3 — Founders' names public on About page?** ⏳ Open. About page built with names **omitted** (company voice); flip when decided.
- **Q4 — Cloudflare account / auth-worker ownership?** ✅ *I handle all prep; stakeholder does the account-gated steps via a hand-off checklist.* **Sequencing decided: the worker is the LAST task of Phase 0**, not first — nothing depends on it and the CMS config is validated locally (Sveltia no-auth local mode) beforehand. Stakeholder's ~10-min part: (1) Cloudflare deploy of `sveltia-cms-auth` → worker URL; (2) create GitHub OAuth App (exact field values supplied) → Client ID + Secret; (3) paste secrets + domain into worker env; (4) send worker URL → I set `base_url`. I cannot create their accounts or read their secrets. — 2026-06-24
- **Q5 — Form provider?** ✅ *Web3Forms* (free tier). — 2026-06-24
- **Q6 — Keep contact email `ccupero@vcinnovationsgroup.com`, or use a wheretotrips.com address?** ⏳ Open.
- **Q7 — Insights at launch: build the engine now, or stub the hub and add posts later?** ⏳ Open (currently scheduled Phase 2/3).

---

## 11. Known issues / tech debt

- ✅ **FIXED (P0)** — `site.json` nav/footerCols corruption (`"[object Object]"`); now proper arrays, 0 leaks in build.
- ✅ **FIXED (P0)** — Pexels images localized into `src/media`.
- ✅ **FIXED (P0)** — inline CSS extracted to `src/assets/styles.css`; only color/font tokens remain templated in `<head>`.
- **Spec uses `whereto.com`** — placeholder; real domain is wheretotrips.com (using real everywhere).
- **`.pages.yml` (old Pages CMS) and `src/_data/copy.json` removed** — superseded by Sveltia config + front-matter sections.
- **Legal pages** still at `/privacy/` `/terms/` (old HTML); move to `/legal/*` in P2.
- **Per-page photography (P1)** reuses the 4 Phase-0 Pexels images across vibe/destination leaves — curate real per-page images in P3 (or via CMS).
- **`/app` QR code** uses an external generator (`api.qrserver.com`) at runtime — fine for now; consider a build-time/static QR before launch.
- ⚖️ **Legal copy is a first draft.** `/legal/privacy` + `/legal/terms` are reasonable starting language but **must be reviewed by counsel before launch** (and reconciled with the app policies at `/privacy/` `/terms/`).
- **Favicon is SVG-only** — modern browsers fine. Add `favicon.ico` (legacy) + `apple-touch-icon.png` 180×180 (iOS home-screen) before launch; needs a rasterizer (online converter or `sharp`/ImageMagick) since none is installed locally.
- **Deploy blocker:** primary nav still links to `/insights/` and the Partner dropdown + footer link to `/partners/*`, `/about`, `/press`, `/contact`, `/legal/*` — all **Phase 2**. Don't push to `main` until those exist (or temporarily trim nav), or the live nav 404s.

---

## 12. Do NOT touch

- **`src/vibes-engine/`** — the internal Vibes Engine tool (passthrough-copied). NOT the public "Travel Vibes" marketing pages. Leave it alone.
- **Branding:** "Wander Together™" and "Travel Vibes™" are intentional — do not rename.
- **DNS / Pages settings gotcha:** switching Pages build_type legacy→workflow clears the custom domain; A-records on `@` → 185.199.108–111.153, CNAME `www` → vinnyfratto.github.io. (See project memory.)

---

## 13. Changelog / progress log

- **2026-12-23**: **Year-end hotel offer page, website 1.89.0.** New page `/hotel-credit/` (`src/hotel-credit.njk`, photos in `src/media/hotel-credit/`): the landing page for the 10% back in credit hotel offer, linked from social posts and ads. Hero with the offer and a days-left line, how it works, hotel photos, the details (in-app bookings only, new and existing accounts, book by Dec 31, 2026, stay in 2027), credit examples, questions, and the full terms. A phone sees only its own store badge; after a partner's link the badges carry the partner the same way `/get-app/` does, and the App Store link is a campaign link (`ct=hotel-credit`). `noindex` and out of the sitemap because the offer ends; from Jan 1, 2027 the page says the offer has ended. Added to the partner link picker (`landing-pages-json.njk`). Terms and word rules live in the app repo: `Content/Social/hotel-credit-promo/PROMO_BRIEF.md`. Checked in headless Chrome at 1440 and 390 wide: no sideways scroll, no broken pictures. The hotel photos are nine real hotels with captions, taken from the hotel data feed the app uses: three frames that each fade through three hotels every 5 seconds (no dots; still for people who turn motion off). **Search and AI pass (same day):** the page is now indexable (no `noindex`, back in collections), so it is in `sitemap.xml`, goes to IndexNow on deploy, and shows up in the partner link picker on its own (the hand-added picker entry is gone). Its ten questions moved to `pageFaq` in the front matter and the page loops over them, so the FAQPage JSON-LD and the visible answers are one list. No Offer schema, per section 7. Footer gains "Hotel Offer: 10% Back" under Get the App so the page has a link from every page. **After Dec 31, 2026:** take the footer link and the How It Works menu link out and set `noindex: true` on the page. **Home page:** a hotel offer section (a `feature_split` with a See the offer button to `/hotel-credit/`) is the first section under the hero and its highlights bar. `feature_split` gains an optional `hideAfter` date (YYYY-MM-DD, also in the CMS config): from that day on the section hides itself, so the offer leaves the home page on Jan 1, 2027 with no deploy. Take the block out of `src/index.md` when convenient. **1.89.1:** the hero gains a third line saying the credit is added to the account automatically after the stay. **1.89.2:** `feature_split` images take an optional `focus` (a CSS object-position such as `right center`, also in the CMS config) for photos whose subject is off center; the home page offer photo uses it so the woman is not cut off. **1.89.3:** the How It Works menu (desktop dropdown and phone menu) gains "Hotel Offer: 10% Back" as its last link, in `site.json` `nav`. A % in a `feature_split` headline is now small and raised (`<sup>`, styled in `styles.css`), so the home page offer reads 10% the same way the offer page does. **1.89.4:** the number is bold too (`<b>10<sup>%</sup></b>`), matching the offer page headline.

- **2026-11-15**: **Partner Program moves to /partners/, website 1.80.0.** The program page (was `/TexasPartners/`) is now `/partners/` (`src/partners-program.njk`), and the after-booking page is `/partners/booked/` (`src/partners-booked.njk`). The old generic creator page at `/partners/` (`src/partners/index.md`) is deleted; the program page replaces it, so every "Learn about the creator program" link lands on the program. `/TexasPartners/` and `/TexasPartners/booked/` stay as real redirect pages (HTTP 200, keep `?query` and `#hash`; list in `src/_data/legacyPartnerRedirects.json`), because ads and Zoho's after-booking redirect still point at them. Other spellings (`/texaspartners/`, `/Partners/`) are caught by `404.njk`. The PDF flyer link is removed from both pages (the files stay up so old shared links work). Still to do outside this repo: point the Zoho after-booking redirect at `https://wheretotrips.com/partners/booked/`, and the admin funnel query (`supabase/functions/admin/index.ts`, `path = '/TexasPartners/'`) needs `/partners/` or Visitors reads 0.
- **2026-11-15**: **Partner page goes nationwide, website 1.79.0.** The Texas pilot is retired and the Partner Program is open to everyone. Nav link "Texas Partners" is now "Partners Program". On `/TexasPartners/`: "Texas" removed from the hero eyebrow, hero lede, the "Who qualifies" cell (now "Launch partners only") and the page title and description; the application intro is the new no-cost, no-exclusivity paragraph; the call section is now "Have questions? Book a short call with Chris, pick a time." with the description paragraph, the three pills and the "Is it a fit / Founding terms / Next steps" list deleted (their CSS too). Left alone on purpose: the URL `/TexasPartners/` and `/TexasPartners/booked/` (Zoho redirect and ad conversions point at them), the email subjects "Texas Partner Pilot", and the PDF flyer.
- **2026-11-07**: **Featured vibe cards, website 1.78.3.** US destinations drop ", USA": "Savannah, Georgia".
- **2026-11-07**: **Featured vibe card eyebrows, website 1.78.2.** The home page Featured Travel Vibes cards now label the place the way a traveler says it ("Savannah, Georgia, USA", "Crete, Greece", "Bonaire, Caribbean") instead of "Georgia · US Southeast". The sub-region tag is gone from the card (still on the detail pages); `.dest-place-sep` and `.dest-place-region` removed.
- **2026-11-07**: **Home hero, website 1.78.1.** Removed the "See how it works" button; the hero now shows only the store badges.
- **2026-11-07**: **Store badges instead of "Get the App" buttons, website 1.78.0.** Any button that led to `/app/` (hero primary or ghost, feature_split CTA, the header and mobile-menu CTA) or to a page's own `#download` band (vibe, destination and featured-vibes heroes) now renders `partials/store-buttons.njk`, so visitors go straight to the App Store or Google Play. The header uses a small size (`badgeSize = "sm"`, 40px); on phones under 520px badges drop to 44px so the pair shares one row. Badges in a button row start at the left. All badges keep the `store-badge` class, so the Google Ads "Store badge click" conversion and the Meta Lead event still fire. Text links ("Get the app" in beta-signup/notify-launch, footer "Download") still go to `/app/`. `ctaLabel` in `travel-vibes/*.md` is no longer shown. Also fixed "WhereTo Tips" to "WhereTo Trips" in the home How it works intro.
- **2026-11-07**: **App screens in How it works and the /app/ hero, website 1.77.0.** `sections/steps.njk` now has a second layout: when a step has an `image`, it renders `.hiw` (styles in `styles.css`): four full phone screens in a row with a dashed path through their middles, then a number badge with the title and the body under each; two per row on tablets; on phones the steps zigzag (phone left on odd steps, right on even). Steps without images (How It Works, Wander Together, Discover/Explore/Direct, etc.) keep the old cards. The home page steps carry `image: /media/app/step-*.webp`, so home and `/app/` show the same section; `/app/` hides the home lede with `hideLede`. The `/app/` hero replaces the single phone with three fanned screens (destinations, home screen, package). Screens come from `D:/_Apps/_Flights/_AppStore Images`, with the status-bar "SOS" painted out, cropped and saved as 560px WebP in `src/media/app/`.
- **2026-11-07**: **Step 2 title, website 1.76.4.** "Pick your vibe" is now "Pick your vibes".
- **2026-11-07**: **Step 3 copy, website 1.76.3.** "Your destinations" body ends with "All within budget."
- **2026-11-07**: **Step 1 copy trim, website 1.76.2.** Dropped "and who's coming": now "Set how much you want to spend and when you can go. WhereTo honors your budget, so you see what fits before you fall in love with a place you can't afford."
- **2026-11-07**: **How it works step 1 copy, website 1.76.1.** Home page `steps` (also shown on `/app/`): "Tell us what you know / Budget, dates, and who's coming." is now "Your trip, your budget / Set how much you want to spend, when you can go, and who's coming. WhereTo honors your budget, so you see what fits before you fall in love with a place you can't afford."
- **2026-11-07**: **"How it works" on the app page, website 1.76.0.** `/app/` (the Google Search landing page) now shows the home page's "How it works" steps between the hero and the no-ads promise. `app.njk` finds the home page in `collections.all`, takes its `steps` section from `index.md` and renders it with `sections/steps.njk`, so editing the steps on the home page updates both pages. Checked locally at desktop and phone width (no sideways scroll).
- **2026-11-06**: **Google Ads tag and store-badge conversion, website 1.74.0.** `base.njk` loads the Google tag AW-18519711196 (the VC Innovations Group Ads account's own Google-only tag; `site.analytics.googleAdsTagId`) behind the same gates as the Meta Pixel: not on /admin*, not in internal browsers, not with GPC or `wt_ad_optout` (and clears `_gcl_*` cookies on opt-out). A `.store-badge` click fires conversion "Store badge click" (Outbound click, count One, value $1; `googleAdsBadgeSendTo`). A Google ad visit's `gclid` and `utm_*` are kept for the session and appended as the Play badge's `referrer`, so an Android install can be credited to the campaign. Tested locally: conversion fires on both badges, Play href gets the referrer, opted-out browser loads no tag.
- **2026-11-05**: **Search Research admin page, website 1.73.0.** New `/admin/search_research/` (admin layout, same `boot()` sign-in and admin check as every admin page; Analytics menu and admin home tile link to it). The repo is public, so the page files are only a shell and renderer: all research text and the 714 Keyword Planner rows load, after sign-in, from the private Supabase Storage bucket `admin-research` (`search-research.json`), readable only through the `admins read admin-research` policy using `public.is_admin()`. The content is built from the app repo (`research_notes/Google Search campaign data/page/`, `node build.mjs`) and uploaded with the linked CLI; nothing research-related is committed here. `?review=1` on localhost reads a gitignored local copy instead (`src/assets/private/`). Noindex, in robots `/admin/` disallow, not in the sitemap.
- **2026-10-30**: **Nav: Partner With Us hidden, website 1.72.1.** `partnerNav` in site.json is empty, so the header and mobile menu leave the dropdown out; add a link back to restore it. /partners/ itself is still published. The "Texas Launch Pilot" nav label is now "Texas Partners".
- **2026-10-30**: **Texas Partners page cut down and reordered, website 1.72.0.** New order: hero, Founding terms, application, booking calendar, what your followers get, email Chris, footer. Removed: the "Founding spots are limited" band, "Start with you", "How it works", "How to get started". The application on this page only (`short` and `companyLabel` on the shared partial, /partners/ unchanged) drops metro, airports and the audience box, labels the company field "Handle" and the button "Join", and adds that there are no costs or fees to partner. The handle is stored in the CRM's Company field.
- **2026-10-27**: **Profile-data generator makes the whole file, website 1.71.3.** `scripts/gen-profile-data.js` now also writes HOTEL_CHAINS (from the app's `src/data/hotelChains.ts`, brand names trimmed), US_STATES and CA_PROVINCES (from `src/data/subdivisions.ts`) with the `subdivisionsFor` / `subdivisionLabel` helpers, and reads BUDGET_FLEX's labels from the app's `ProfileKit.tsx` (the script had stale "Stick to my budget" wording; the live file had been hand-fixed to the app's "None" / "±2%"). Checked: a fresh run gives every export identical to the 1.71.2 file (11 lists deep-equal, both helpers the same over 10 countries); only the header comment changed. It is now safe to run, and the 1.71.2 warning below no longer applies.
- **2026-10-27**: **Base vibes removed from the profile data, website 1.71.2.** The app dropped the profile's "My Vibes" (app 1.0.127), so `BASE_VIBES`/`BASE_VIBE_CAP` are gone from `wt-profile-data.js` (nothing on the site used them) and `scripts/gen-profile-data.js` no longer reads the app's deleted `baseVibes.ts`. Do NOT run that generator as-is: `wt-profile-data.js` also carries HOTEL_CHAINS, US_STATES/CA_PROVINCES and other lists the generator does not produce, so a run would delete them.
- **2026-10-27**: **App Analytics: test builds left out too, website 1.71.1** (admin fn `2f4929d1`, app 1.0.126). The note says our own test builds are left out as well as test accounts. Behind it: events tagged `internal` (Metro dev builds, the `.dev` test app) are dropped; Sign-up ends on "Account created" (Google/Apple sign-ins to an existing account left out from 1.0.126); new Wander Together booking funnel; the walkthrough funnel is gone (the walkthrough was removed from the app).
- **2026-10-27**: **App Analytics: test accounts left out, funnels in people, Discover and Sign-up funnels, website 1.71.0** (admin fn commit `9222167c`, deployed). Both App Analytics tabs (App, Travel Metrics) leave out our own and test accounts (`padm_test_user_ids`, matched by PostHog person); in 30 days that was 10 people, 1,581 of 2,865 app events and 21 of 27 Discover starts. The App tab says how much it left out, and shows a red note if the list cannot be read. Funnels now count people who did the steps in order within a window (one day; seven for booking), with Of previous and Of step 1 columns. New Discover and Sign-up funnels; the booking funnels and the new-account walkthrough keep their steps with plain-English labels.
- **2026-10-27**: **Site Analytics: out-of-date Chrome is a bot, website 1.70.1** (admin fn commit `ea56f970`, deployed). A "Chrome" below version 100 now counts as a crawler: 23 of 123 visitors in 30 days were Chrome 57/89/91 from Shanghai (416px wide, one page each) plus Meta's ad checks from Clonee and Prineville. Page copy for the left-out note and the Traffic quality card says so.
- **2026-10-27**: **Site Analytics: Conversions and page engagement, website 1.70.0** (with `admin` fn commit `e4024d00` in the app repo, deployed). New Conversions section on the WhereToTrips.com tab: cards for store badge clicks, "Book a short call" clicks, calls booked, "Email Chris" clicks and partner applications; a Texas Partners page funnel (visitors, clicked book, booked, emailed, applied, click rate) by ad campaign or channel; and an "Every action" table (people, times, the page it most often happened on). Clicks come from PostHog autocapture (`elements_chain_href`), so they reach back to the start of the data. Top pages gained median time on page, average scroll and share reaching the end (from `$pageleave`). Meta ad sessions now show as Paid Social (their `utm_medium` is the placement, which PostHog classed as Organic Social), and URL-encoded campaign names are decoded.
- **2026-10-27**: **Booking calendar on the Texas Partners page, website 1.69.0.** The standalone `/book-a-call/` page is gone. The Zoho Bookings calendar now sits in a `#book-a-call` section at the bottom of `/TexasPartners/` (after the application, before the email band), and all four "Book a short call" buttons (hero, terms band, step 1, phone sticky bar) scroll to it instead of opening Zoho in a new tab. The frame uses `https://schedule.wheretotrips.com/portal-embed#/wheretotrips` (the plain booking page sends `X-Frame-Options: SAMEORIGIN`; `/portal-embed` does not) and starts loading after the page's `load` event because Zoho takes several seconds to boot. The thanks page moved to `/TexasPartners/booked/` and breaks out of the frame if Zoho's redirect lands inside it, then fires Pixel `Schedule` + PostHog `partner_call_booked` once. `base.njk`: a click on a `#book-a-call` link is one `Lead` (`partner_call`) per page view. Still needed in Zoho: the after-booking redirect to https://wheretotrips.com/TexasPartners/booked/; until it is set, bookings complete inside the frame on Zoho's own confirmation and are not counted.
- **2026-10-26**: **Book-a-call page and booked-call tracking, website 1.68.0.** New `/book-a-call/` (our page around the Zoho Bookings calendar: who, how long, what the call covers, email fallback) and `/book-a-call/thanks/` (the after-booking landing). Both noindex and NOT linked yet. The calendar is a placeholder until Chris sends the Zoho embed: paste the iframe src into `bookingSrc` in `src/book-a-call.njk`; until then the panel links to schedule.wheretotrips.com. The thanks page fires Pixel `Schedule` (`partner_call_booked`) and PostHog `partner_call_booked`, once per session; Zoho needs its after-booking redirect set to https://wheretotrips.com/book-a-call/thanks/. `base.njk`: a click on a `/book-a-call/` link is a `Lead` only, and `data-wt-no-track` links are skipped. To go live, set `schedule` in `TexasPartners.njk` to `/book-a-call/`.
- **2026-10-25**: **Meta Pixel conversion events, website 1.67.2.** One delegated click listener in `base.njk` (inside the Pixel gate, so GPC / opt-out / internal browsers send nothing): store badge click fires `Lead` (content_category `app_store_click`); any `schedule.wheretotrips.com` link fires `Lead` + `Schedule` (`partner_call`); `mailto:Chris@` fires `Lead` + `Contact` (`partner_email`). For the Meta campaign "Texas Pilot - Content Creators", rebuilt as a Leads (website) campaign optimizing for `Lead`.
- **2026-10-24**: **Removed the `Mailing Address: [insert company mailing address]` placeholder line from the Privacy Statement and Terms contact blocks, website 1.65.1.** We operate online only and the LLC's registered address is a home address, so none is published. Contact is by email. Add a virtual mailing address back to both contact blocks (and to marketing emails, which CAN-SPAM requires) when one is obtained.
- **2026-10-23**: **Privacy Statement 8.2 opt-outs built, website 1.65.0.** Footer link "Do Not Sell or Share My Personal Information" goes to the new `/privacy-choices/` page (toggle saved in this browser as `wt_ad_optout`). `base.njk` now skips the Meta Pixel, and clears the `_fbp`/`_fbc` cookies, when the browser sends Global Privacy Control or `wt_ad_optout` is set. PostHog (our own analytics) is unchanged. App side: app 1.0.125 adds More > About > Privacy Choices.
- **2026-10-23**: **Privacy Statement and Terms updated (counsel, Last Updated October 23, 2026), website 1.64.0.** Published counsel's revisions from the Privacy Policy Statement zip: Privacy gains the Meta Pixel / Meta SDK / Android advertising ID disclosures, retitled Section 4 with a Meta Platforms row, new Section 8.2 (Your Privacy Choices, Do Not Sell or Share, GPC), old 8.2 renumbered 8.3, Sections 9 and 10 expanded, and a summary of changes; Terms gains one sentence in the Privacy section. Two mechanical fixes to counsel's text, to confirm with counsel: a garbled table cell ("button clickscrash logs") and the Meta row's opt-out cross-reference (Section 8.1 changed to 8.2). Kept our existing mailto links and straight quotes. Also: `/delete/` points at Section 8.3; the homepage and /app/ "Your information is not for sale" point became "Your information stays yours" (it contradicted the new Section 4). NOT BUILT YET, but promised by Section 8.2: the footer "Do Not Sell or Share My Personal Information" link, GPC handling on the Pixel, and the in-app Settings > Privacy > Privacy Choices screen.
- **2026-10-17**: **Meta Pixel installed.** Dataset "WhereToTrips.com Pixel" (ID `1683896709825850`) created in the VC Innovations Group, LLC business portfolio, connected to the "VC Innovations Group" ad account only. The ID is `site.analytics.metaPixelId` in `site.json`; the snippet is in `layouts/base.njk` right after PostHog and follows the same gates (not on `/admin*`, not in a browser marked internal with `wt_internal`). It sends PageView only. `package.json` 1.61.0 → 1.62.0.
- **2026-10-12**: **Partner portal v1.2: tiers, the 60-day window and traveler guarantees.** The header is the six tabs in the spec's order (Summary, Content performance, Travelers, Bookings, Revenue, Submit content), each a real URL. Assets and Profile are plain links at the right, My submissions sits under Submit content (it lights that tab), and the header Log out button is gone: sign-out is a button on Profile, and the logo leads to My Account. A status strip under the header on every portal page (tier and revenue share, then days left in the 60-day window, or the next guarantee end when nothing is at stake): `describeStatus()` in the new `wt-partner-status.js` is the one place that words it, so the strip and the Summary card cannot disagree; `wt-partner-strip.js` fills it from the `status` action, and Summary (which already holds `status` from `summary`) draws it itself so the call is made once. Summary is one row of three cards (tier, activity window or "Your guarantee", next payout) with one detail panel open at a time and an All tiers panel behind the info icon; tier names, rates and thresholds come from `status.tier.tiers`, never from the page. New `/partner-dashboard/travelers/` (masked ids, guarantee end, status, trips, est. earnings; server-side sort, filter and paging). Content performance gains Est. earnings with its total; Bookings gains a "Not eligible" chip. Admin: the Partner Dashboard gets a Partner program card (tier, window, travelers, tier history, queued notices, and the button that records or removes the Founding Partner flag), and the terms card now says the percentage there is only the estimate stamped at booking time. Container is the site's 1200px `.wrap`, not the spec's 1120px: the nine-column Content performance table needs about 1,150px in Noto Sans. Rules, decisions and the API are in the app repo: `Content/PartnerPortal/02-v1.2-api-contract.md` and `03-v1.2-rules-and-runbook.md`. `package.json` 1.60.2 → 1.61.0.

- **2026-10-12**: **/TexasPartners/ rebuilt from the new flyer (1.60.0).** The page now follows `texas-partner-flyer.pdf` section for section: "Earn 30% on every trip. For as long as you're active.", the three numbers (30% / No end date / 100% vested), a Founding vs Standard table, who we are, what followers get (Vibe Engine example + the four ways in, flyer wording), four how-it-works tiles, three steps, then the application and Chris's email. Hero is the beach vlogger photo from `_Influencer Content`, widened on the left (`src/media/partners/texas-partner-main*.jpg`) so the headline sits on open sky and water. Removed on purpose: the three-year window, the five-step list, the revenue-by-product section, the pull-quote. Added a Book a short call link (schedule.wheretotrips.com) and a flyer download link. The application form and its Zoho subject are unchanged. The flyer itself is served at `/Partners/texas-partner-flyer.pdf` (1.59.1). Nav label still says "Texas Launch Pilot".

- **2026-10-12**: **Asset Library: click a thumbnail to preview.** Partner page: the thumbnail, or a Preview link beside Download, opens a pop-up with the file itself (image full size, video player, audio player, PDF in a frame; a ZIP or Office file shows its picture and says to use Download). The pop-up has the title, description, type and size, and a Download button that is the same download as on the card. Looking records nothing: previews use a separate `preview` action on `partner-library`, and only a download writes a record. Admin page: the thumbnail opens the same view of any asset, drafts included, so an admin sees what partners will see before publishing. `package.json` 1.58.1 → 1.59.0.

- **2026-10-12**: **Asset Library: choose your own thumbnail.** The automatic frame needs the browser to load the video, which a hidden or unfocused tab will not do, and a video the browser cannot decode never loads. Add and Edit now also have an optional Thumbnail image field (any image; the browser shrinks it to a JPEG, 640 pixels on the long side). Works for PDFs too. `package.json` 1.58.0 → 1.58.1.

- **2026-10-12**: **Asset Library: video thumbnails.** A video showed only the word Video. The admin page now takes a frame (half a second to a second in) in the browser when a video is added or replaced, and uploads it as a small JPEG beside the asset (`preview_path`, app repo `partner_library_02.sql`). An existing video with no thumbnail gets a "Make a thumbnail from the stored video" link in its Edit form; if the browser cannot read the stored file, choose the video again under Replace the file. Partners see the same picture on their cards. PDFs still show their label. `package.json` 1.57.0 → 1.58.0.

- **2026-10-12**: **Partner Asset Library, built.** Admin: new page `/admin-partner-assets/` (Partners > Partner Admin > Asset Library): add a file with a title, category and description, publish it, move it back to draft or archive it, replace its file, and see downloads, last 30 days, partners and last downloaded per asset (click the count for who). Downloads by test partners are left out unless Include test data is on. Partner: `/partner-dashboard/assets/` is now the real library (category chips, search, a card per asset with a Download button) instead of the placeholder. Backend is app repo `partner_library_01.sql` (tables `partner_library_assets`, `partner_library_downloads`, private bucket `partner-library`), `partner-admin` assets actions, and a new `partner-library` function for the partner side. `wt-partner-shared.js` gained `portalFn(fn, action, body)`; `portal()` now calls it. `/admin-partner-assets/` is in `crawl.json`. `package.json` 1.56.1 → 1.57.0.

- **2026-10-09**: **Site Analytics follow-up: faster and one wording fix.** The first live load of the new website tab hit a PostHog time-out on "new vs returning" (it looked at every pageview of all time) and took 14 to 17 seconds. In the `admin` function (app repo `5e5788f5`, live as v73) that query now reads only the visitors active in the window, and the four sessions queries (channels, entry pages, exit pages, sources) are one scan; the page asks for 12 queries instead of 15, with the same numbers (checked against the live project). The page now says "1 crawler pageview" and "1 pageview of our own admin pages" when the count is one. `package.json` 1.56.0 → 1.56.1.

- **2026-10-09**: **Site Analytics, WhereToTrips.com tab: it counts people, and shows sessions, channels and audience.** An audit found 55 of 215 "unique visitors" over 30 days were Google Play's listing checks (user agents `PlayStore-Google` and `Google`, mostly loading `/legal/privacy/` and `/`), which the bot filter did not know. Real figure: about 114 people. **What changed:** (1) every number now leaves out crawlers, our own admin pages and `127.0.0.1` dev hosts, and the page says how much was left out. (2) A new engagement row: sessions, bounce rate, average session time, pages per session. (3) "Where visitors come from": sessions by PostHog channel (Direct, Referral, Organic Search, Organic Social, Paid Social, AI, Email) with bounce and time, plus the sites behind each channel. This works without UTM tags, which no link carries yet. (4) "Audience": country, city, device, browser, operating system, and new vs returning. (5) Entry and exit pages come from PostHog's `sessions` table, so each visit counts once, and entry pages show their own bounce rate. All of it is existing data, no new tracking. The numbers come from the `admin` edge function (app repo commit `d5a1babf`, live as v72); the page tolerates an older answer (n/a figures, empty tables). **Verified in headless Chrome:** the new sections against fake data, one section failing while the rest render, an older backend answer, and the unchanged cards and tabs still identical to the combined page they came from (46 views, 20 cards by heading); every new query was also run against the live PostHog project first. `package.json` 1.55.1 → 1.56.0.

- **2026-10-09**: **Analytics pages: a slow earlier answer no longer draws over the view you switched to.** Each load in `wt-analytics-core.js` now takes a number, and an answer that arrives after a newer load has started is dropped. Before, clicking the Search tab while the website tab was still loading showed the website numbers under the Search buttons, and Go live could be overwritten by a background refresh that was already in flight. Verified in headless Chrome with deliberately slow answers: the tab, range and Go live races all fail on the previous code and pass on this one, and the 41-view comparison against the old combined page is still identical. `package.json` 1.55.0 → 1.55.1.

- **2026-10-09**: **Site Analytics and App Analytics are now two pages.** `/analytics/` shows the website only (tabs WhereToTrips.com and Search, which is Google Search Console). The new `/app-analytics/` shows the app only (tabs App and Travel Metrics). Before, all four tabs shared one page. The one script `wt-analytics.js` became three: `wt-analytics-core.js` holds what both pages share (sign-in and the admin check, the 60-second refresh, "Go live", the range buttons, the "View all" pop-up, the small formatters), and `wt-site-analytics.js` and `wt-app-analytics.js` hold what each page's tabs draw. To add a tab, put a button with `data-channel` in the page's `.njk`, write its render function in that page's script and list it in `startAnalyticsPage()`; nothing in the core changes. The Analytics menu in `wt-admin-nav.js` is now Site Analytics, App Analytics, Site Submissions, the Admin dashboard has a tile for each, and `/app-analytics/` is in `crawl.json` (robots and sitemap). The `admin` edge function is unchanged. **Verified in headless Chrome against fake data:** every tab, range button, "View all" pop-up and the live feed (with its columns panel) read as text on the old combined page and on the two new pages, 41 views, identical; a non-admin sees "Access denied"; an unconfigured PostHog or Search Console says so in words; one failed card blanks only itself; a deliberate one-word change to the Site script was caught by the same comparison. **Not changed:** at phone width the analytics tables already ran past the screen edge (the old page measured the same numbers: 69, 44, 193 and 419 pixels on its four tabs). `package.json` 1.54.0 → 1.55.0.

- **2026-10-01** — **American units.** The Vibe Engine no longer carries metric measurements: distances are in miles and feet, areas in acres and square miles, weights in pounds, temperatures in Fahrenheit. The conversion was done in the engine (database and blog files, from the app repo's `scripts/lib/american-units.mjs`), so this site only regenerated what it reads from it: `featuredVibes.json`, `vibePages.json`, the vibes-engine page and the vibes-images page. No site copy of its own carried a metric figure. v1.45.5.

- **2026-10-01** — **American English, the gap audit.** A second, slower pass over everything the sweep had called clean. On this site: `St. Kitts and Nevis`, `St. Lucia` and `St. Vincent and the Grenadines` now carry the period in the profile country list (hand-edited in `wt-profile-data.js`; `scripts/gen-profile-data.js` is stale and regresses the budget labels, hotel chains and states if re-run, so do not re-run it until it is brought up to date). The CRM helper `titleise` is `titleize`. The vibes dashboard labels `Capital Cities & City Getaways` and `Rainbow Mountain & High Color` match the database. `featuredVibes.json`, the vibes-engine page and the vibes-images page were regenerated from the corrected engine (the `-ize` family, `St.`/`Mt.` periods, trip vocabulary, 31 paraphrased source titles). v1.45.4.

- **2026-10-01** — **American English, the code side.** The names the entry below left alone are now renamed, each within this repo only: the profile section key is `travelers` (`SECTION_KEYS`, the hub tile, `data-edit`, and the `/account/profile/?section=travelers` link in `join.njk`), the booking classes are `.bk-traveler-photo` and `.bk-traveler-avatar`, and seven functions and variables (`travelerRow`, `fetchTravelerRoster`, `travelerCard`, `readTravelers`, `addBlankTraveler`, `canceled`). Five visible strings the first pass missed are fixed: "2 travelers" on the booking list and booking detail (it was `plural(n, 'traveller')`), and the "TRAVELERS" stat label. Comments corrected in 16 files. **Unchanged on purpose:** `known_traveller_number` and `tc_acknowledgements` (database columns), and the status value `'cancelled'`. `package.json` 1.45.2 → 1.45.3.

- **2026-10-01** — **American English across the site.** Part of the app-wide sweep (rule and tooling live in the app repo: `AGENTS.md` "American English Only", `scripts/check-american-english.mjs`). Hand-written copy corrected in 16 files: "Trip canceled" on the partner and admin commission views, "Travelers" and "Known Traveler Number" on the booking and profile pages, the account-deletion page, the Nuitée page. `featuredVibes.json`, `vibePages.json` and `engineStats.json` regenerated from the corrected database, so the home cards, the sample vibe pages and How It Works carry the same spelling as the app. Scan it with `node scripts/check-american-english.mjs --root D:/_Apps/WhereToTrips_Website` from the app repo. **Left alone:** class names (`.bk-traveller-photo`), the `?section=travellers` route and `data-edit="travellers"`, which are code values shared with the app. **Not regenerated:** `/DashboardHero/`, `/DestImages/` and `/StockImages/`. Their generators in the app repo are older than the published pages (they still select a `destinations.subregion` column that no longer exists, and drop the gray ladder and the Select-to-Delete control), so a rebuild would have broken them. Their embedded snapshots keep old spellings in lookup keys only. `/vibes-engine/` and `/vibesimages/` took the new data line and kept their current CSS. `package.json` 1.45.1 → 1.45.2.

- **2026-09-27** — **"US departures only" stated site-wide, and our own visits filtered out of analytics.** PostHog showed ChatGPT as the largest identifiable referrer (24 visitors since 23 Jul, ahead of Google's 19), but **23 of the 24 were outside the US**, where the app cannot plan a trip. The site never said so. New `site.market` in `site.json` (country code, name, one-sentence statement) now feeds: the `app-disclaimer` under every CTA band ("WhereTo plans trips that depart from US airports, to destinations worldwide."), the site-wide and home meta descriptions, the `/app/` description, a new FAQ entry ("Where can I use WhereTo?", territories included), and the structured data (`Organization.areaServed`, `MobileApplication.countriesSupported`). The hero copy is untouched. **Internal traffic:** a browser is marked internal in `localStorage` (`wt_internal`) when an admin reaches `/admin-dashboard/` or their profile, or by opening any page with **`?wt_internal=1`** (for a phone that never signs in; `?wt_internal=0` clears it). `base.njk` opts a marked browser out of PostHog before the first pageview. Verified in Chrome over CDP: unmarked sends to `/e/`, marked sends nothing, clearing restores it. **Gotcha:** PostHog drops headless-Chrome traffic as a bot, so a headless test shows zero events either way unless the user agent is overridden. Past visits are not removed. `package.json` 1.42.0 → 1.43.0.

- **2026-09-27** — **Vibe Engine pages, three samples in PREVIEW (step 2 of the SEO plan).** New `scripts/gen-vibe-pages.js` writes committed snapshot `src/_data/vibePages.json` (same rule as `gen-featured-vibes.js`; run by hand, commit the JSON) and `src/vibe-pages/` renders three page types: a **hub** per canonical vibe (`/vibes/snorkeling/`: top 15 of 99 places worldwide, 14 regions), a **sub-region guide** (`/vibes/snorkeling/caribbean/`: the researched blog, all 29 ranked places with gateway airports, 7 sources, all curl-checked 200) and a **destination** (`/destinations/lisbon-portugal/`: intro, all 34 vibes, gallery). Each opens with an **answer-first paragraph** and ends with a **generated FAQ**, both assembled from ranking rows, never free-written. JSON-LD per type: CollectionPage+FAQPage+ItemList, Article with the sources as `citation`, TouristDestination. Only final score, tier, note and months are published; the six sub-scores and weights stay private. **Hubs are the 147 canonical vibes (`vibe_canonical_map`), not the 692 engine keys:** `reef_snorkeling` alone is Caribbean-only. **While `PREVIEW` is true in the generator every page is noindex and out of the sitemap** (JSON-LD still prints via `ldPreview` so it can be checked). Links print only where the target page is in the build. `package.json` 1.41.0 → 1.42.0. **Before scaling:** (1) many ranking-row `destination` values name an experience, not a place ("Sea lion & turtle snorkeling (La Loberia, Champion), Galapagos"), and they become headings and quoted answers, so they want a display-name pass; (2) the featured-vibe Bonaire page embeds the same Caribbean snorkeling blog as the new guide, so one should link to the other rather than both carry it once these are indexed.

- **2026-09-27** — **SEO + AI-search technical pass (step 1 of the SEO plan).** **JSON-LD on every indexable page** (new `lib/seo.js`, registered as the `jsonLd` filter, printed by `partials/meta.njk`): one Organization (`#organization`, name **"WhereTo Trips"**, alternateName "WhereTo", legalName VC Innovations Group LLC, logo, Facebook `sameAs`, Help Center contactPoint) and one WebSite everywhere, plus per page a WebPage/CollectionPage, BreadcrumbList, **FAQPage** built straight from any `faq_accordion` section, **Article** on insights and featured vibes (featured vibes also name a `TouristDestination`), **ItemList** of the destinations on Travel Vibe and Destination list pages, and **MobileApplication** on `/app/` (store URLs join `downloadUrl` once they stop being `#`). Still no Product/Offer, per spec §6. **Social preview image** on every page (`og:image` 1200x630 via weserv, `twitter:image`): page `ogImage` → featured-vibe photo → `heroImage` → new `site.ogImage`. **Titles/descriptions:** the 17 collection pages were all shipping the site-wide description; each collection now computes `autoDescription` from its own fields (`*.11tydata.js`), Travel Vibes gain a `seoTitle` ("Adventure" → "Best Adventure Travel Destinations and Budgets"), any title without "WhereTo" gets " | WhereTo Trips", and the CMS has optional Search title / Search description fields on all three collections. Home title → "WhereTo Trips: Find Where to Go by Budget and Vibe". Fixed the double-escaped `&amp;amp;` in featured-vibe titles (computed strings were escaped twice). `/faq/` had no H1: `faq_accordion` gains `asH1`. **robots.txt bug fixed:** each AI bot had its own `Allow: /` group, and a crawler obeys only its own group, so GPTBot, ClaudeBot etc. were exempt from every Disallow. Now one shared group, 16 named AI crawlers plus `*`. The Disallow list moved to **`src/_data/crawl.json`**, shared with the sitemap so the two cannot disagree again. **sitemap.xml:** drops noindex pages, redirect stubs and internal tools (`/StockImages/`, `/VibeTaxonomy/`, `/delete/`, old `/privacy/` `/terms/`), 54 → 49 URLs, and every URL gets **`<lastmod>` from its last git commit** (deploy now checks out with `fetch-depth: 0`). **IndexNow:** key file at `/<crawl.indexNowKey>.txt`; `scripts/indexnow.js` diffs the built sitemap against the live one before deploy and a new `indexnow` job submits only new or changed URLs after deploy (never fails the build). Bing reads it, and Bing is what ChatGPT search uses. `/promo/` now noindex. `package.json` 1.40.11 → 1.41.0. **Still on the owner:** verify the site in Google Search Console (Domain property, DNS TXT in Squarespace) and Bing Webmaster Tools (import from GSC), and submit `sitemap.xml` in both.

- **2026-09-20** — **Copy edit pass over everything written today.** Swept eight pages plus the three generators. **American English:** "queue through" → "line up for" (Chiang Mai's card hook, in `gen-featured-vibes.js`), "snorkeller" → "snorkeler", "travellers" → "travelers". **AI tropes: none found** — no "delve", "tapestry", "seamless", "isn't just X it's Y", "whether you're", none of it; and **no em-dashes in body prose** on any of the eight (the only ones on the site are `<title>` separators, which are the existing convention). The real problem was different: the new copy avoided contractions almost everywhere, which reads stiff and is its own kind of tell, and the house voice uses them. Introduced where they help the rhythm, not mechanically. Trimmed roughly 10% off the longer sections — mostly the Naples lede, the 690-to-147 explanation and the four gates. **Caught during the sweep:** the Travel Vibes stat note still said "the shelves those vibes sit on", which is the internal word we stopped using publicly. `package.json` 1.33.0 → 1.33.1.

- **2026-09-20** — **`/travel-vibes/` and `/destinations/` rewritten.** Both now argue their case with live engine data instead of stock copy. `engine_stats` gains a **`set`** picker so each page prints its own four numbers: Vibes shows 12,000+ matches / 690+ styles scored / **147 you pick from** / 24 collections, and Destinations shows 1,000+ bookable / **155 countries** / 1,100+ gateways / 8,000+ places scored around them (new `distinctCount` helper, since PostgREST has no COUNT DISTINCT). **Travel Vibes** explains the six scoring measures in order of weight and, plainly, why 690 styles collapse to 147: nobody scrolls 690 of anything, so near-twins merge and the short list still points at the long one. Photos are shelf images and the page closes on all 24 collections. **Destinations** covers the four gates a place must clear (measured hotel inventory, real US passenger traffic rather than nearest-runway distance, current State Dept advisories, and whether it is actually good at anything) and then a new **`gateway_example`** section opens one airport up: **NAP → 27 places, 35 vibes, 45 scored rows**, listing Pompeii & Herculaneum, the Amalfi Coast, Capri, Vesuvius, Ischia and Paestum with their real scores. Those are live rows, not an illustration. `package.json` 1.32.0 → 1.33.0. **Caught during the rewrite:** dropping the old hub's `collection_grid` orphaned the four curated destination lists — only the sitemap still pointed at them. A "Curated lists" grid is back on `/destinations/` to keep them linked.

- **2026-09-20** — **The four workflow pages rewritten off today's copy, with shelf photography.** `/whereto/discover/`, `/whereto/explore/`, `/whereto/direct/` and `/wander/together/` are each now hero → the actual steps of that workflow → one honest "what you get" split (Direct skips it; its workflow is three steps and the page should be three steps) → CTA. **No `/media/` stock left on any of them** — every photo is a `vibe_shelves` image, and Discover's hero cycles the ten categories, which is literally what its first screen asks you to do. `feature_split` and the plain `hero` `<img>` now run through `thumb()`/`thumbSet()` too, so putting remote photos in them could not reintroduce the oversized-image problem; local `/media/` paths pass through untouched so every other page is unaffected. `package.json` 1.31.0 → 1.32.0. **Open question for the owner:** `/whereto/direct/` exists and is linked from `/whereto/` and `/how-it-works/`, but is NOT in the nav dropdown (which lists only Discover and Explore). Either add Direct and Wander Together to that dropdown so the nav matches the "four ways in" story, or drop the page and its two links.

- **2026-09-20** — **srcset on every cycling surface.** Phones were downloading the desktop sizes for tiles they render at ~160px. New **`thumbSet(widths)`** filter beside `thumb()`, plus a `sizes` attribute on each surface (without `sizes` the browser assumes 100vw and picks the largest anyway). Deferred frames carry **`data-srcset`** alongside `data-src`, and `hydrate()` sets srcset FIRST — setting `src` alone starts a fetch of the fallback that the responsive candidate then overrides. Measured at 375px/dpr2: hero 1100w → **480w**, tiles 560w → **360w**. `package.json` 1.30.1 → 1.31.0.

- **2026-09-20** — **The How It Works hero photo was invisible on every phone.** `.hero-grid` carries `align-items: center`, and at ≤960px it becomes a flex **column**, so its children shrink-to-fit rather than stretching. A plain `<img>` survives that on its intrinsic width, which is why every other hero on the site is fine. The cycling hero is a `<span>` whose only children are absolutely positioned, so it has **no intrinsic width at all** and resolved to **0px wide** — perfect on desktop, blank on mobile. Added a `hero-media-cycle` modifier with `align-self: stretch`. Measured at 375px: 0×260 → 339×260. `package.json` 1.30.0 → 1.30.1. **Lesson:** swapping an `<img>` for a wrapper element removes intrinsic sizing, and any shrink-to-fit ancestor then collapses it. Check every breakpoint after that kind of swap, not just the one you are looking at.

- **2026-09-20** — **The real reason the images looked broken: the site was serving full-size originals into thumbnails.** The category and collection banners are 1600-1800px and the destination stock shots larger again; `/how-it-works/` was pulling ~100 of them into 230px boxes, so tiles sat white for ten seconds or more. Added a **`thumb(width, quality)`** Eleventy filter using **weserv** (never Supabase's own transform endpoint — the same rule the app follows in `src/utils/imageSource.ts`), and every cycling surface now requests at roughly 2x its display size: hero 1100, mode and collection tiles 560, destination cards and the gallery 760. A category banner drops from 243 KB to 128 KB at 1100, and far more than that at 560. Non-http values (local `/media/` paths) pass through untouched. `package.json` 1.29.3 → 1.30.0.

- **2026-09-20** — **Third and last part of the image fix: the crossfade blinked white.** Both frames were transitioning opacity at once (outgoing 1→0 while incoming 0→1), so at the midpoint each sat at 0.5, the stack composited to half-transparent, and the tile's gray placeholder showed through. One visible blink per swap, on 29 cycling boxes, which is indistinguishable from an image failing to load. The new frame now fades in **on top** (incrementing z-index) and the outgoing one is only switched off once the incoming is fully opaque. `package.json` 1.29.2 → 1.29.3.

- **2026-09-20** — **Second half of the image fix: the FIRST frame was lazy too.** The `data-src` change fixed the deferred frames, but every tile's first frame — the one that IS the content — still shipped `loading="lazy"`, so on a real browser you scrolled to a tile and got a white box for a beat before the photo arrived. Verified in actual Chrome (the desktop Browser pane never paints, never fires IntersectionObserver and never decodes images, so it cannot catch this class of bug at all — do not trust it for anything visual). First frames are now `eager` across the cycling surfaces; only the genuinely deferred frames stay out of the initial load, via `data-src`. The featured-vibe photo gallery stays fully lazy, since it is decoration far down a long page. Also: `.stat-num` was breaking "2.8 million+" after "2.8" in a quarter-width column, so it reads as two numbers — resized and set `nowrap`. `package.json` 1.29.1 → 1.29.2.

- **2026-09-20** — **Fixed the cycling photos: nothing past frame one was ever loading.** Every stacked frame shipped as `loading="lazy"`, and a lazy image sitting at `opacity: 0` underneath an opaque sibling is never "needed", so the browser never fetched it, so `complete` stayed false, so `next()` skipped it — permanently. Every cycling surface on the site was stuck on its first photo: the featured vibe cards, the four mode tiles, the 24 collections, the detail-page heroes and the new category hero. Now only the first frame carries `src`; the rest carry **`data-src`** and are hydrated by `wt-vibe-cards.js`. **Hydration runs off the stagger TIMER, not the IntersectionObserver** — an observer that never fires (backgrounded tab, throttling; the desktop Browser pane does exactly this) would reintroduce the same bug, so the observer is now a pure pause-when-offscreen optimization and is allowed to never fire. Also removed the "Browse the vibes" ghost button from the How It Works hero. `package.json` 1.29.0 → 1.29.1.

- **2026-09-20** — **"Shelves" is now "collections" on the public site, and the How It Works hero cycles the ten categories.** `hero.njk` gains an `imageCycle: "categories"` mode that stacks `vibe_categories.image_1` for all ten and crossfades them through `wt-vibe-cards.js`, instead of a single still. The section type `shelf_mosaic` → **`vibe_collections`**, its CSS classes `.shelf-*` → `.collection-*`, and the copy, CMS label and stat note follow. **Why not "vibe groups":** "group" already means a group of travelers in Wander Together, and that word has to keep meaning one thing. "Shelf" stays the internal word everywhere it already is — `vibe_shelves` in Supabase, `shelves` in the Vibes Engine content tree, and the three internal image tools — so nothing in the app or the engine is renamed. `package.json` 1.28.1 → 1.29.0.

- **2026-09-20** — **Early Access removed entirely, not just relabelled.** The CTA rename left the phrase in the FAQ, the admin dashboard tile, the submissions page description and two JS headers; all gone. The FAQ's "Is WhereTo available now?" answer was also shipping an internal **"PRODUCTION NOTE: update per current launch stage..."** straight to the public, now a real answer (pre-launch, October 2026, Notify Me at Launch). **/how-it-works/** hero photo is now a **shelf image** (`vibe_shelves.mountains_scenic_landscapes.image_1`) instead of the laptop stock shot — the shelf images are 1800x580 banners and this one crops well to the hero's tall box. **"Researched by hand" / "written by hand" is out of all copy**, both in the page body and in the stat note the generator writes. `package.json` 1.28.0 → 1.28.1. **Still open:** `/about/` ships its own public "PRODUCTION NOTE" about founder narrative — left alone because replacing it means inventing founder history, not editing copy.

- **2026-09-20** — **/how-it-works/ rebuilt, home page trimmed, Early Access retired.** The orphan `src/_includes/base.njk` (402 dead lines from the layouts/ refactor) is deleted. **How It Works** is now a real page: hero, the `app_modes` **Four ways in** block with the full workflow descriptors, a new **`engine_stats`** section, a `steps` block on what the engine weighs, and a new **`shelf_mosaic`** showing all **24 vibe shelves with the same photos the app's picker uses** (`vibe_shelves.image_1..3`, three per shelf, cycled and staggered). Its old page described "Six modules" including the removed Chat and called the engine an "AI Discovery Engine" in its meta description, which breaks the house rule — both gone. **Every stat is counted, never typed**: `scripts/gen-engine-stats.js` writes `src/_data/engineStats.json` with `display` (rounded **down**, always with a "+") beside `exact`, so the rounding can be checked. Today: **12,000+** scored vibe matches (12,936), **1,000+** destinations (1,025), **2.8 million+** words across 2,363 guides (2,801,773), **690+** travel styles (692) grouped into 147 across 24 shelves. **Home page:** "See it in action" (`video_banner`), the reviews (`testimonial`) and "From the blog" (`collection_grid`) are all removed; neither of the first two is used anywhere on the site any more, though their partials and CMS entries are kept for launch. **Site-wide:** "Join Early Access" is gone — `cta_band`'s default label is now "Notify me on launch", its Web3Forms subject and `intent` move from `early_access` to **`notify_launch`** so those submissions land with the dedicated page's rather than in a second list, and the footer and FAQ copy follow. `package.json` 1.27.1 → 1.28.0.

- **2026-09-20** — **WhereTo: Chat cleared out of the site.** The feature was removed from the app on purpose and the website still had a live leaf page for it. Deleted `src/whereto/chat.md` and the now-unused `sections/chat.njk`, its CSS block, and its CMS palette entry. The two module pickers that linked to it were fixed rather than just shortened: `/whereto/` still says "Four ways" so **Wander Together** takes the fourth tile (matching the home page's new "Four ways in"), and `/how-it-works/` goes **"Six modules" → "Five modules"**. `/media/chat.jpg` stays — it is a generic hero photo on seven unrelated pages, not the feature. Also reworded the no-ads section's lede, fourth point and closing line. `package.json` 1.27.0 → 1.27.1. **Still open:** `src/_includes/base.njk` (402 lines) is an orphan from the layouts/ refactor — nothing references it, and it carries its own stale copy of the chat CSS.

- **2026-09-20** — **"Conversational Search" replaced with "No ads."** The old `chat` section was also selling a feature that was removed on purpose (see the app's Removed Chat note), so it was advertising something nobody can use. New `no_ads` section (`src/_includes/sections/no_ads.njk`): no ad slot exists, what you tell us is not sold, nobody buys their way up the results, and an honest fourth point that we DO collect device and usage data for diagnostics. **Every claim is pinned to the signed Privacy Statement** — "does not sell personal information" and "we do not share ... for their own independent marketing purposes" are Section 4 verbatim; the diagnostics point is Section 2's device-and-usage row. The partial and the CMS field both carry a warning not to add a claim the policy does not already make, because this is the one section on the site where marketing copy can create legal exposure. No boxes around the points (house default). `package.json` 1.26.1 → 1.27.0. **Still open:** `src/whereto/chat.md` and the `chat` section partial are still in the repo and still in the nav data; the removed feature has a live leaf page.

- **2026-09-20** — **"Wander Family Teaser" replaced with "Four ways in."** The old `feature_split` sold Wander Together on its own next to one stock group photo, which left the other three ways to use the app unmentioned on the home page. New `app_modes` section (`src/_includes/sections/app_modes.njk`): the intro copy on the left, and on the right a **2x2 of the app's own dashboard tiles** — a port of `app/index.tsx`'s `PhotoTile` down to the 20px-radius white card, the photo at ~62% of the tile, the short azure rule, the amber double-arrow, and the title with its **last word in azure bold italic**. Each tile cycles the SAME `Dashboard_Images-*` photos the phone rotates (Discover / BudgetVibes for Explore / Direct / WanderTogether), crossfading through `wt-vibe-cards.js` with a per-tile stagger, and links to that mode's existing leaf page. Under the split, the four longer explanations. Photos come from a committed `src/_data/appModes.json` written by `node scripts/gen-app-modes.js` — same committed-snapshot rule as `gen-featured-vibes.js`. The tile blurb is clamped to three lines exactly as the app caps it, which also keeps the photo at its 60/40 share; the full text sits right below. `app_modes` registered in the CMS palette (copy editable, tiles generated). `package.json` 1.26.0 → 1.26.1. **Gotcha for next time:** `index.md` front matter is YAML, so a lede containing `": "` has to be quoted or the whole build dies on "bad indentation of a mapping entry".

- **2026-09-20** — Dropped "The Vibe Engine sends you here." from the featured-vibe detail hero. The line now reads just "Most people book &lt;obvious place&gt;." `package.json` 1.24.1 → 1.24.2.

- **2026-09-20** — **Bonaire replaces Oaxaca.** The swap has to be like for like and Oaxaca-against-Cancún was not: one is a beach week, the other is craft villages in the hills, and nobody choosing between them is choosing between them. **Bonaire against Aruba** is a real pair — same ABC chain, same dry sun, same hurricane-belt exemption, same flight corridor, a beach trip either way — and Bonaire's Reef Snorkeling is the S-tier top of the Caribbean pass at 90 (shore-entry marine park, 11 ranked vibes). Also: `placeLabel` is now nulled when it would repeat the destination's own name, so an island that is its own country doesn't print "Bonaire · Bonaire"; the card, hero, title and meta description all handle it being absent. `package.json` 1.24.0 → 1.24.1.

- **2026-09-20** — **Crete did not need a scoring pass; the generator was reading the wrong column.** `gen-featured-vibes.js` counted a destination's vibes through `vibe_destination_rankings.dest_id`, which reported two rows for Heraklion and got Crete dropped from the six. `dest_id` is the **editorial** link — "this row names a place we sell individually" — and it is null for **8,338 of the 12,936** ranking rows *by design* (see `supabase/migrations/20260828_vibe_vocabulary_part3.sql`, which spells this out): the rankings are a corpus of places you reach from a gateway, not a list of gateways, so rows like "The Diktean cave" and "Cretan raki & tsikoudia" are correctly unlinked. The app matches on **`iata`** (`src/lib/vibeRankings.ts`) and the generator does now too, deduped to one row per vibe. Every count jumped: Heraklion 2 → **19**, Quebec City 8 → 25, Savannah 12 → 23, Oaxaca 7 → 16, Chiang Mai 9 → 12, San Sebastián 7 → 9. **Crete is back in the six** (Thessaloniki out), carded as "Crete" while the gateway stays Heraklion/HER — the fact strip shows both. The vibe list is retitled "Every vibe &lt;place&gt; **reaches**" and prints each row's own place name, so "The Heraklion Archaeological Museum" is not misattributed to the gateway. Also dropped the "Researched by hand · last updated" byline. `package.json` 1.23.1 → 1.24.0. **Nothing in the Vibe Engine was changed** — no ranking rows written, so no `sync:masters` owed.

- **2026-09-20** — Featured vibe card pass 3. **Picks re-cut for engine depth**: the Explore page's "every vibe this place matches" list is the proof the engine is real, and Heraklion holds exactly **two** ranking rows (a genuine coverage gap in the engine, not a rendering bug — it is the only Cretan gateway scored at all). Thessaloniki takes the Greek slot (nine vibes, same "not the postcard island" story, and the Vergina gold really is there rather than in Athens); **Savannah, Georgia** replaces Kanazawa (four vibes) as the required US pick. The generator now **refuses** any pick under `MIN_VIBES = 6`. Cards carry a country + sub-region line, and a US card prints its **state**, never "United States" — the engine has no state column (`admin_area` reads "United States" for nearly every US row), so `PICKS[].state` is a hand-checked per-pick value; the line collapses to one term when they'd repeat (Oaxaca's sub-region is "Mexico"). Detail page: every section heading is centered while its prose stays left on a 760px measure (the intro was centered like a pull-quote), and the guide is now titled for the **sub-region** it actually covers — "The vibe guide for the Mediterranean" / "The Mediterranean at its best", with the blog's own title demoted to the lede. Article handling for `Mediterranean` and the `US *` sub-regions. `package.json` 1.23.0 → 1.23.1.

- **2026-09-20** — Featured vibe card pass 2: dropped the dashed azure gateway roundel from the photo's top-right corner, collapsed the two-button stack down to a single **Discover &lt;City&gt;** CTA that is the site's own `.btn .btn-primary` (no card-local button variant, so its hover is the page's hover), and fixed the detail page's "Best window" — it was `truncate(4)` on full month names, printing `Janu · Marc`, now a real three-letter table (`Nov · Dec · Jan · Feb`). `package.json` 1.22.0 → 1.22.1.

- **2026-09-20** — **Featured Travel Vibes rebuilt off the real Vibe Engine.** The home-page section was a `collection_grid` over the ten generic `/travel-vibes/` marketing leaves, all sharing one stock `hero.jpg` — nothing behind it. It is now a new `vibe_cards` section (`src/_includes/sections/vibe_cards.njk`) rendering a web port of the app's **Destination Result card**: 240px photo, white "Vibe Score" stamp top-left, dashed azure gateway roundel top-right, flat-azure drop-cap name banner, amber-ruled reason line, azure-over-amber button stack (`.dest-*` CSS in `styles.css`). Six picks, each a top-tier vibe matched to the destination nobody names first — Oaxaca (not Cancún), San Sebastián (not Paris), Crete/Heraklion (not Santorini), Quebec City (not Montreal), Kanazawa (not Kyoto), Chiang Mai (not Bangkok). Every card cycles that destination's **own** stock photos (crossfade, staggered per card, no dots) and links to a new `/featured-vibes/<slug>/` page carrying the full sub-region vibe blog, the engine's note, every other vibe that destination ranks for, and the photo gallery with credits (`src/featured-vibes.njk`). Data comes from a committed `src/_data/featuredVibes.json` generated by `node scripts/gen-featured-vibes.js` (Supabase REST, anon key) — deliberately **not** a build-time fetch, so a deploy can't fail or silently change the home page on a network blip or a re-ranking pass. Re-run the script and commit the JSON when the picks or the engine change. The card's Vibe Score is a fixed 91–97 marketing number (`displayScore`); the engine's raw score rides along as `engineScore` and is what the detail page's "every vibe" list shows. `vibe_cards` registered in the CMS section palette. `package.json` 1.21.0 → 1.22.0. Build green (86 files, all six pages in sitemap.xml via `addAllPagesToCollections`).

- **2026-06-27** — **Affiliate infra Step 2: web accounts + referral attribution.** Added real Supabase-backed user accounts to the site (same user base as the app): `/account/signup`, `/account/login`, `/account/reset` (request + set-new from recovery link), `/account/profile` (gated; app↔web parity incl. `flight_prefs`), `/account/` router. Supabase client config in `src/_data/supabase.json` (PUBLIC anon key only — RLS-gated; **never** add the service-role key) injected via `base.njk` → `window.WT_SUPABASE`; logic in `src/assets/js/wt-auth.js` (supabase-js from esm.sh) + `src/assets/account.css` + `layouts/account.njk`. Affiliate-link capture `/affiliate/<code>`: served via the **404.html catch-all** (`src/404.njk`) + `/affiliate/` index (`src/affiliate.njk`) + `src/assets/js/wt-affiliate.js` → sets 60-day `wt_ref` cookie + calls the `track-click` edge fn → redirects to signup. Account pages excluded from sitemap + already `Disallow`-ed in robots; **not** linked in public nav yet (pre-launch). `package.json` 1.1.0 → 1.2.0. Build green (45 files). Backend pieces (in the app repo): `track-click` edge fn + `affiliate_attribution_trigger.sql`. Full design: `D:\_Apps\_Flights\Wander_App\Affiliate_Infrastructure.md`.

- **2026-06-24** — Reviewed spec docx; audited current repo; locked D1–D6; chose Sveltia after CMS deep-dive. Created this tracker. Status: planning complete, ready for Phase 0. No site code changed yet.
- **2026-06-24** — Resolved Q4 (auth worker = last task of Phase 0, stakeholder hand-off; I prep all) + Q5 (Web3Forms). Ready to commit tracker and begin Phase 0.
- **2026-06-24** — Web3Forms live access key added to `site.json` (form "WhereToTrips", domain wheretotrips.com); one key serves all forms, differentiated by hidden `intent`. Build re-verified.
- **2026-06-25** — Mobile hero reorder (≤960px): was image-on-top (`order:-1`); now **eyebrow → h1 → image → lede → buttons** via `display:contents` on `.hero-copy` + flex `order`. Desktop two-column + image badge unchanged. Applied to hero section + vibe/destination leaf heroes.
- **2026-06-25** — Mobile fix: added a **hamburger menu** (≤720px). The desktop nav was hidden with no replacement; now a toggle opens a full-width panel with the primary nav + partner links + launch-aware CTA (animated to an X, closes on tap). `header.njk` + `styles.css` + `base.njk` script. Deployed.
- **2026-06-25** — CMS verified working end-to-end: PAT ("Sign In with Token") login OK; user confirmed all collections show in `/admin`. Fixed broken sidebar icons (invalid names rendered as raw text → valid Material Symbols: `description / explore / place / article / gavel / settings`). **Paused for the night — site live, CMS functional.**
- **2026-06-25** — **CMS config caught up to the full site.** The Phase-0 scaffold only registered Home; expanded `config.yml` to 14 editable pages (shared anchored section palette incl. `collection_grid` + `contact_form`) + Travel Vibes / Destinations / Insights folder collections (add-remove) + Legal + Settings. Validated YAML via js-yaml. Deployed (f326157). Editors now see the whole site at `/admin`, not just Home.
- **2026-06-25** — **WENT LIVE.** Synced lockfile to 1.1.0, set CMS auth to PAT-first, fast-forwarded `main` → `89af2ce`, pushed → GitHub Pages deploy (run 28148964130). The full Phases 0–2 site replaces the old single-page site at wheretotrips.com. App policies at `/privacy/` `/terms/` and `/vibes-engine/` preserved.
- **2026-06-25** — **Phase 2 built on `rebuild/phase-0`.** Added For Creators, Creator Directory (empty-state), For Industry, About, Press, Contact, Insights hub + 3 posts, and `/legal/privacy` + `/legal/terms` (website-scoped, linking to the untouched app policies at `/privacy/` `/terms/`). New infra: `contact_form` section, `insight.njk` + `legal.njk` layouts, `insight` collection. Fixed a build break (reserved `date` field → renamed to `published`). Build green: **38 HTML pages, 0 leaks, and a full internal-link crawl found 0 broken links** → site is nav-coherent and deployable. Legal copy is a draft pending counsel.
- **2026-06-25** — Brand: added `src/favicon.svg` (white globe icon on navy #1F3A4D, from `WhereTo_Logo.svg`), wired `<link rel=icon>` + `theme-color`; replaced header/footer "W" monogram with the full `whereto-logo.svg` wordmark. No local rasterizer (Win `convert` ≠ ImageMagick) → SVG-only favicon; PNG/ICO + apple-touch are a pre-launch follow-up.
- **2026-06-24** — **Phase 1 built on `rebuild/phase-0`.** Added Home (full §6.1), How It Works, Wander Together, Get the App (QR + email fallback), Travel Vibes hub + 10 leaves, Destinations hub + 4 lists, FAQ. New infra: `collection_grid` section, `vibe.njk`/`destination.njk` layouts, `vibe`/`destination` Eleventy collections (sorted by `order`). Build green: **26 outputs / 24 HTML pages, 0 template leaks**; hubs + home pull collections correctly. Photography reused from 4 P0 images (curation = P3). Still local — not pushed.
- **2026-06-24** — **Phase 0 built on branch `rebuild/phase-0`.** New architecture: `layouts/base.njk` + `layouts/page.njk` (section renderer) + `partials/` (header w/ partner dropdown, footer, meta, store-buttons, app-disclaimer) + `sections/` (hero, feature_split, chat, cta_band, tile_grid, steps, rich_text, email_capture, faq_accordion). CSS extracted → `assets/styles.css`. `site.json` rebuilt (nav/footer/launchMode/store/forms). Home migrated to `index.md` front-matter sections. Added `robots.txt` + `sitemap.xml`. Sveltia CMS scaffolded (`admin/index.html` + `config.yml`). Removed `index.njk`, `.pages.yml`, `copy.json`. `package.json` → 1.1.0. `npm run build` green: 0 errors, 0 template leaks, 0 `[object Object]`. Not pushed — `main` untouched, nothing deployed.

---

## 14. Reference

- **Spec:** `C:\Users\vfrat\Downloads\WhereTo_Sitemap_Content_Architecture.docx`
- **Sveltia:** https://github.com/sveltia/sveltia-cms · auth worker https://github.com/sveltia/sveltia-cms-auth · docs https://sveltiacms.app
- **Eleventy:** https://www.11ty.dev
- **Versioning rule:** bump `package.json` version on every site change (website schema; the app's versionCode rule is separate).
- **Deploy:** push to `main` → `.github/workflows/deploy.yml` → GitHub Pages. Pages build_type = **workflow** (not branch).
