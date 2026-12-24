# AGENTS.md — shelbywebco.com

Handoff for the next session. Read this first; it is the current source of truth. `docs/project-status.md` is older background detail (pricing history, shipped work, docs map) — useful, but stale on pricing.

## Current git state
- **Last pushed commit:** `2ff557c Flesh out Smart Booking Systems service page; update handoff` (pushed to `main`; earlier `7ce496b` added Growth Infrastructure services, security, and new service pages; `3ac767b` flattened setup pricing).
- **Uncommitted tracked changes (not yet pushed):**
  - `src/components/DesktopNav.jsx` — `font-syne` → `font-body` on the desktop nav wrapper (reverts the nav font to Inter to match the overall body font; undo of the `c359e3f` change).
  - `src/components/MobileNav.jsx` — `font-syne` → `font-body` on the mobile menu overlay.
  - `AGENTS.md` — this rewrite.
  - (A lime-green recolor of the two Services dropdown links was tried and fully reverted; no net diff there.)
- **Untracked files that must NOT be staged:**
  - `.taste-skill/`
  - `assets/90-Day SEO Guarantee Infographic.png`
  - `assets/Lead Follow-Up Automation Infographic.png`
  - `assets/get-kong-screenshot-1.jpg`
  - `assets/sweb-signuature-1.jpg`
  - `src/build-prompt-service-card.md`
  - `src/design-specs/`
- Exception: two service pages DO import committed assets — `assets/Missed Call Back_ Grow Remodeling Leads.png` and `assets/Reputation Management Success Flow.png` are already tracked via `7ce496b`.

## Build & Push Authorization
- **DO NOT run builds (`npm run build`, `astro build`, etc.) or push/commit to any repo unless the user explicitly says to.**
- Making code edits is fine; hold builds/pushes until the user gives the go-ahead ("build it", "push to the repo", "commit this").
- When a push is authorized: **stage only intended source/config files.** Never stage the unrelated untracked files listed above.
- Before committing: `npx astro check --no-sync` (expect 0 errors) and `npx eslint <changed files>`. ESLint has ~14 pre-existing errors elsewhere (e.g. unused `ProjectPopup` import in `src/pages/index.astro`) — don't chase them.
- **Shell quoting gotcha:** use single quotes for `git commit -m` messages containing `$` (a `$597` in double quotes got mangled into `97`).
- **Frontmatter gotcha:** new `.astro` pages must have the closing `---` after imports; missing it produces confusing "Unexpected token" errors on the first HTML comment. Also verify edits to `src/pages/services/index.astro` carefully — an earlier large insertion duplicated closing bands/tags and caused `Closing tag '</div>' has no matching opening tag`; using targeted `edit` calls avoided it.

## Recent work (this session)
- **Smart Booking Systems page completed** (pushed in `2ff557c`): `src/pages/services/smart-booking-systems.astro` replaced the placeholder with a full page following the Missed Call Back / Reputation Management layout:
  - Hero: "Let Homeowners Book a Walk-Through — Without the Phone Tag" (eyebrow "✦ Smart Booking Systems", PixieDust, dual CTAs → Free Audit + `/contact/?service=smart-booking-systems`).
  - 4 pain-point cards ("Booking Is Costing You Jobs If..."), 6-step "How Smart Booking Systems Work", 4 "What You Get" cards (Online Self-Scheduling, Real Calendar Sync, Lead Details Up Front, Confirmations & Reminders), 6-question `FaqSection`, bottom CTA card.
  - No infographic image and no JSON-LD block. Pricing FAQ uses "quoted based on your setup" wording — the proposed $597 + $297/mo placeholder was deliberately **not** committed.
  - `astro check --no-sync` 0 errors; ESLint clean.
- **Uncommitted nav font fix**: `DesktopNav.jsx` and `MobileNav.jsx` now use `font-body` (Inter) instead of `font-syne` so nav links match the site's body font. ESLint clean on both; awaiting user's push go-ahead.

## Prior work — Contractor Growth Infrastructure (`7ce496b`)
New service category: **"Contractor Growth Infrastructure"**, header renamed to **"Services & Growth Infrastructure"**.

- `src/pages/services/index.astro`
  - Title → "Services & Growth Infrastructure"; description updated to core services + growth infrastructure.
  - `sr-only` heading updated; grid bumped `lg:grid-cols-4` → `lg:grid-cols-5`.
  - Added 3 cards **inside** the grid after Custom Software & SaaS: Smart Booking Systems (`/services/smart-booking-systems/`), Profit Analytics Dashboard (`/services/profit-analytics-dashboard/`), AI Business Assistant (Jarvis) (`/services/ai-jarvis/`).
- New pages: smart-booking-systems (now complete), profit-analytics-dashboard (**placeholder**), ai-jarvis (**placeholder**), security-and-payments (**complete**, unlinked), missed-call-text-back (full), reputation-management (full).
- Updated: `src/pages/contact.astro`, `src/pages/services/custom-software-saas.astro`, `public/llms.txt` (added Missed Call Text Back + Reviews & Reputation Management links only).

### Security & payments framing (final copy)
- Shelby Web deliberately does **not** integrate payment systems; payment processing stays with the client's own PCI-compliant checkout.
- Framed as a **global/worldwide industry shift** following the surge in cyber-attacks and data-breach incidents (reduced attack surface, lower compliance burden, client-controlled checkout) — explicitly **not** a Shelby Web Co-specific incident.
- What we do cover: SSL/HTTPS, automated backups, security monitoring + updates, external security scorecard in the Website Rescue Report (explicitly "not a penetration test").

### Growth pricing (proposed, NOT implemented/confirmed)
Placeholders proposed earlier — do not treat as live until user approves:
- Smart Booking Systems: $597 setup + $297/month
- Profit Analytics Dashboard: $597 setup + $597/month (Most Popular placeholder)
- AI Business Assistant "Jarvis": $597 setup + $797/month

`src/components/GrowthPlanPricingSection.astro` currently only has `tiers` (website) and `seoTiers` (SEO); no growth tiers yet. `src/pages/pricing.astro` / `PricingFaqBoard.astro` also not updated.

## Pricing — current (flattened, pushed)
**Setup is $597 one time, at every level** — existing-site rescue OR a new website, Core through Ultra. Old build-setup ranges are gone.

Ladder: **Free SEO Audit $0 → Website Rescue Report $197 (credited toward fixes within 60 days) → $597 setup → monthly Core $297 / Plus $597 / Ultra $797** — month-to-month, cancel with 30 days' written notice.

Other pricing still live:
- SEO-only plans (`seoTiers`): **Found $297 · Trusted $597 (Most Popular) · Hired $797** / month, flat $597 setup.
- Site-only Care Plan: $597 setup + $149/month.
- No separate fix packages. Old `/services/full-rescue/` URL serves "Website Setup" copy so links keep working.

**Docs flatten still unfinished** (internal, no client impact): old ranges remain in `docs/project-status.md`, `docs/marketing-strategy-compressed.md`, `docs/service-menu-pricing.md`, `docs/build-prompt-1-pricing-remodeler-positioning.md`, `docs/content-seo-plan-nov2026.md`.

## Design / UI state
- **Dark charcoal card fill (pushed, `a488476`)**: homepage cards use `#1c1d26` solid fill (hover `#232430`). Applied to homepage symptom/service/offer/industry/Found-Trusted-Hired/phone CTA/badge strip/90-Day SEO Guarantee badge. Services index cards use gradient shells `bg-[linear-gradient(165deg,#272a31_0%,#1a1c22_38%,#131418_75%,#0f1014_100%)]` with `border-white/10`, hover `border-brand-accent/60 bg-white/[0.07] -translate-y-2`; new growth cards match that pattern. **Not yet applied** to other pages (pricing, etc.) — ask before doing it.
- New page icons for the 3 growth cards use `from-lime-400 to-lime-600` tiles with `text-brand-darkest`; card bullets/copy use `text-[1.07rem]`.
- **Nav fonts:** desktop nav wrapper (`DesktopNav.jsx`) and mobile menu overlay (`MobileNav.jsx`) use `font-body` (Inter) after the uncommitted fix; previously `font-syne`. Services dropdown's "View All Services →" (`text-brand-blue`) and "Website Setup — $597" (`text-brand-blue-light`) links are blue and stay that way (lime attempt was reverted). "Blog" link uses `font-poofy`; mobile menu uses `mobile-nav-subtle-italic`.
- **Font tokens** (`src/styles/global.css` `@theme`): `--font-heading` Playfair Display, `--font-body` Inter, `--font-nav` Montserrat, `--font-syne` Syne, `--font-poofy` Fredoka, `--font-ink` Great Vibes.
- **Page layout pattern for full growth/service pages** (use `smart-booking-systems.astro` or `reputation-management.astro` as template): Hero (eyebrow `✦`, PixieDust, gradient text span, two paragraphs, dual CTA buttons) → optional infographic → 4 pain-point cards (`bg-white/[0.04] rounded-2xl border border-white/10 p-5 md:p-6`, lime `✦` bullet) → "How It Works" numbered steps (lime gradient circles `from-lime-400 to-lime-600`) → 4 "What You Get" cards → `<FaqSection items={faqItems} />` with local `faqItems` array → bottom CTA card with Free Audit button and Website Rescue Report / all services links.

## Positioning
Core idea: **Website Rescue** — fix websites that don't work (visibility, credibility, leads); new builds are secondary. Hierarchy: fixes first, design/build second. Rescue ≠ SEO — only the "Found" pillar is SEO; "Trusted" is design/content, "Hired" is conversion. Don't rebrand to "SEO rescue." Primary audience: kitchen/bath/home remodelers priced out of $1,500+/mo agencies; other local service industries secondary. Growth Infrastructure services are **parallel standalone offerings**, not sub-services of SEO.

## Open items / next up
1. **Flesh out the remaining two growth pages** (`profit-analytics-dashboard`, `ai-jarvis`): still placeholders. Need full feature sections, FAQ section, pricing/CTA wiring, cross-links. Use `smart-booking-systems.astro` as the template. User wants plain contractor language — "AI Office Manager" / "24/7 AI Receptionist" for Jarvis, avoid tech jargon.
2. **Link `/services/security-and-payments/`** from `/services/` and/or footer/nav; currently unlinked.
3. **Add growth pages + security page to `public/llms.txt`** (only missed-call and reputation links were added).
4. **Growth pricing**: get user confirmation on the placeholder rates above, then implement tiers in `GrowthPlanPricingSection.astro` / `PricingFaqBoard.astro` / `pricing.astro` if desired.
5. Carried over from earlier sessions (status unverified):
   - Font too small on `/blog/website-cost-shelby-nc-2026/`: most visible body copy uses explicit `text-sm` (14px) vs `prose-lg` on other blog pages; fix not confirmed made.
   - `/services/seo/` FAQ "What are your SEO pricing tiers?" — verify it now reads "$597 setup one time".
   - `/services/seo/` stray `<h3>Built for Core</h3>` under STRAT section (means core SEO work, not a plan).
   - Content pages still build-first: `/services/`, `/about/`, `/about/how-we-work/` — need rescue-first rewrite.
   - Docs still contain old pricing ranges (list above) — update when convenient.
   - Lead-gen actions tracked in `docs/lead-gen-tracker.md`.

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
- Astro static site; git push → Vercel auto-deploy. Build: `npm run build`. Check: `npx astro check --no-sync` (run from repo root).
- **npm overrides** (in `package.json`): `glob`, `minimatch`, `path-to-regexp`, `postcss-selector-parser`, `tar`, plus `css-select@7.0.0` + `css-what@8.1.0` to clear the css-what advisories. Verified in a scratch copy: `npm audit` 0 vulns and a clean build.
- Design: Tailwind, dark bg (`#08090f`-ish), brand accent lime (`brand-accent`), `font-heading`.
- FAQ patterns: homepage uses `FaqSection.astro` (items array + JSON schema); pricing uses `PricingFaqBoard.astro` (grouped accordions); geo/blog pages embed JSON-LD directly. `security-and-payments.astro` uses `FaqSection` with a local `faqItems` array.
- Nav components: `src/components/DesktopNav.jsx`, `MobileNav.jsx`, `Footer.astro` — hold "Website Setup — $597" links.
- Key pricing/data files: `src/components/GrowthPlanPricingSection.astro` (`tiers`/`seoTiers`), `src/components/PricingFaqBoard.astro`, `src/pages/pricing.astro`.
- `src/pages/services/index.astro` currently has a duplicate `bgVariant="blue"` prop on `<BaseLayout>` (harmless, pre-existing in the restored file) — leave unless touching that block.
