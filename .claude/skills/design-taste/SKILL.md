---
name: design-taste
description: "The anti-generic check for any page a visitor sees: landing, marketing, pricing, product, shop, booking or company pages. Use BEFORE writing the page (the kind of business decides what leads it, and all copy is written first) and AFTER building it (the checklist that separates a professional company site from the 'AI-made' look). Also use whenever the owner says a page looks generic, templated or AI-made."
license: MIT
metadata: {"openclaw":{"emoji":"🎯"}}
---

# design-taste - a page made for this business, not from a template

Adapted from Leon Lin's taste-skill (MIT). This copy carries the judgment
and the copy rules only. The original's own starter kit, dealers, checker
and finish gate are NOT installed here: this repository already has a kit
(`app/web/components`), a design system and a review gate, and they stay
in charge. Fonts, colors and component recipes come from the design
system; this skill decides what the page says, what it shows and what it
refuses.

The bar: the website a good company would ship. It says plainly what is
sold, shows the real thing on every screen, and looks made for this one
business.

## 1. The kind of business decides what leads the page

Write the kind on the first line of your plan for the page.

| The business | Kind | What leads the page |
|---|---|---|
| App, SaaS, AI or developer tool | software | Its own UI at true size, showing the real thing it works on. Never a generic dashboard. |
| A game | gaming | Its name, its world as full-bleed art, a launch line. |
| Hardware or a tech device | tech | Photographs of the device whole and in use, then its parts close up. |
| Any other physical product or brand | product | The product big and whole, a different picture in each section, every headline promise pictured. |
| People are hired: clinic, law firm, agency, studio, trade | service | The people, the rooms and the work. |
| People come to it: cafe, bakery, hotel, shop, gym | place | Photographs first and many of them, the visit details on the second screen, then the offer and booking. |

How that maps onto this repository's kit and media tools:

- **Software, gaming, tech:** the shader and scene effects in
  `components/fx` fit here (ShaderGradient, PointReveal, ScreenWave,
  ScrambleText). Show the product's real screens from the storyboard,
  never an invented one.
- **Product, service, place:** choose the photo-led and type-led pieces
  (MediaReveal, HorizontalScroll, StackCards, DistortImage, SplitText) and
  flat grounds. A local cafe gets pictures of the cafe, never a shader.
  Imagery comes from the business's own pictures first, then the image
  tools in the brand's imagery direction.
- **One subject never carries the whole page.** The hero subject appears
  whole in the hero and at most two more sections; the rest show it in
  use, its parts, its people or its place.

## 2. Write all the copy before any layout

Read, in this order, before the first sentence:

1. [references/copy.md](references/copy.md): the five rules every page keeps.
2. [references/copy-voice.md](references/copy-voice.md): the fact sheet, the voice card, the device budget.
3. [references/copy-registers.md](references/copy-registers.md): the voices to choose from, by trade.
4. [references/copy-moves.md](references/copy-moves.md): the move for each part of the page.
5. [references/copy-tells.md](references/copy-tells.md): what gives model-written copy away, and the fix for each.

The short version:

- The h1 names the category and who it is for or where, in 2 to 8 words.
  Never a riddle, a mood or a slogan.
- The first screen holds one hard fact: a number, a place, a price or a date.
- Every heading has a noun that names a real thing.
- Buttons are a verb plus what the visitor gets ("Book a room", "Start a
  free trial"). Never "Learn more", "Discover" or "Explore".
- One main action, worded the same everywhere it appears.
- Nothing is invented: no made-up reviews, customers, figures, hours or
  prices. A missing fact is left off and asked for in the project thread.

## 3. House rules for the build

1. **Say what is sold on the first screen**, and let the hero stand alone
   there with its main button inside it.
2. **One idea per section, one section per screen** on a desktop: no
   second section's heading peeking in, nothing half empty.
3. **Equal left and right edges.** Every block sits on the page's wrap or
   the grid's columns. Nothing drifts out to one side, and nothing scrolls
   sideways on a phone.
4. **Every visual draws** at 1440, 1024, 768 and 390 wide. An empty frame,
   a flat gradient where a picture belongs, or a broken image is not done.
5. **No caption under a picture** explaining or apologising for it.
6. **Every control answers the pointer:** buttons step on hover and press
   on click, linked cards lift slightly, photographs zoom gently inside
   their frame, underlines draw. Nothing tilts. No carousel on a timer.
7. **One entrance, not a fade on everything.** The hero enters once on
   load; one or two authored moments per page. Never the same fade-in on
   every card and section, never parallax on text, never scroll-jacking.
8. **Real icons in one family.** A known product's real logo, never a
   drawn look-alike; never emoji standing in for icons.
9. **One system:** one button pair, one card style, one radius scale, one
   link look, boxes at most two deep.

## 4. The checklist, read against the screenshots

Run `screenshot-ui` on the real page at desktop and phone, then read every
shot against this list and fix what fails before reporting:

- **First screen:** what is sold, for whom or where, one hard fact, the
  main action visible.
- **Sections:** each one screen or two, heading first, nothing sparse.
- **Edges:** equal on both sides, nothing spilling, no sideways scroll.
- **Visuals:** every one draws at every width; none repeats.
- **The right things for the kind:** the subject itself shows, at size.
- **Motion:** controls answer; the hero enters once; under reduced motion
  everything rests and nothing stays hidden.
- **Keyboard and head:** every control named, alt text on pictures,
  visible labels, headings one level at a time, a visible focus ring,
  page title, description and share image set.
- **Phone:** one column at 390, buttons full width, tap targets 44px tall,
  nothing lying on anything else, nothing past the screen at 320.
- **Copy:** read it aloud. No slop word, no stock line, no device used as
  a habit (`references/copy-tells.md`).
- **Your eyes:** beside a site like figma.com or x.ai it reads as a
  professional company site. Nothing tilted, staggered, cut or overlapping.

## 5. Never

- A card, row or tile that fades in on scroll, on every section.
- A stock photograph passed off as this business's product, people or
  place; a product page that never shows the product.
- Invented reviews, quotes, customers or figures.
- The purple-to-blue gradient default, unless the business's own design
  system is purple.
- Copying a reference site's code, words, pictures or signature effect.
  Study how it is made; build this business's own.
