---
name: impeccable
description: "The craft rulebook for any UI work: typography, spacing and layout, color, motion, responsive behavior, states, UX copy, and the final polish and audit passes. Read the quality floor before EVERY UI edit, and the matching reference when you typeset, lay out, colorize, animate, harden, adapt, polish, audit or critique a page, screen or component (web or the Expo app)."
license: Apache 2.0
metadata: {"openclaw":{"emoji":"✨"}}
---

# impeccable - the craft rulebook

Adapted from Paul Bakaus's Impeccable (Apache-2.0). This copy carries the
written guidance only. The original's command line tool, hooks and live
browser mode are NOT installed here, so every "look at the render" step
runs through this repository's own `screenshot-ui` skill, and every
"review" step through `review-product-design`.

Work as an award-winning design director would: production-grade code, a
clear point of view, and craft in the details nobody asked for.

## What wins when rules disagree

1. The owner's words and the approved plan.
2. The business's design system (`docs/branding/DESIGN_SYSTEM.md`,
   `GetDesignSystemTool`, `app/web/constants/design.config.ts`) and the
   Design Law in `CLAUDE.md`. Fonts, colors, radii and the kit's recipes
   come from there, never from this skill.
3. The prebuilt kit (`app/web/components/ui`, `blocks`, `fx`): compose it,
   never hand-roll what it already has.
4. This rulebook, for everything those leave open: how type is set, how
   space is spent, how motion behaves, what states exist, how copy reads.

Where a reference says DESIGN.md, read `docs/branding/DESIGN_SYSTEM.md`.
Where it says PRODUCT.md, read `brand/positioning/` and `plans/`.

## Before any UI edit

Read [reference/craft-floor.md](reference/craft-floor.md), including for a
small refinement. It holds the quality floor (contrast, depth, spacing,
type, motion, states, the browser surfaces models forget) and the list of
habits to refuse (identical icon cards, the hero-metric template, kickers
above headings, gradient text, decorative glass, one-sided accent bars).
Then build, and check the floor against the `screenshot-ui` shots at
desktop and phone, in one look per round.

## Modes: what success looks like on this surface

- **Persuade:** the visitor decides and acts. Landing, marketing, pricing.
  Bold, distinct, committed. [reference/mode-persuade.md](reference/mode-persuade.md)
- **Operate:** the visitor completes a task. App screens, dashboards,
  settings. Precision and restraint; brand lives in the details.
  [reference/mode-operate.md](reference/mode-operate.md), [reference/operate.md](reference/operate.md)
- **Read:** the visitor understands something. Docs, articles, help.
  [reference/mode-read.md](reference/mode-read.md)

Choose the mode from the surface, not the product: a tool's landing page is
still Persuade, and its settings screen is still Operate.

## Which reference to read

| Doing this | Read |
|---|---|
| Planning a screen's UX before code | [reference/shape.md](reference/shape.md) |
| Type hierarchy, sizes, measure, line breaks | [reference/typeset.md](reference/typeset.md) |
| Spacing, rhythm, grid, visual hierarchy | [reference/layout.md](reference/layout.md) |
| Using the palette well (never choosing a new one) | [reference/colorize.md](reference/colorize.md) |
| Adding or fixing motion | [reference/animate.md](reference/animate.md), then the `animate` and `review-animations` skills |
| Empty, loading, error states, long content, edge cases | [reference/harden.md](reference/harden.md), then the `break-ui` skill |
| Phone, tablet and desktop behavior | [reference/adapt.md](reference/adapt.md) (Expo app: [reference/adapt.native.md](reference/adapt.native.md)) |
| Labels, buttons, errors, microcopy | [reference/clarify.md](reference/clarify.md), then the `design-taste` skill's copy references |
| First-run flows and empty states | [reference/onboard.md](reference/onboard.md) |
| The page feels bland | [reference/bolder.md](reference/bolder.md), [reference/delight.md](reference/delight.md), [reference/overdrive.md](reference/overdrive.md) |
| The page feels loud or busy | [reference/quieter.md](reference/quieter.md), [reference/distill.md](reference/distill.md) |
| UI is slow or janky | [reference/optimize.md](reference/optimize.md), then the `animation-performance` skill |
| The final pass before reporting done | [reference/polish.md](reference/polish.md) |
| A technical quality check (accessibility, performance, responsive) | [reference/audit.md](reference/audit.md) (Expo app: [reference/audit.native.md](reference/audit.native.md)) |
| Scoring a design in a review | [reference/critique-rubric.md](reference/critique-rubric.md) |
| The Expo app on iOS or Android | [reference/ios.md](reference/ios.md), [reference/android.md](reference/android.md) |

## Always

- Finish the job: every state, every breakpoint, real copy. No hedging.
- Verify by looking at the rendered result at the sizes it ships at, and
  batch the checks: fix everything one look shows before looking again.
- Refinement keeps the identity, behavior and copy outside the scope. A
  new look goes through the `apply-design-system` skill, never through a
  polish pass.
