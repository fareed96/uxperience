# Approved pages and open questions

This file holds the two page structures the author approved and the points the author has not yet decided.

## Approved page

How the rules come together on a search results page. The author approved this structure.
The page's colour and corner values predate the visual test; for visual values, "Default
visual language" in `visual.md` applies.

- **Top bar:** hamburger, logo, search box, three icon buttons (favourites, account, cart).
  No separate category row.
- **Search box:** inside it, the scope selector, a thin divider, the field, ×, voice search
  and, when there is text, a submit icon at the end.
- **Header:** the search term large, the result count beside it; below, "Search instead: …".
- **Filter row:** filter icon (with a badge for the number of active filters), chips (the
  selected one filled and with an ×, the others plain text), a clear-all × at the end; on the
  right, sort and view selection. On desktop, the filter icon opens and closes the side
  panel.
- **Card:** on the image, discount, favourite, shipping and rating. Below it, brand, one-line
  name, large price, under that "… TL in cart", and the cart icon on the right.
- **End of list:** no page numbers; a thin progress bar, "12 / 240" and skeletons of the
  cards about to load.
- **Added to cart:** a dark toast at bottom centre: check icon, "Added to cart",
  "Add 51 TL more, your shipping is free", ×.
- **Footer:** one line. The email field is underlined, with a submit button with an icon
  beside it.

**Second approved structure: a multi-product travel home page.** The author found the
template "nice" and the version applied to the author's own site "super". The skeleton below
is approved; most of the individual decisions inside it were not separately judged (see Open
questions 12 below).

- **Top:** an image, with the menu, logo and icon buttons over it. The search area
  half-overlaps the image (the author's request). The image is short; the search starts high
  up (S3).
- **Search area:** product tabs; each product has its own fields, with their real rules.
- **When the product changes**, the image at the top, the theme and the content below adapt
  to that product (the author's request). The fields are usable at once; the image changes in
  the background.
- **Selections** use a bottom sheet; search by typing is inside the sheet (S5).
- **Showcase:** the rows are not all laid out the same way; stacking cards in a few places
  (S4), and in the others a grid, a wide horizontal card or a sideways-scrolling row.
- **Motion:** in the search area, little enough not to delay the task; rich motion in the
  showcase, driven by the person scrolling.
- **Search results:** whatever the site's logic is. On the author's site it goes to a
  separate list view.

## Open questions

Points the author has not yet decided. Do not speak with certainty here; mark the solution
you chose as an "open question" in the report.

1. **Text field style.** None of the six styles shown was chosen (G17). Two things are known:
   a single underline is enough (093), and label and value cannot share the same style. Until
   then: an underlined field; label or placeholder small, medium weight and faded; the value
   larger and dark. When an empty and a filled field stand side by side, they must be told
   apart at first glance; a difference in colour tone alone is not enough, size or weight
   must change too.
2. **Default palette.** Among the ready-made palettes, charcoal and lemon was chosen first and
   navy second (G04); elsewhere the author mentions a navy button (003). If there is no brand,
   start with Palette 1; if navy is wanted, Palette 2.
3. **Dose of the single sharp corner.** The author found widespread use too much (S1). The
   "text primary button and logo only" scope, and making the other buttons pills, are not the
   author's words but an inference from that reaction. The author called the corrected page
   as a whole "really magnificent" (S2), and did not comment on the corner scope separately.
   In the visual test the second choice was a 6 px corner (G08); the pill was chosen because
   it belongs to the same family as the sharp-cornered button. Use soft corners on cards and
   fields.
4. **Logout in the user menu.** A logout icon next to the name was proposed instead of a
   separate "Log out" row, but the author is not sure (052).
5. **"Buy later".** Its version in the cart row was not liked; what should replace it was not
   described (069).
6. **Corner action.** The author's first idea was a folded page corner (010); once it was
   drawn, the author chose the edge tab (G14).
7. **Left to context.** Search placeholder text (012), grid or list (022), detail of the
   rating summary (029), multi-column menu (049), notification badge style (061), autosave or
   a Save button (062). There is no rule for these; decide by the screen.
8. **Discount not applied in the cart.** The author chose the "… TL in cart" form (023); how
   to show a discount that goes straight into the price was not tested. In that case do not
   give false information: write the discounted price large, and show the old price small and
   faded.
9. **Infinite-scroll list and footer.** As the list grows by itself (027), the links at the
   bottom of the page become hard to reach; the author has not decided this. Make sure the
   footer links can also be reached from the menu.
10. **Untested combinations in motion.** Arriving in sequence together with scroll-tied
    reveal (H02, H03); the word "Scroll" next to the arrow (H13); how the mouse-following
    object behaves on a touch screen (H21).
11. **Selection layer on wide screens.** The author praised the bottom sheet (S5); whether it
    should be the same on wide screens has been asked, and the answer is pending.
12. **Inferences not yet judged.** The author did not evaluate one by one most of the
    decisions made by inference on the three built pages (e.g. the calendar opening by itself
    once a place is chosen, favourites instead of a cart, place and date carrying over between
    products, the phone number sitting behind an icon, the sign-up window not appearing on
    opening). Do not count these as rules; if you reuse them, write them up as inferences in
    the report.
13. **Not asked in visual craft.** The board shows filled, chunky icons; the visual test chose
    bold-stroke icons (G15). On the board, 3D is mostly matte; the motion test chose a glossy
    surface (H28). In both cases the earlier choice stands; the author will be asked. The
    reading of the word "soft" is also the compiler's. On the first study page (S6), 3D was
    made matte, and because the brand's shape language was the circle, all buttons became
    pills and the single sharp corner was not used; the author gave no separate verdict on
    these two decisions. On the second board (P2), the 3D objects are glossy again (animal
    faces, key rings); the author may like both.
14. **Contradictions between the motion board and the test.** The videos have loops that run
    by themselves; the test chose scroll-tied motion (Tendency 1 in `motion.md`, H07). In the
    videos, a button fills like a progress bar and turns into a row; the test did not choose
    this (H33, H34). The assistant's response streams line by line after the three dots; the
    test chose having it all arrive at once (H49). For now, the drawings inside a narrative
    scene behave as in the videos, and real interface elements as in the test; the author will
    be asked.
15. **Ambiguities found on test pages.** On test pages built with this rulebook, the rules
    ran into each other or into their own scope at these points; the author has not yet given
    a verdict. If you meet one, make a choice and state it in the report:
    - The button while loading: 006 (the label turns into the action) conflicts with H33 (the
      label stays, a ring spins inside).
    - Does 037 (a date is typed in one field) also cover picking an appointment day?
    - When ~038 (four options go in a dropdown) meets S5 (the same kind of selection uses the
      same model), which wins?
    - Does ~032 (label inside the field) cover a floating label? How does it relate to G17?
    - When a sticky top bar holds a critical action such as an emergency line, how do H11 (the
      bar hides while scrolling down) and H18 (bottom bar) apply?
    - Does 040 (icons instead of numbers) apply to ordered instructions, or only to step
      indicators?
    - On a long one-page site, is the single sharp corner counted per page or per screen?
    - In a project without a brand, which comes first: the default palette or a palette drawn
      from the subject?
    - How does "primary action on the right" apply to a left-aligned hero?
    - When may G11's second choice (an icon at the end, in its own circle) be used?
    - Does S7's "motion in every section" include the form section? What is the minimum for
      motion to count as noticeable? Does motion without displacement (colour, opacity) count
      as dynamism?
    - Does H03 (stops when you stop) cover short scroll-triggered motions (a stamp landing, a
      pin dropping)?
    - How do the Foundation's "text can be read before the motion ends" and H04 (a headline
      that darkens word by word) fit together?
    - Does H50 also remove sticky stacking and background colour shifts?
    - Is a two-option switch a tab (~048) or a segmented control (009)?
    - Does a branded showcase page need a dark theme?

© 2026 Farid Alishov. Free to use. Redistribution and modified copies are not permitted. See LICENSE. Original: https://github.com/fareed96/uxperience
