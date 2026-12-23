# 1881 ("The Wellesley Standard") — Full Project Handoff / Export

*Prepared 2026-08-24 for handoff to a different LLM agent system. This document is meant to be self-contained — everything a new agent needs to pick up the project without access to prior conversation history or this Mac's local memory files.*

---

## 1. What This Project Is

**1881** is a magazine-style media and events site for Wellesley, Massachusetts — named for the town's founding year. It is explicitly **not** a news outlet or blog. It covers the town's homes, streets, events, and everyday civic life with editorial polish.

- **Users:** People considering a move to Wellesley, MA, and current residents who want to feel plugged into the town — searching things like *"what's going on in Wellesley this weekend"* or *"what is good about Wellesley Massachusetts."* Also local advertisers (real estate, food & beverage) and prospective "House of the Week" / sponsored-feature subjects. Casual, browsing mindset — not task-driven.
- **Success metric:** Ranking #1 for the target local searches above, and reading as a clear step up in production quality from the town's existing coverage.
- **Anti-reference:** **The Swellesley Report**, the town's existing local blog — explicitly what 1881 is a polish step up from (messy, blog-like, ad-hoc layout, reverse-chronological feed). Also avoid real-estate-listing aesthetics (price tags, sq ft, agent contact info) and generic small-town-news templates.
- **Brand personality:** Polished, editorial, understated-affluent. A small, confident city magazine — not a real estate blog, not a civic newsletter. Trustworthy without being stuffy; warm without being cutesy.

**Content pillars (six, all named in the original brand spec):** Living Here, House of the Week, Streets of Wellesley, Events, Shop, About.

---

## 2. Project History — Read This Before Proposing Anything

1. The project **originated as a Squarespace build**. A friend of the owner (Jake) produced a full brand spec in a prior AI conversation — palette, typography, content pillars, monetization ideas — intended for a no-code Squarespace build using the Mérida template. That original spec survives at `Ian Files/1881-handoff-document.md` (full text embedded in §9 below). None of the promised supporting files (mockup HTML, custom CSS, logo, favicon) actually existed on disk when this next phase picked up — only the handoff doc itself survived.
2. Jake tried hand-building the Squarespace version himself and **got stuck** — struggling with Squarespace's own drag-and-drop editor (Fluid Engine), finding the Custom CSS panel, understanding Code Blocks.
3. When offered a plan to continue, **Jake pushed back and asked for critical self-review**, not just execution: *"Before we move ahead, I want your honest opinion. Is this the best approach - I want you to critically look at what we are doing here... I'd rather have something very simple live than bloated and messy."*
4. That critique surfaced that the plan at the time had **quietly repeated the exact failure mode** that got Jake stuck originally: producing custom code/CSS/mockup files to hand-translate into Squarespace later — exactly the upfront-document-heavy workflow the original handoff doc's own "Status & Where to Pick Up" section flagged as not working for him.
5. **Decision (2026-08-02): abandoned Squarespace entirely, went fully custom-coded.** Jake explicitly chose "bypass Squarespace almost entirely" over a Squarespace-backend/custom-skin hybrid, accepting the tradeoff that future structural site changes now require a developer (an AI coding agent) rather than a settings panel — a tradeoff he wants, because he's not a professional developer and prefers depending on an agent for implementation over learning a page builder.

**Do not re-litigate the Squarespace-vs-custom decision.** It was made deliberately and explicitly, with the tradeoffs understood.

---

## 3. Working Style — How Jake Wants to Be Worked With

This is as important as the technical content. Read it before proposing plans or scope.

- **Not a professional developer.** Struggled with Squarespace's own visual editor. Wants to depend on the agent for all implementation rather than learn tooling himself.
- **Wants high-craft, "10/10" output** despite the non-technical background — willing to trade away no-code self-service for quality and control, as long as an agent owns the engineering end to end. Don't dumb down the actual work produced; do explain technical steps (DNS cutover, CMS setup, git operations) in plain terms and flag real risk/consequences rather than assuming deep fluency.
- **Engages critically with plans before approving them** — he will stop and ask for honest critique rather than rubber-stamp a proposal.
- **Explicitly prefers a lean, real, live MVP over a fully-scoped-but-unshipped build.** Treat "simple" as a hard constraint to weigh against scope, not just a nice-to-have style preference.
- **Before presenting any plan, do a self-critique pass first:** Does this plan front-load infrastructure/documents/scope before shipping something real? Does it repeat a pattern he's already described as not working (see §2 above — the upfront-heavy-documents failure mode)? Surface that proactively, not just "here's a plan."
- **Identity:** GitHub account `jakebley`, git commit email `jake.bley@gmail.com`, primary contact email `jbley@umich.edu`.

---

## 4. Current Technical Status (as of 2026-08-24)

### Stack
- **Framework:** [Astro](https://astro.build) v7.1.6 (static site generator)
- **Content:** Local Astro content collections (`src/content/`, markdown files) — **no CMS yet**. Schema in `src/content.config.ts` is deliberately shaped to match a planned future Sanity CMS schema field-for-field, so the eventual CMS swap is a data-source change, not a template rebuild.
- **Planned CMS:** [Sanity](https://sanity.io) — not yet set up, needs Jake's own Sanity account. Scheduled for "Checkpoint 2" (see §6).
- **Hosting:** [Vercel](https://vercel.com) — **not yet deployed**. No `vercel.json` or deployment config exists yet in the repo.
- **Domain:** Registered via **GoDaddy**, currently pointed at Squarespace DNS (or unused — Squarespace was abandoned before going live there too). **Domain cutover has NOT happened** and is explicitly flagged as needing Jake's direct explicit go-ahead before touching DNS, due to real downtime/email-routing risk.
- **Fonts:** Self-hosted via `@fontsource` packages (Fraunces, Inter, Source Serif 4) — not Google Fonts CDN.

### Repo
- **GitHub:** `github.com/jakebley/The-Wellesley-Standard`, remote configured via SSH (`git@github.com:jakebley/The-Wellesley-Standard.git`). Jake's SSH key is already authorized with GitHub account `jakebley` — no `gh` CLI auth needed for pushes.
- **Local path:** `/Users/jb/Documents/Wellesley/site` (this machine only — a new agent system picking this up will need the repo cloned fresh via the GitHub URL above, or the working tree handed over directly).
- **Branch:** `main`, up to date with `origin/main` as of last check.
- **Git log (oldest → newest):**
  1. `99e5114` — Scaffold Astro project with 1881 brand foundation
  2. `e9dd4d6` — Build MVP: six live pages, content collections, events + add-to-calendar
  3. `7c22ae9` — Initial commit
  4. `6538d62` — Merge initial GitHub README, replace with project README
  5. `f876c92` — Polish pass: focus states, touch targets, image priority, hero motion

- **⚠️ ACTION NEEDED: `MASTER_PLAN.md` exists on disk at the repo root but is UNTRACKED — it has never been committed or pushed.** It is not in the GitHub repo. Its full content is reproduced in §6 below so nothing is lost even if the local file is unavailable to a new agent, but committing it should be an early action item.

### What's live in code (six page types, all functional)
1. **Home** (`src/pages/index.astro`)
2. **House of the Week** — index + detail (`src/pages/house-of-the-week/`) — full 7-part editorial structure: hero/hook/story/gallery/sponsor-tag/details-sidebar/related. Currently only **1 real entry** (`craftsman-revival-cliff-road.md`), gallery depth not yet filled to the approved 5–8 image range.
3. **Streets of Wellesley** — index + detail (`src/pages/streets-of-wellesley/`) — 1 entry (`autumn-on-abbott-road.md`)
4. **Living Here** — index + detail (`src/pages/living-here/`) — 2 entries (`town-meeting-explained.md`, `what-makes-wellesley-wellesley.md`)
5. **Events** — index only, with static `.ics` add-to-calendar generation (`src/lib/ics.ts`) — 4 placeholder entries sourced from Wellesley Recreation Department / Wellesley Free Library / Town of Wellesley naming conventions
6. **About** (`src/pages/about.astro`)

**Not built:** Shop (deliberately absent from nav, not shown as "coming soon" — one of six named content pillars, currently zero implementation).

**Known placeholder gap:** All hero/gallery images across House of the Week, Streets of Wellesley, and Living Here are **remote Unsplash stock photography** standing in for real, licensed photography. The schema stores images as plain URL strings specifically so real photography can swap in later without a schema change. DESIGN.md states explicitly: *"a missing hero image is a bug, not restraint."*

A polish pass has landed: focus states, touch targets, image-loading priority, hero entrance motion, plus `prefers-reduced-motion` support in base styles.

### Content schema (`src/content.config.ts`, verified current)
```ts
houseOfTheWeek: {
  title: string
  hook: string
  heroImage: string (url)
  heroAlt: string
  gallery: { image: string(url), alt: string }[]  // 0–8 items, default []
  neighborhood?: string
  yearBuilt?: string
  style?: string
  sponsor?: string
  publishDate: date
}

streetsOfWellesley: {
  title: string
  neighborhood: string
  photos: { image: string(url), alt: string }[]  // min 1
  publishDate: date
}

livingHere: {
  title: string
  dek: string
  heroImage?: string (url)
  heroAlt?: string
  publishDate: date
}

events: {
  title: string
  startDate: date
  endDate?: date
  location: string
  description: string
  sourceUrl?: string (url)
  sourceName?: string
}
```
Known gap flagged in the master plan: no field yet for photo credit/licensing terms — needed once real (non-stock) photography is sourced; planned as a Checkpoint 1 schema extension, not yet built.

### Local dev
```bash
npm install
npx astro dev --background   # per this repo's own AGENTS.md/CLAUDE.md convention
npm run build                 # production build to ./dist/
npm run preview               # preview the build
npx astro check                # type-check
```
Manage the background dev server with `astro dev stop` / `astro dev status` / `astro dev logs`.

### Repo-root docs that exist and should be preserved/updated, not recreated from scratch
- `README.md` — project overview, commands, structure
- `PRODUCT.md` — product register/users/purpose/anti-references/design principles/accessibility (full text in §7)
- `DESIGN.md` — full design system spec, generated by the "Impeccable" design skill (full text in §8)
- `AGENTS.md` (symlinked as `CLAUDE.md`) — dev-server and Astro doc conventions
- `MASTER_PLAN.md` — Checkpoint 0–5 roadmap, **untracked, see action item above** (full text in §6)

---

## 5. Not Yet Done (Priority Order)

1. **Vercel deployment** — site is built and pushed to GitHub but not deployed anywhere public.
2. **Domain cutover** from GoDaddy/Squarespace DNS to Vercel — needs Jake's explicit go-ahead first (downtime/email-routing risk).
3. **Google Search Console verification + Google Business Profile creation.**
4. **Sanity CMS setup** (Checkpoint 2) — needs Jake's own Sanity account.
5. **Shop / merch build** — fulfillment model (print-on-demand vs. self-fulfilled inventory) is still undecided; this determines what checkout integration makes sense. This is the one content pillar with zero implementation.
6. **Real photography** to replace Unsplash placeholders across House of the Week, Streets of Wellesley, Living Here.
7. **Paid-profile monetization flow** — pricing/process model still unresolved in every source document.

Per §3, do not front-load all of these into one mega-plan — Checkpoint 0 (current MVP) is coded and functionally complete; the very next real steps are **deploy → domain cutover → basic SEO verification**, not jumping ahead to CMS/automation/monetization.

---

## 6. Master Build Plan (Checkpoint 0–5) — Full Text

*This is the single source of truth for how 1881 gets built out from its current state to the full vision in the original handoff document. Preserved in full here because the source file (`MASTER_PLAN.md`) is currently uncommitted — see action item in §4.*

### Current State
1881 is currently a statically-built Astro site with six live page types — Home, House of the Week (index + detail), Streets of Wellesley (index + detail), Living Here (index + detail), Events (index, with `.ics` add-to-calendar generation), and About — reading content from local Astro content collections defined in `src/content.config.ts` and stored as markdown files under `src/content/`. There is no CMS: every entry is a markdown file edited by hand and committed to git. There is no Shop, despite it being a named content pillar in the original handoff document, and it is deliberately absent from the nav rather than shown as a "coming soon" placeholder. There is no automation. Hero and gallery images are remote Unsplash stock photography standing in for real, licensed photography (schema stores them as plain URL strings so they can be swapped later without a schema change). The site is built and pushed to GitHub but has not yet been deployed to a live public domain.

### Checkpoint 0 — Current MVP
**Goal:** Prove the brand system, template structure, and content schemas end-to-end, and get the site publicly live.
**Ships:** The six page types described above, one or two real content entries per pillar, the base design system (palette, type scale, seal mark) implemented in code, and technical SEO basics already in place (per-page meta tags, sitemap, `robots.txt`).
**Exit criteria:** Site deployed to Vercel and reachable at the real domain over HTTPS (domain cutover from GoDaddy/Squarespace DNS, requiring Jake's explicit go-ahead given the downtime/email-routing risk), Google Search Console verified, Google Business Profile created. **This checkpoint is functionally complete in code; deployment and domain cutover are the remaining items.**

### Checkpoint 1 — Complete the Launch Build
**Goal:** Turn the proven MVP template into full coverage across every named content pillar, including the one pillar not yet built at all.
**Ships:** Additional House of the Week and Streets of Wellesley entries at real depth (galleries filled to the approved 5–8 image range, currently only 1–2), real licensed photography replacing Unsplash stock, and the Shop pillar built for the first time — merch checkout live and added to nav.
**Exit criteria:** Every nav item leads to a real, non-placeholder page; Shop fulfillment model decided and a test purchase completes end-to-end; no stock photography remains anywhere real photography is available.

### Checkpoint 2 — Sanity CMS Migration
**Goal:** Move content ownership off hand-edited markdown files and git commits onto a CMS Jake (and eventually other editors) can use without a developer.
**Ships:** A Sanity project with schemas matching `content.config.ts` field-for-field, the Astro-Sanity integration replacing the local `glob` loader, and a one-time migration of existing markdown entries into Sanity documents.
**Exit criteria:** A content edit made in Sanity Studio appears on the live site after rebuild/redeploy, with no schema drift between Sanity and what the Astro templates expect.

### Checkpoint 3 — Automation
**Goal:** Replace fully manual content sourcing with three agents named in the original handoff document, now that there's a CMS for them to write into.
**Ships:** Events sourcing agent, home imagery sourcing agent, SEO/search-visibility agent (details below), plus the review workflow between agent output and anything actually publishing.
**Exit criteria:** At least one full cycle of each agent has run, produced a human-reviewed draft, and been approved and published without a developer manually writing content by hand.

**Agent specs:**
1. **Events Sourcing Agent** — checks the town calendar, Recreation Department, Wellesley Free Library, and Chamber of Commerce on a recurring (several-times-a-week) basis and extracts new/updated events into the `events` schema. Human checkpoint: editor confirms date/time/location accuracy and checks for duplicates before merge.
2. **Home Imagery Sourcing Agent** — coordination/gap-tracking, not generation: flags which entries still run on stock placeholders, tracks submitted photo sets, assembles approved images into gallery format. Cadence: on-demand per new entry + monthly sweep. Human checkpoint: a person signs off on which images are used and confirms usage rights/licensing (real legal exposure). Note: schema currently has no photo-credit/licensing field — a Checkpoint 1 schema extension.
3. **SEO/Search Visibility Agent** — tracks ranking on target search terms via Google Search Console (once set up at Checkpoint 0), checks technical SEO health, surfaces content gaps. Cadence: weekly technical checks, monthly ranking report. Should NOT scrape or monitor competitor sites. Human checkpoint: Jake reviews ranking report and suggested topics; code-level fixes go through normal PR review.

**Automation rule (non-negotiable):** Nothing should ever auto-publish. 1881 is positioned as an edited magazine, not a feed — every agent-sourced item needs a human editorial decision before reaching a reader. Pre-Sanity, agent output lands as a PR against the content collection; post-Sanity, agents write drafts directly into Sanity and a human must open + publish in Studio.

### Checkpoint 4 — Monetization Expansion
**Goal:** Turn the monetization lines named in the handoff document into actual revenue.
**Ships:** Real estate and food & beverage advertising sold and placed; the "Presented by [sponsor]" tag on House of the Week formalized into a repeatable sales process; sponsored home content as its own distinct placement (separate from the House of the Week sponsor tag — no schema/page exists yet for this); paid profile spots launched once pricing/process is resolved; structured SEO (JSON-LD for LocalBusiness/Event/Article types) added in code.
**Exit criteria:** At least one paying advertiser/sponsor live in each named vertical; paid profile spots have a defined price and submission flow and at least one completed transaction.

### Checkpoint 5 — Ongoing Operations
**Goal:** Run 1881 as a standing local media operation rather than a one-time build.
**Ships:** Content production sustained by Checkpoint 3 agents at a real cadence, merch assortment expanded, roadmap steered by usage data rather than assumption.
**Exit criteria:** Ongoing — governed by the review cadence below (monthly content-performance check; quarterly roadmap review).

### Promotion Plan (not yet started — wait until Checkpoint 1 is done)
Paying to promote a site still running on stock placeholder photography undercuts the "step up in production quality" positioning before it's earned.

**Organic:** local search foundation (Business Profile, Search Console — Checkpoint 0; JSON-LD — Checkpoint 4); publishing cadence itself as the core organic engine; local citations/backlinks (Chamber of Commerce, town directories, local press); social distribution of House of the Week / Streets of Wellesley photography (Instagram is the obvious candidate, not committed); email capture/newsletter (proposed, not committed to a checkpoint); cross-promotion with sponsors once Checkpoint 4 lands.

**Paid:** search ads on the target queries; geo-targeted social ads; local publication/newsletter placements (not named in any source doc, flagged as an option).

Budget, platform selection, and execution ownership (Jake directly / freelancer / folded into Checkpoint 3 automation) are all open, unresolved by any source document.

### Open questions not resolved by any source document
- Shop fulfillment model (print-on-demand vs. self-fulfilled)
- Paid-profile monetization pricing/process
- Whether any content pillars beyond the original six are wanted (nothing suggests one)
- Promotion budget/channel/owner

---

## 7. PRODUCT.md — Full Text

```
Register: brand

Users: People considering a move to Wellesley, MA, and current residents who want
to feel plugged into the town — searching things like "what's going on in
Wellesley this weekend" or "what is good about Wellesley Massachusetts." Also
local advertisers (real estate, food & beverage) and prospective "House of the
Week" / sponsored-feature subjects. Casual, browsing mindset — not task-driven;
they're here to feel the town's texture, not complete a transaction.

Product Purpose: 1881 is a magazine-style media and events site for Wellesley,
Massachusetts — named for the town's founding year. It is explicitly not a news
outlet or blog. It covers the town's homes, streets, events, and everyday civic
life with editorial polish. Success = ranking #1 for the target local searches
above, and reading as a clear step up in production quality from the town's
existing coverage.

Brand Personality: Polished, editorial, understated-affluent. Should read like a
small, confident city magazine — not a real estate blog, not a civic newsletter.
Trustworthy without being stuffy; warm without being cutesy.

Anti-references: The Swellesley Report (the town's existing local blog) —
explicitly named as the thing 1881 is a polish step up from: messy, blog-like,
ad-hoc layout. 1881 should never read as a blog feed. Also avoid:
real-estate-listing aesthetics (price tags, sq ft, agent contact info — House of
the Week is editorial, not a listing) and generic small-town-news templates.

Design Principles:
- Editorial, not blog — every page reads as magazine layout, not a
  reverse-chronological feed
- Show the town's texture, don't just list facts — imagery and specific detail
  over generic copy
- Sponsor content stays visually distinct from editorial (never blur the two)
- Recurring content pillars (House of the Week, Streets of Wellesley) are the
  SEO and identity engine — their consistency matters more than any single
  page's novelty
- Restraint over decoration — the black/paper/red identity carries the brand;
  don't reach for extra ornament to compensate

Accessibility & Inclusion: WCAG 2.1 AA baseline. No additional accessibility
needs specified by the user; prefers-reduced-motion support is already built
into the base styles and should be preserved as motion work is added.
```

---

## 8. DESIGN.md — Full Text (Design System)

```yaml
name: 1881 — The Wellesley Standard
description: A magazine-style media and events site for Wellesley, Massachusetts.
colors:
  ink: "#0a0a0a"
  paper: "#fafaf8"
  accent: "#b01f24"
  accent-ink: "#7d1519"
  ink-muted: "#0a0a0a99"     # ink @ 60% alpha
  hairline: "#0a0a0a1f"       # ink @ 12% alpha
typography:
  display:
    fontFamily: "Fraunces, 'Iowan Old Style', serif"
    fontWeight: 600
    letterSpacing: "-0.02em"
    lineHeight: 1.1
  body:
    fontFamily: "'Source Serif 4', Georgia, serif"
    fontSize: "clamp(1rem, 0.97rem + 0.2vw, 1.125rem)"
    lineHeight: 1.6
  label:
    fontFamily: "Inter, -apple-system, sans-serif"
    fontSize: "clamp(0.75rem, 0.72rem + 0.15vw, 0.8rem)"
    letterSpacing: "0.08em"
spacing:
  1: "0.5rem"
  2: "1rem"
  3: "1.5rem"
  4: "2.5rem"
  5: "4rem"
  6: "6.5rem"
components:
  ics-button: { backgroundColor: transparent, textColor: ink, padding: "0.4rem 0.9rem" }
  ics-button-hover: { backgroundColor: ink, textColor: paper }
  nav-link-active: { textColor: ink }
```

**Creative North Star: "The Est. 1881 Seal."** A small city magazine for one town, built around a single formal device — the circular "Est. 1881" seal — with everything else staying quiet: near-black ink, off-white paper, one red used the way a magazine masthead uses red (kickers, dates, the seal's inner ring), never as decoration for its own sake. Explicitly rejects The Swellesley Report's reverse-chronological, no-hierarchy blog look, and rejects real-estate-listing chrome (no price tags, sq footage, agent contact anywhere near editorial content).

**Colors — "Restrained strategy, not Full Palette."**
- **Wellesley Red** `#b01f24`: kickers/eyebrows, event dates, seal's inner ring, link/CTA borders on hover. Used on well under 10% of any screen — the one non-negotiable proportion in the system.
- **Ink** `#0a0a0a`: primary text, headlines, borders, seal's outer ring.
- **Paper** `#fafaf8`: page background — a true near-white, not warm cream. Warmth comes from serif type and photography, not a tinted background.
- **Ink Muted** (ink @ 60%): secondary text — captions, sponsor bylines, metadata. Never primary body copy.
- **Hairline** (ink @ 12%): all dividers/card borders. Exactly one border weight (1px) in the whole system.
- **The One Red Rule:** never a body-text color, never a background fill larger than a button. Marks small specific things only — a date, a kicker, an active nav underline, a sponsor CTA border.

**Typography — "The Two-Voice Rule."** Only two typefaces ever appear in body content: Fraunces (headlines, the italic hook) and Source Serif 4 (prose). Inter is structural only (nav, labels, metadata) and never carries a headline or sentence of editorial copy.
- Display (600–900wt, `clamp(3rem,2.4rem+2.5vw,5.5rem)`, 1.1 lh): Home hero only.
- Headline (600wt, `clamp(2.25rem,1.9rem+1.5vw,3.25rem)`, 1.1 lh): page H1s.
- Title (600wt, `clamp(1.25rem,1.15rem+0.4vw,1.5rem)`): card/list titles, in-page H2s.
- Body (400wt, `clamp(1rem,0.97rem+0.2vw,1.125rem)`, 1.6 lh, max 75ch): article prose. Italic 600wt Fraunces reserved for House of the Week's one-line hook — a pull-quote register between title and body.
- Label (500–600wt, `clamp(0.75rem,0.72rem+0.15vw,0.8rem)`, 0.06–0.08em tracking, uppercase): kickers, nav, timestamps, sidebar labels.

**Elevation — "The No-Shadow Rule."** Flat by default, no shadows anywhere. Separation comes from the hairline border or from photography (full-bleed images + dark gradient scrim for overlaid captions). One exception: the sticky header, via z-index not shadow. A box-shadow anywhere in this system is a bug, not a style choice.

**Components:**
- **Buttons (Add to Calendar):** square corners (0 radius — the seal is the only circular element in the system). Primary: transparent bg, 1px ink border, ink text, `0.4rem 0.9rem` padding, Inter 600. Hover: bg fills to ink, text inverts to paper, `0.2s` ease-out-expo on background-color/color only, no transform.
- **Navigation:** Inter 500wt, small, no background pill. Active/hover = 2px ink-to-red underline, never a background highlight. Mobile (<42rem): hamburger toggle, full-width opaque paper dropdown, single-column stack — no slide-in drawer, no backdrop blur.
- **Cards:** square corners (0 radius). Paper background with either 1px hairline border (text cards) or full-bleed image + bottom gradient scrim (image cards). Never both a border and a shadow. Internal padding `var(--space-3)` (1.5rem) for text cards; image cards edge-to-edge with caption padding only.
- **Seal (signature component):** circular "Est. 1881" mark — 2.5px ink outer ring, 1.75px red inner ring, circular-path Inter micro-type ("WELLESLEY · MASSACHUSETTS" / "· THE WELLESLEY STANDARD ·") tracing the rings, "EST." + "1881" set in Fraunces at center. The only circular, purely-decorative element permitted in the system.

**Do's:** keep Wellesley Red to kickers/dates/active-nav underlines/seal inner ring/button hover fills only · use the hairline border as the only separator/border weight · keep sponsor content behind a hairline rule with muted type, distinct from editorial · ship real, specific photography for every image-led surface (a missing hero image is a bug, not restraint).

**Don'ts:** don't read like a blog feed — no reverse-chronological "latest posts" as primary layout · don't put price/sq-footage/agent-contact info anywhere near House of the Week · don't add box-shadows, rounded corners, or gradient fills anywhere except the seal · don't introduce a second accent color (reach for Fraunces italic or a size/weight change first) · don't use a tiny uppercase kicker above every single section as reflexive scaffolding — it's a deliberate, named element (Label type), keep it purposeful.

---

## 9. Original Handoff Document (Pre-Squarespace-Abandonment) — Full Text

*Preserved for full historical context — this is the friend's original brand spec that started the project, before the Squarespace approach was abandoned (§2). Source: `Ian Files/1881-handoff-document.md`. The Squarespace-specific sections (template choice, Fluid Engine, deliverables list) are superseded and no longer relevant to execution, but the brand/content/monetization sections below are still the live source of truth for brand identity.*

**The Concept:** 1881 is a polished, magazine-style media and events site for Wellesley, MA — named for the town's founding year. Explicitly not a news outlet or blog; positioned as a clear step up in polish from "The Swellesley Report." Primary SEO goal: rank #1 for *"what's going on in Wellesley this weekend"* and *"what is good about Wellesley Massachusetts."* Tone: reflect Wellesley's affluence — polished and editorial, not messy or blog-like.

**Content Pillars:** Living Here (general town lifestyle) · House of the Week (design/lifestyle editorial column, not real estate listings) · Streets of Wellesley (recurring neighborhood curb-appeal photo series, no addresses/prices) · Events (continuously-updated calendar, one-click add-to-calendar) · Shop (branded merch, significant component) · About. Town governance content (meeting votes, new rules) should be explained simply, not covered as hard news.

**House of the Week structure (approved):** 1) Hero image + story-style title (e.g. "A Craftsman Revival on Cliff Road," not "4BR/3BA Colonial") · 2) One-line hook/dek · 3) 300–500 word story with a quote from homeowner/architect/builder · 4) Photo gallery, 5–8 images · 5) Optional Details sidebar (neighborhood, year built, style — no price, no sq footage, no agent contact) · 6) Sponsor tag ("Presented by...") — where real-estate ad revenue lives, visually separate · 7) Footer "More Homes We Love" related links.

**Streets of Wellesley:** photo-only curb-appeal series, no addresses/prices, purely visual/editorial.

**Monetization:** Real estate + food & beverage advertising (not general categories) · paid profile spots (in-depth features on local people/businesses, paid by the subject — model unresolved) · merchandise (meaningful revenue line) · sponsored home content (separate, clearly-marked, alongside not inside editorial home features).

**Ops idea (not yet built):** automated agents for events sourcing, home imagery sourcing, SEO/search visibility.

**Brand Identity:** Palette — black `#0A0A0A`, off-white `#FAFAF8`, red `#B01F24` (sparing accent). Typography — Fraunces (headline/display), Source Serif 4 (body), Inter (labels/nav/utility). Wordmark "1881" in Fraunces. Tagline "The Wellesley Standard" (final — replaced earlier "A Wellesley Notebook"). Logo: circular "Est. 1881" seal (black ring, red inner ring) + wordmark. Signature motif: oversized ghosted "1881" watermark in homepage hero.

*(Squarespace-specific platform notes, deliverables list, and status section omitted here as superseded — see §2 for what actually happened instead.)*

---

## 10. Suggested Immediate Next Steps for Whoever Picks This Up

In priority order, consistent with §3's lean-scope working style (don't jump ahead to CMS/automation/monetization before the MVP is actually live):

1. **Commit and push `MASTER_PLAN.md`** — it's sitting untracked in the working tree; get it into git so it's not lost and matches what `content.config.ts`/`README.md` already reference.
2. **Deploy Checkpoint 0 to Vercel.** The site is code-complete for Checkpoint 0; this is the highest-leverage next step to make it real.
3. **Confirm with Jake before touching DNS** for domain cutover from GoDaddy — flag the downtime/email-routing risk explicitly and get explicit go-ahead, per §3's working-style rule and §6's exit criteria.
4. Set up Google Search Console + Google Business Profile once the site is live at the real domain.
5. Only after that: start closing Checkpoint 1 gaps (real photography, more content depth, Shop pillar decision).

Before proposing any of the above as a bundled "plan," apply the self-critique habit from §3: check it's not repeating the upfront-document-heavy pattern that didn't work for Jake before, and keep it lean.
