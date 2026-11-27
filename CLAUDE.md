# CLAUDE.md

Orientation for agents working in this repo.

1. **Start with [docs/REPO_MAP.md](docs/REPO_MAP.md)** - the
   navigation map. It answers "where does X live / where do I put Y"
   in one read; only explore directories it doesn't cover. Don't run
   a broad repo exploration before reading it.
2. **Honor [BUSINESS_TEMPLATE_AGENT_CONTRACT.md](BUSINESS_TEMPLATE_AGENT_CONTRACT.md)**
   - sources of truth (`metrics/*.json` over rendered docs),
   commit+push before reporting, no unapproved outbound sends,
   Supabase as the only auth surface.
3. **Never invent the product's name, tagline, or logo.** The canon
   lives in `app/web/constants/app.ts` (`appName`, `appTagline`) and
   `app/web/public/logo.*` (when present) - render UI from those, and
   see the canonical-identity block in
   [docs/branding/identity.md](docs/branding/identity.md). Renames
   happen only on an explicit user request, updating the constants +
   branding docs together.
4. **After structural changes** (new routes, dirs, libs, tables,
   features), update `docs/REPO_MAP.md` in the same commit - see
   `.claude/skills/maintain-repo-map`.
5. Ship small, build-passing commits to `main` (each push deploys
   staging). Never push the `production` branch - users promote it.
6. **[plans/](plans/README.md) holds every project's committed plan** -
   one `plans/<slug>.md` per project (header + spec + key decisions),
   kept in lockstep with the project's live Clox planspec doc. READ them
   before building so new work stays consistent with prior product
   decisions; never contradict a prior plan without explicitly
   superseding it (note the supersede in the new plan). The
   `spec-to-tasks` skill reads `plans/` and writes this project's plan
   as the build's first commit.
7. **The brand is decided in [brand/](brand/README.md)** - four pillar
   docs (positioning, voice, visual identity, story) that every
   surface pulls from. BEFORE building or restyling any user-facing
   UI: read `brand/visual-identity/` + `brand/positioning/` (the
   code-level tokens in `docs/branding/DESIGN_SYSTEM.md` implement
   that pillar - when they disagree, the pillar wins). BEFORE writing
   any user-facing copy: `brand/voice/`. Marketing creatives pull all
   four. Don't re-make brand decisions inline - if the work genuinely
   needs a brand change, update the pillar doc deliberately in the
   same commit.
8. **`/brand` is the living style guide** (`app/web/app/brand/page.tsx`)
   - typography, colors, spacing, radius, shadows, and component
   samples rendered PROGRAMMATICALLY from `constants/branding/*`. To
   change how anything there looks, change the TOKEN (and the
   visual-identity pillar deciding it) - never hardcode values into
   the page. After any design/branding pass, open `/brand` to verify
   the system holds together; it doubles as the shareable design
   review link.
9. **Design tokens live in TWO mirrored places - change both.** The web
   app cascades from `app/web/constants/branding/*` (also fed into the
   Tailwind theme); the native Expo app cascades from
   `app/native/constants/branding/*` (every screen reads its
   `colors`/`typography`/`radius`/`spacing` - NEVER hardcode hex/sizes
   in a screen). The two can't share one file (native is an isolated
   Metro project). Keep the `brand` + `semantic` color groups identical
   across both; a visual-identity change updates both in the same pass
   so the whole product - site AND app - shifts together.

## Design Law - make it beautiful, not average

The #1 failure of AI-built UIs is defaulting to the *average of everything*
- generic fonts, safe colors, no point of view. Don't. Every user-facing
surface must obey these, no exceptions:

1. **Commit to ONE specific, opinionated visual direction** (drawn from
   `brand/visual-identity/` + the **Feel** in `docs/branding/DESIGN_SYSTEM.md`)
   and execute it fully - e.g. warm-editorial, brutalist, retro-futuristic,
   calm-minimal. Decide the direction FIRST, then build to it. Never ship the
   nondescript "AI site" look. **`brand/creative-direction.md` is the
   canon when it exists:** the problem, the insight, the concept and the
   brand's ONE signature visual element with its rules. Read it before
   any UI, copy or media work, and carry the signature element through
   every new surface (hero, dividers, icons, empty states, social,
   generated media prompts) exactly as its rules say.
   **The template ships a PREBUILT KIT reverse engineered from Awwwards
   winners: compose it, never hand-roll.** Primitives in
   `app/web/components/ui/` (Button, Input, Textarea, Select, Checkbox,
   Radio, Switch, Badge, Card, Tabs, Accordion, Dialog, Toast, charts,
   SplitText, MediaReveal, Counter, Marquee, HeroVideo, SoundToggle,
   SmoothScroll) and whole page blocks in `app/web/components/blocks/`
   (SiteNav, Hero, LogoMarquee, FeatureGrid, Showcase, Stats,
   Testimonials, Pricing, Faq, CtaBand, SiteFooter, AuthSplit, AppShell,
   StatCard, DataTable, ActivityFeed). Their look is ONE recipe word per
   component in `app/web/constants/design.config.ts` (button: roll | fill
   | sharp | glass | soft | arrow, input: outlined | filled | underline |
   glass, and so on), styled in `app/web/app/kit.css`. To change how every
   button moves, change the recipe, not the button. Browse every piece at
   `/components`. Only for something the kit truly lacks, add a shadcn/ui
   component (`npx shadcn@latest add <component>`) and style it with the
   kit's classes and tokens.
2. **The floor already ships a real, LOADED type pairing** - Fraunces
   (display) + Hanken Grotesk (body) via `next/font` in
   `app/web/app/layout.tsx`, exposed as `font-display` / `font-sans`. Set
   display type big, tight and LIGHT (the kit's `k-display` / `k-h1` /
   `k-h2` classes: fluid clamp sizes, -0.045em tracking, weight 300-500),
   never `font-bold text-5xl`. Keep the pairing, or rebrand DELIBERATELY (swap the faces in `layout.tsx` + the fallbacks in
   `constants/branding/typography.ts`, same commit). **Banned, always:
   `Inter`, `Roboto`, `Arial`, `system-ui`, `Space Grotesk` and other generic
   defaults** - never revert to them. A characterful display face + a clean,
   readable text face, always actually loaded.
3. **Color is a SYSTEM, not ad-hoc hexes.** The runtime theme is the CSS
   variables in `app/web/app/globals.css` (`:root` light + `.dark`), surfaced
   as Tailwind classes (`bg-background`, `text-foreground`, `text-primary`,
   `border-border`, …). Style from those - never hardcode hexes. Rebrand by
   editing those variables + `constants/branding/colors.ts` +
   `DESIGN_SYSTEM.md` together. Cohesive palette, real contrast, intentional
   (sparing) accent use.
4. **Motion + interaction are required, not optional.** Headlines reveal
   with `SplitText` (masked words rising, the award-site signature), media
   with `MediaReveal` (clip-path open + counter-scale), numbers with
   `Counter`, blocks with `Reveal`. Marketing pages mount `SmoothScroll`
   once. Every kit piece already honors `prefers-reduced-motion`.
   **AI media is part of every homepage, not an extra:** a hero loop from
   `GenerateSiteVideoTool` (8s, a slow camera move in the brand's imagery
   style, no text in frame; collect it with `GetSiteVideoTool`) rendered
   with `<HeroVideo src poster>`, stills from `GenerateMarketingImageTool`
   for the poster, showcase and sign-in panel, and an ambient bed from
   `GenerateSiteSoundTool` behind the hero's `<SoundToggle>` (never
   autoplayed). An empty image slot or a flat gradient where footage
   belongs is not done.
5. **Deliberate space + hierarchy.** A real grid, generous rhythm, strong
   typographic scale. Composition is a feature. **Start every surface from
   `design/library/INDEX.md`:** look at the real-product screenshots for the
   pattern and the design system's example product BEFORE building, and
   compare side by side after (research-ui-references skill).
6. **Two modes - match the surface:**
   - **Marketing / landing / brand pages** → bold, expressive, editorial;
     make a statement.
     Use the effects layer (`components/fx`: PointReveal, WaveReveal,
     ScreenWave, HorizontalScroll, ShaderGradient, DistortImage, Magnetic,
     Cursor, ScrambleText, StackCards, UI sound): every marketing page uses
     at least three, chosen for the story (`design/library/EFFECTS.md`).
     A static stack of centered sections is not done.
   - **Product / app / dashboards / data UIs** → restraint, consistency,
     legibility; clarity beats decoration. Don't over-style data. The
     measured rules (`design/library/APP_UI.md`): page title 20-24px, never
     above 30px; 14px for body, table cells, nav and buttons; 3-4 text sizes
     per screen; controls 32-36px tall; sidebar ~256px; content flat on the
     page with 1px dividers (cards only for stat tiles and settings
     sections); one primary action per view; tabular figures for numbers;
     no floating button over content; nothing marketing-sized inside the
     app.
7. **The bar is awwwards-winner quality, not "fine."** If a reference site
   would sharpen the direction, run `extract-design-system` on it first.
8. **Verify before done:** open `/brand` to confirm the system holds, and do
   a quick accessibility/quality pass (contrast, focus states, keyboard,
   responsive). Check the REAL pages like a visitor (screenshot-ui: desktop
   and phone, the mode the site opens in). Builds run on Opus. A separate
   reviewer judges the deployed site against the design system's example
   product and the library before the project counts as built; anything
   overlapping, clipped, off-system or generic comes back as a fix list.
9. **Read the craft rulebooks for every UI task, design or build.** The
   kit and the design system decide WHAT the product looks like; these
   skills decide how well it is made. They never change fonts, colors or
   recipes.
   - Before any UI edit: `impeccable` (its quality floor, then the
     reference for the work at hand: type, layout, color, states,
     responsive, polish).
   - Before any page a visitor sees: `design-taste` (the kind of business
     decides what leads the page; write all copy first, by its copy rules;
     run its checklist against the screenshots).
   - Before any motion or interaction: `emil-design-eng`, then `animate`
     to build it, `choreograph` when several things move together,
     `gestures` for drag and swipe, and `review-animations` before
     reporting. The Expo app uses `animate-expo`; a web app used on a
     phone uses `mobile-native`.
   - Before reporting any component or screen done: `break-ui` (worst-case
     names, counts and empty data), then `impeccable`'s polish reference.
   Sources and licences: `.claude/skills/THIRD_PARTY_SKILLS.md`.

## Marketing routing

`marketing/README.md` is the marketing system's contract - campaigns,
context, SOPs. Route marketing work by shape:

| Task | Route |
|---|---|
| Research / sentiment / competitor scan | `marketing-researcher` agent (skills: analyze-audience-sentiment, analyze-reference-site) |
| Writing a post / thread / email / repurposing | `content-creator` agent (skills: generate-social-post, repurpose-content, compose-outbound-email) |
| Any visual asset | `creative-designer` agent (skill: generate-marketing-image) |
| Reports / KPIs / funnels | `data-analyst` agent (skills: marketing-report, log-metric) |
| New campaign / launch push | `create-marketing-campaign` skill directly (it orchestrates the rest) |
| Strategy from scratch | `go-to-market-planner` skill directly |
| Pitch / fundraising / sales deck | `create-pitch-deck` skill directly (brand-grounded slides.json → .pptx + live `/assets/pitch/<slug>` preview) |
| UGC / marketing VIDEO | `higgsfield-content-factory` skill (requires the user's Higgsfield connection; batches are approval-gated) |

Use an agent when the task needs synthesis across sources (research,
analysis, multi-piece campaigns); call the skill directly for a
single executional deliverable. Always read
`marketing/context/audience.md` + the active campaign's
`campaign.md` before producing anything user-facing. Approval rules
(contract invariant #3) hold everywhere: organic posts in an active
campaign are standing-approved; outbound email and paid spend never
ship without an explicit user approval.
