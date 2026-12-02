# Visual language and craft

This file holds the visual language rules, the visual craft principles ("bold but soft") and the default visual language for projects without a brand.

## Visual language

- A card is set apart from the background by a background tone, not by a shadow or border
  (~096).
- A layer that opens over the content (menu, dropdown panel) is set apart by a soft, wide
  shadow; second choice a dark panel (G19: 1 > 2).
- One main colour, the rest neutral (~098). A second colour is used for small accents (G02).
  This is the rule for task screens; in showcase sections the palette can widen (see Visual
  craft below).
- In typography, title, price, description and note are clearly tiered (~095).
- Spacing is airy; a list row is around 48 px (~097).
- An inline link is both coloured and underlined (~099).
- Secondary text is from the light grey family (~094), but without going below the
  legibility floor in Foundation (in `SKILL.md`).
- Icons have a bold stroke: about 2.5 px stroke on a 24 px grid (1.5 px counts as thin).
  Second choice filled (G15: 1 > 2).
- The primary button's surface is a flat fill; second choice a soft tint. No shadow,
  gradient, outline only or 3D look on the primary button (G09: 1 > 2). The secondary button
  and the destructive confirm button can be outlined (002, 003).

## Visual craft

The author's direction in one sentence: **"Be bold but soft."** The author did not say this
for interfaces only: "These aren't just UX UI; it's my view in every kind of design work:
mobile games, 3D models, colour." (P1)

The rulebook's compiler reads the sentence like this (the reading is the compiler's own):

- **Bold:** saturated, flat fields of colour; huge type with character; clear, chunky shapes;
  a decisive idea. A timid grey page is not bold.
- **Soft:** a harmonious, limited palette; large rounded corners; matte surfaces; warmth and
  playfulness. Neon, harsh black-and-white contrast, and sharp, aggressive shapes are not
  soft.

**Dose.** Bold in the showcase, plain on task screens (P1, asked). In promotional sections,
huge type, colour fields and texture are free to use; task screens such as search, forms,
lists and checkout stay calm. This is the same limit as the one set for motion.

**Colour** (P1)
- The palette is limited: three to six colours. Colours are used as flat fills; gradients and
  shadows are few.
- A common set-up: one dominant colour, one light and warm colour, and one counter colour.
  Example: reds, cream and a single dark petrol.
- The same layout repeated in different colours becomes a system (the same cover in red, blue
  and green). A theme that changes by product or section is the interface equivalent of this.
- A dark or black background can carry flat primary colours.
- Neutrals are chosen per project (P1, asked): warm neutrals (ivory, cream, warm grey) in a
  warm palette, cool neutrals in a cool palette. Look at the palette's temperature; do not
  default to pure white and cool grey without thinking.

**Type**
- A headline face with character, a plain body (P1, asked). Each project gets a headline
  typeface that has character and suits the subject; it can be a serif. Body and interface
  text are set in a plain sans-serif. This replaces the "one family, no serif headlines"
  choice in G20.
- Letters can be images: huge size, tight spacing, texture or an image set inside the letters
  (P1).
- Do not pick the headline typeface at random: it should come from the subject's world (a
  restaurant and a bank do not carry the same type).

**Texture and material** (P1)
- Surfaces are flat but not dead: paper grain, halftone dots, photos reduced to one or two
  colours.
- Tie photos together with a shared colour treatment; do not leave each one in its own
  colours.
- 3D objects are matte and clay-like, at toy scale; on a warm neutral stage each object is a
  single colour. See Open questions 13 in `approved-pages-and-open-questions.md`.

**Shape and playfulness** (P1)
- Shapes are chunky and geometric: large radius, pill shape, solid surface.
- Give the brand a small motif and repeat it (a star, a flame). The motif is a signature, not
  decoration; the dose rule from S1 applies here too.
- Mascots, hand drawing and humour are used where they fit; in serious work (banking, health)
  their dose goes down.

**Not looking like AI work.** This is the author's product goal. What sets the board's works
apart is decisiveness: few colours, one strong idea, texture that feels handmade. Centring
everything, purple-blue gradients, the same shadowed card on every block, and meaningless
glow are the opposite of this.

Following this section's rules is not enough on its own; a page that follows the rules can
still fall into a familiar template (S6). In the first study, a cream background, pink and
pistachio, a plump italic headline and grain came together, and the result was the "retro
sweet shop" look so common today. After choosing the palette and type, stop and ask: have I
seen this combination on a hundred other sites? If so, break the template with at least one
decision that comes from the subject itself (background colour, kind of texture, layout); do
not spread grain and halftone over every surface to make it "look like print".

**Lessons from the built page** (S6)
- A huge numeral, stacked cards or an inverted middle card do not change the skeleton of a
  section made of three equal boxes. A card left empty inside is weak: build the section from
  the content, let each item take its own form, or shrink the card to the size of its content.
- 3D objects on the same page share the same level of craftsmanship. Next to a worked object,
  a plain cone or a plain stick looks primitive; do not put on stage an object you cannot
  work to that level.
- A drawing must read without explanation. If what it is cannot be understood at first glance
  (if a slice of ice cream is taken for a rainbow), redraw it or remove it.

## Default visual language (when the project has no brand)

This section is a starting point, not this skill's identity. The author does not want one
design language carried into every project. If the project has a brand, or whoever gave the
task has described a direction, follow it; otherwise start here. Two projects can look
different from each other; what does not change is the experience decisions in the Rules
(the rule reference files).

Split colour in two. The palette's tone is visual language and changes. The meaning colour
carries is an experience rule and does not change: the primary action stays in one colour,
discount and attention in a separate colour, status colour together with an icon.

```css
/* Palette 1: Charcoal and lemon (G04 first choice) */
--bg:#FFFFFF; --card:#F3F3F3; --text:#1A1A1A; --text-secondary:#666666;
--main:#1A1A1A; --accent:#D8F34A; /* dark text on top of the accent */

/* Palette 2: Steel navy (G04 second choice; navy tone G01) */
--main:#2B3F63;
--accent:#7FD8B6; /* mint; then #BFDDF7 cloud blue, then #E6B43C mustard (G02) */

/* Shared by both palettes */
--card:#F3F3F3;      /* neutral grey; then cream background #FBF8F2 with card #F1ECE2, then #EDF2F9 (G03). Choose by the palette's temperature (P1) */
--attention:#C2410C; /* discount and attention: brick orange; then dark text on a yellow #FFD84D background (G05) */
--info:#1D4ED8; --success:#15803D; --warning:#B45309; --error:#B91C1C; /* icons only */

/* Dark theme (G07): neutral dark grey; then warm charcoal #1C1917, then navy black #0E1324. No pure black. */
--bg:#18191B; --card:#242528; --text:#EDEFF5; --text-secondary:#A3A9B8;
```

- **Button shape:** fully rounded but with one sharp corner:
  `border-radius: 22px 22px 22px 4px` (at 44 px height, sharp corner bottom left). Second
  choice 6 px. A pill with all four corners rounded, 12 px, 0 px and a cut corner were not
  chosen (G08: 1 > 2).
- **The single sharp corner is a signature and is used sparingly.** The author likes the
  shape; but of the version spread over every button, icon button, step icon, segmented
  selector and empty-state box, the author said "it's been used far too much, it's an
  eyesore" (S1). Scope:
  - Use it only on the **text primary button**: the view's main step ("Add", "Buy", "Pay").
    At most one per view (page, window, drawer); never more than two visible on screen at
    once.
  - If the project has no logo of its own, it can echo once in the logo. Do not use it
    anywhere else.
  - Never use it on a repeated element (card, list row, table row).
  - Everything else stays calm. An icon button is a full circle; an icon button that opens
    on hover becomes a pill with four rounded corners when open. Secondary and outlined
    buttons, segmented selectors, chips and the action in a toast: pills with four rounded
    corners. Step indicators, empty-state icons, check icons and selected-state marks:
    circles.
- **Typeface:** body and interface text in Manrope. For headlines, choose a typeface with
  character that suits the subject (P1, asked); if you cannot find a suitable one, headlines
  stay in Manrope too. The order in G20 applies to body type: Manrope, then Inter, then
  DM Sans.
- **Layer shadow:** `0 18px 36px -10px rgba(20,26,51,.4), 0 2px 6px rgba(20,26,51,.1)`.
- **Labels on images:** discount with `--attention` fill and white text; shipping with
  `--main` fill and white text; rating with yellow fill and dark text; favourite in a white
  circle.

© 2026 Farid Alishov. Free to use. Redistribution and modified copies are not permitted. See LICENSE. Original: https://github.com/fareed96/uxperience
