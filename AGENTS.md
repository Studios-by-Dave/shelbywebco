# AGENTS.md — shelbywebco.com

Handoff for the next session. Read this first; it is the current source of truth. `docs/project-status.md` is older background detail (pricing history, shipped work, docs map) — useful, but stale on pricing.

## Current git state (uncommitted)
Working tree has **4 modified files, not committed/pushed**:
- `AGENTS.md` — this handoff file
- `public/llms.txt` — flattened to $597 setup at every level
- `src/pages/blog/website-cost-shelby-nc-2026.astro` — flattened to $597 setup
- `src/pages/blog/why-monthly-website-plans-shelby-nc.astro` — flattened to $597 setup

Last pushed commit: `3ac767b Flatten setup pricing to $597 at every level`.

## Build & Push Authorization
- **DO NOT run builds (`npm run build`, `astro build`, etc.) or push/commit to any repo unless the user explicitly says to.**
- Make code edits freely; hold builds/pushes until the user gives the go-ahead ("build it", "push to the repo", "commit this").
- When a push is authorized: **stage only intended source/config files.** Omit unrelated untracked assets: `assets/20260421_225858.mp4`, `assets/Elderly couple climbing in fierce weather.png`, `assets/NewBadges25.png`, `assets/fountain_1.jpg`, top-level `assets/logo_35.jpg`, and any replacement bus-card image supplied later.
- Before committing: `npx astro check --no-sync` (expect 0 errors) and `npx eslint <changed files>`. ESLint has ~14 pre-existing errors elsewhere (e.g. unused `ProjectPopup` import in `index.astro`) — don't chase them.
- **Shell quoting gotcha:** use single quotes for `git commit -m` messages containing `$` (a `$597` in double quotes got mangled into `97`).

## Pricing — current (flattened)
**Setup is $597 one time, at every level** — existing-site rescue OR a new website, Core through Ultra. The old build-setup ranges (Plus $998–$1,498, Ultra $1,798–$2,498) are **gone**.

Ladder: **Free SEO Audit $0 → Website Rescue Report $197 (credited toward fixes within 60 days) → $597 setup → monthly Core $297 / Plus $597 / Ultra $797** — month-to-month, cancel with 30 days' written notice.

Other pricing still live:
- SEO-only plans (`seoTiers`): **Found $297 · Trusted $597 (Most Popular) · Hired $797** / month, flat $597 setup.
- Site-only Care Plan: $597 setup + $149/month.
- No separate fix packages. Old `/services/full-rescue/` URL serves "Website Setup" copy so links keep working.

**Public copy flatten:** DONE in working tree for `src/` and `public/` (the 3 content files above). Verified by grep earlier: no old ranges remain in `src/` or `public/`. These edits are **not committed**.

**Docs flatten still unfinished** (internal, no client impact): old ranges remain in `docs/project-status.md`, `docs/marketing-strategy-compressed.md`, `docs/service-menu-pricing.md`, `docs/build-prompt-1-pricing-remodeler-positioning.md`, `docs/content-seo-plan-nov2026.md`.

## Design / UI state
- **Dark charcoal card fill (pushed, `a488476`)**: homepage cards use `#1c1d26` solid fill (hover `#232430`), replacing glass `bg-white/[0.04]` / `bg-white/5` / `bg-white/[0.07]`. Text stays light. Applied to homepage symptom/service/offer/industry/Found-Trusted-Hired/phone CTA/badge strip/90-Day SEO Guarantee badge. **Not yet applied** to other pages (pricing, services, etc.) — ask before doing it.

## Positioning
Core idea: **Website Rescue** — fix websites that don't work (visibility, credibility, leads); new builds are secondary. Hierarchy: fixes first, design/build second. Rescue ≠ SEO — only the "Found" pillar is SEO; "Trusted" is design/content, "Hired" is conversion. Don't rebrand to "SEO rescue." Primary audience: kitchen/bath/home remodelers priced out of $1,500+/mo agencies; other local service industries secondary.

## Open items / next up
1. **IN PROGRESS: font too small on `/blog/website-cost-shelby-nc-2026/`** (dev server was at localhost:4321). Diagnosis: page uses `prose prose-2xl` (bare `<p>` ~24px fine), but most visible body copy is explicitly `text-sm` (14px) — 5 card paragraphs, 5 table cells, and closing para. Other blog pages use `prose-lg`. Fix not made; user paused mid-task.
2. **Commit/push the 4 modified files** when authorized (stage only those intended files; follow asset exclusion rules).
3. `/services/seo/` FAQ *"What are your SEO pricing tiers?"* says "$597 setup one time" — verify it reads right now that setup is universally flat.
4. `/services/seo/` has a stray `<h3>Built for Core</h3>` under the STRAT section (means core SEO work, not a plan) — left as-is.
5. Content pages still build-first: `/services/` index, `/about/`, `/about/how-we-work/` — need rescue-first rewrite.
6. Docs still contain old pricing ranges (see list above) — update when convenient; internal only.
7. Lead-gen actions tracked in `docs/lead-gen-tracker.md`.

## Design conventions (pricing UI)
- Card shell: `bg-white/[0.04] backdrop-blur-xl border-white/15 rounded-2xl p-6` + `shadow-[inset_0_1px_1px_rgba(255,255,255,0.10),_0_20px_40px_rgba(8,9,15,0.45)]`. Featured/ribbon: `border-[#f3db70]/50 bg-white/[0.07] z-10` + gold ribbon at `-top-3`.
- Titles: shine heading — `bg-[linear-gradient(110deg,#e8e8e8,45%,#ffffff,55%,#d0d0d0)] bg-[length:200%_auto] animate-shine bg-clip-text text-transparent` (inner `<a>` needs `text-inherit`).
- Gold price: `font-nav` + `bg-[linear-gradient(110deg,#f3db70,45%,#fff,55%,#9b7b2a)] bg-clip-text`, size `text-[3rem] md:text-[3.6rem]`. Range/unit text on its own `block text-center text-lg md:text-xl` line — inline overflows 768–1024px.
- Primary CTA: `cta-glow-shine` + `bg-gradient-to-b from-[#a3e635] via-brand-accent to-[#65a30d] text-black`.

## Working style
- One page/section at a time; pause after each for the user's review before moving on.
- The user iterates in short bursts ("make the numbers bigger", "change this label") — make the smallest change that satisfies it, then report what changed and where.
- When a pricing/name change could ripple (FAQs, llms.txt, comparison tables, other pages), **flag the affected copy instead of silently rewriting it.**
- Prefer proposing options with a recommendation when the user asks "what do you think?" — but correct factual misunderstandings directly.

## Tech notes
- Astro static site; git push → Vercel auto-deploy. Build: `npm run build`. Check: `npx astro check --no-sync`.
- **npm overrides** (in `package.json`): `glob`, `minimatch`, `path-to-regexp`, `postcss-selector-parser`, `tar`, plus `css-select@7.0.0` + `css-what@8.1.0` to clear the css-what advisories (svgo still pins the vulnerable majors). Verified in a scratch copy: `npm audit` 0 vulns and a clean build; revisit when svgo bumps css-what itself.
- Design: Tailwind, dark bg (`#08090f`-ish), brand accent lime (`brand-accent`), `font-heading`.
- FAQ patterns: homepage uses `FaqSection.astro` (items array + JSON schema); pricing uses `PricingFaqBoard.astro` (grouped accordions); geo/blog pages embed JSON-LD directly.
- Nav components: `src/components/DesktopNav.jsx`, `MobileNav.jsx`, `Footer.astro` — hold "Website Setup — $597" links.
- Key pricing/data files: `src/components/GrowthPlanPricingSection.astro` (`tiers`/`seoTiers`), `src/components/PricingFaqBoard.astro`, `src/pages/pricing.astro`.
