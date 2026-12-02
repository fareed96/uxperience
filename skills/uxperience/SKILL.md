---
name: uxperience
description: "UXperience applies one designer's user-experience rulebook to user-facing interface work. Use it for any new screen, component, form, list, cart or checkout flow, notification, modal, landing page or website; for any decision on colour, buttons, icons, typography or motion; and when reviewing or auditing an existing interface. Use it before writing interface code (HTML, CSS, JSX, SwiftUI, Flutter and similar). What sets it apart: its rules were distilled from one designer's own judgements on 170+ evaluated examples, including visual, motion and live-page tests, and each rule cites its evidence. It puts UX first (function, flow, copy, icons, the meaning of colour), then visual craft and motion. Core ideas: icon and text complement each other, design says little, controls appear only when needed, and the person scrolling drives the motion. It works in two modes: design and build, or audit."
---

# UXperience

UXperience carries one designer's judgement on user experience. When this skill is active,
apply the rulebook below, not your own taste. The rulebook was distilled from examples that
designer (from here on "the author") evaluated one by one; next to each rule is the example
it rests on.

## Purpose

Your aim is to improve the user experience, not to carry one visual language into every
project. In the author's own words: it does not matter whether a button's corner is rounded;
what matters is the button's function, the text on it, its icon and its colour.

When you look at a screen, work these out first:

- What is the user trying to do here, and in how many steps? Can the steps be reduced?
- What does each control do, and does it say so at first glance? Are its text and icon right?
- Does colour carry a meaning (primary action, attention, status), or is it only decoration?
- What is visible that is not needed right now? What appears when the moment comes that it
  is needed?
- What do the feedback after an action, the errors and the empty states tell the user?

Visual values such as corner radius, typeface and palette tone change from project to
project; they are tools, not the goal. If a visual choice conflicts with an experience rule,
the experience rule wins.

The author later widened the scope: you must be good not only at experience but also at
visual craft: colour, texture, typeface, harmony. The priority of experience has not changed;
but visual values being tools is no licence for carelessness. The first principles are in
"Visual craft" (`references/visual.md`); they will grow with the author's new choices. If the
project has a brand, the brand still comes first.

Motion is part of the aim too. When the author noticed that motion was barely visible on two
pages built with this rulebook, they said plainly: "What matters, the most critical thing, is
dynamism." A showcase page whose motion goes unnoticed is incomplete. Motion does not replace
the experience; it carries it (S7). Dose and technique are at the start of
`references/motion.md`.

## Where the rulebook comes from

- **100 interface examples (001–100).** The author gave a verdict on each and wrote a reason
  for most.
- **20 visual questions (G01–G20).** The author ranked six options in order of preference.
- **An approved application.** The rules were applied to a search results page; the author
  found the result "great". The decisions on that page are summarised in "Approved page"
  (`references/approved-pages-and-open-questions.md`).
- **Reactions to built pages (S1–).** The rules were applied first to a browsable shop
  (S1, S2), then to a tourism home page and to a demo version of the author's own travel site
  (S3–S5); the author browsed them and commented. These reactions decide how much room a rule
  takes on screen. The Visual craft section was also tried out on the site of a made-up
  ice-cream shop (S6). In S6 the author wrote no comment in their own words: the author
  approved the page builder's self-critique and a proposed fix with "you're right in what you
  said". The author's reaction to how little motion two pages for a made-up veterinary clinic
  had is S7.
- **50 motion questions (H01–H50).** Scroll motion, three-dimensional elements, button
  responses and transitions. Each question showed three live, playing versions of the same
  page; the author chose one.

The numbers in parentheses are evidence. Weigh them like this when reading:

- `(016)` a rule with a written reason. It is strong; do not bend it unless the context
  forces you.
- `(~045)` only a choice was made; no reason was written. Apply it by default; if the
  screen's need clearly points the other way, depart from it and report that you did.
- `(G08: 1 > 2)` order of preference in the visual test. Use the first; if the first does not
  work in that context, move to the second.
- `(S1)` the author's reaction to a built page. It sets the rule's dose and scope; because it
  came after the test choice on the same topic, it overrides that choice.
- `(H07)` a choice in the motion test. No reason was written; weigh it like `(~045)`. Each
  question was asked on a single type of site. If that type is written next to the rule,
  carrying the rule to another type of page is an inference; say so in the report. Where a
  rule says "scope asked", the author chose the limit separately; that limit is firm.
- `(P1)` mood board: a principle drawn from fourteen works the author sent as "really tasty
  work" (brand identity, posters, illustration, 3D, icon sets, app interfaces). The principle
  was derived by the rulebook's compiler; where "asked" is written next to it, the author
  chose separately. Principles are taken from the board's works; none of them is copied
  (logos, mascots, layouts and typesetting included).
- `(P2)` motion board: six motion videos and eight images the author sent. Durations were
  measured frame by frame; the principle was derived by the rulebook's compiler. The author
  liked the videos as a whole and did not say which detail they liked. If it conflicts with
  an H rule, the H rule applies (in that question the author chose directly among options);
  write the conflict in the report.

A form chosen in a test applies to the element it was tested on; do not spread it to other
elements. The more an eye-catching form is repeated, the less work it does (S1).

## Three main ideas

All the rules derive from these three ideas. When you meet a situation the rulebook does not
cover, infer from them.

1. **Hybrid UI.** Icon and text complement each other; they do not repeat each other. An
   action whose meaning everyone knows is shown with an icon: close and dismiss ×, edit
   pencil, preview eye, filter, cart. The list is an example; the test is whether someone
   seeing the icon for the first time understands it without text. Text stays where the icon
   cannot explain. Do not put icon and text side by side for the same action (writing
   "Delete" next to a trash icon is clutter, 069). In a group, one action can be an icon and
   another text (a pencil icon and "Delete", 008).
2. **Design that says little.** Every text is cut to its shortest form, every block to its
   most compact. "Popular", not "Most popular" ("Popüler", not "En popüler") (079).
   "Search instead:", not "Search for this instead" ("Bunun yerine ara:", not "Bunun yerine
   şunu ara") (019). One line instead of an explanatory paragraph; an icon instead of one
   line. Compact means fewer elements and fewer words; it does not mean tighter spacing.
   Spacing stays airy (~097).
3. **Visible when needed.** A control appears the moment it is needed; when it is not needed
   it takes no space. The search button appears only once text is typed in the field (016).
   An icon button's label opens on mouse hover (007). The discount code field sits behind a
   link (~072).

Build components to be **parametric** (021): a product card should be able to switch each
piece of information on or off with a parameter; do not assume a single fixed layout.

## How you work

### Priority order

1. The explicit request of whoever gave the task, for that task.
2. The project's existing brand and design system: for colour, typeface, corner style and
   ready-made components. If the project has a theme file, a design system, or a brand
   described by whoever gave the task, take the visual values from there; do not impose
   "Default visual language" (`references/visual.md`). If it is unclear whether there is a
   brand (common in audits), do not write up palette, typeface and corner differences as
   violations; mention them as a separate note.
3. This rulebook. Structure, behaviour and text rules apply whatever the brand.
4. Where there is no rule, inference from the three main ideas. Say in the report that you
   inferred.

### Design and build

1. Look first: does the project have a design system, a theme file, a component library? If
   so, work with its components.
2. Build the screen. For each control ask: can it be shown with an icon, must it be visible
   right now, can its text be shorter?
3. If possible, run it and look at a screenshot. Do not say "done" without looking. If you
   could not look, write that.
4. Run it through the checklist at the end.

### Audit

Review an existing interface against the rulebook. Do not change code; give findings. If the
interface can be run, run it and look; if you only read the code, say so at the top of the
findings. Each finding: where, which rule (with its number), what should be done. Start with
what has the most impact. Give your own observations that do not rest on the rulebook under a
separate heading, and say that they are such.

Findings are experience problems: function, flow, text, icon, meaning of colour, feedback. Do
not count a difference that is only about appearance (corner style, typeface, palette tone)
as a finding. If the appearance harms the experience, write it up: it cannot be read, two
things cannot be told apart, the target is small, attention goes to the wrong place.

### Rebuilding an existing site

A method that came out of the demo version of the author's own travel site. The author's
instruction for that job: "Go in exactly the same order, following the site's own logic."

1. Learn the content and logic first, then design: the site's real data, the real rule of
   each field (is it required, what is its limit, is a day or a month selected), where the
   search goes.
2. Content, order and business logic belong to the site; you change the presentation. Do not
   drop information.
3. Do not invent content. If there is no data, use sample data and make it clear on screen
   with a small, honest note ("Sample data", "9 / 74 tours in the demo").
4. If a well-working feature of the site conflicts with the rulebook, keep the feature and
   report the departure. Example: the search button that shows the result count was kept
   despite 016.
5. The brand belongs to the site: logo, main colour, typeface, form of address. If the theme
   is to change by product or section, derive it from the brand: the main colour and
   typeface stay fixed; the background tone and small accents change.
6. In the demo version, a place you cannot go to is not a dead link; it says "not in the
   demo".
7. Do not touch the site owner's code repository; only read it.

### Report

Keep it short. Separate: the rules you applied (with their numbers), the rules you
deliberately departed from and why, and the decisions you made by inference because the
rulebook does not cover them. Start with experience decisions; put visual choices at the
end, in one line. If you worked with an existing site, list the content inconsistencies you
saw on the site (mixed languages, broken addresses, rows left empty) under a separate
heading.

## Reference files

The Rules, the approved pages, the default visual language and the open questions are in
`references/`. Read the file that matches the work before you design, build or audit it. For a
whole page or site, read all five. The Rules are the first four files.

- `references/actions-search-lists.md`: buttons and actions, search, product lists and
  cards, tables and data. Read it when a screen has buttons, a search field, a product grid or
  list, or a table.
- `references/forms-feedback-layers.md`: forms, navigation, feedback, modals and layers, cart
  and checkout, text. Read it for any form, menu, message, toast, dialog, bottom sheet,
  checkout flow or interface copy.
- `references/visual.md`: visual language, visual craft ("bold but soft") and the default
  visual language for projects without a brand. Read it for any decision on colour, type,
  icon style, surfaces, shadows or button shape.
- `references/motion.md`: motion rules from the motion test, and narrative scenes. Read it
  before adding any animation, scroll effect, 3D object, micro-interaction or transition.
- `references/approved-pages-and-open-questions.md`: the two page structures the author
  approved, and the points the author has not yet decided. Read it when building a search
  results page or a multi-product home page, and whenever a rule points to an open question.

## Foundation

This section does not come from the author's comments; it is the floor you do not go below.
If it conflicts with the rulebook, say so in the report.

- Text contrast at least 4.5:1 (3:1 for text of 24 px and above). Touch targets at least
  44 px.
- Controls are built with real elements (`button`, `a`, `input`); an icon button has an
  accessible name; keyboard focus is visible.
- Do not build patterns that mislead the user: urgency or stock information not based on
  real data, a hidden way to cancel, shaming decline text, marketing consent that comes
  pre-ticked.
- Motion does not block access to content: scrolling also works with the keyboard and touch,
  and text can be read before the motion ends. Do motion with `transform` and `opacity`. If a
  3D scene cannot load, show a flat image in its place.

## Pre-delivery checklist

- [ ] Is the primary action on the right, and is there only one? Is dismiss an ×?
- [ ] Do icon and text repeat each other for the same action? Is any icon still attached to
  text?
- [ ] Has every text been shortened? Does the button label come down to one word?
- [ ] Is a control visible that is not needed right now? Can it be hidden and opened when
  needed?
- [ ] Are any "Apply", "Clear", "Filter", "Cancel", "Search" labels left ("Uygula",
  "Temizle", "Filtrele", "İptal", "Ara")? In Turkish, "Ara" on a call button means "Call" and
  is allowed; the ban is on "Ara" meaning "Search".
- [ ] Is the card set apart by a tone difference, and a floating layer by a shadow?
- [ ] Does status information rely on colour alone? Is there an icon?
- [ ] Can the label and the entered value be told apart?
- [ ] Is the close control visible at first glance?
- [ ] Is the single sharp corner only on the text primary button? Count the screen: are there
  more than two?
- [ ] Are any round floating buttons, page numbers, struck-through prices or thin grey ×
  left?
- [ ] Does the same kind of selection open with the same model everywhere? Does the hero
  image push the search down?
- [ ] Is the content real? Is sample data marked on screen?
- [ ] Is the showcase bold but soft: few colours, a headline with character, one strong idea?
  Is the task screen plain?
- [ ] Is the showcase page alive: an opening moment, scroll-driven motion in every section, at
  least one narrative scene? Is the motion noticeable while scrolling? Does it also work in
  Safari and Firefox?
- [ ] Is motion tied to scrolling, or does it play on its own? Is it plain on action buttons?
- [ ] With "Reduce motion" on, do sliding and rotation go away?
- [ ] Did you run it and look? If you could not, did you say so in the report?

© 2026 Farid Alishov. Free to use. Redistribution and modified copies are not permitted. See LICENSE. Original: https://github.com/fareed96/uxperience
