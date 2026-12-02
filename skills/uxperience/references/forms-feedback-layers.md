# Forms, feedback and layers

This file holds the rules for forms, navigation, feedback, modals and layers, cart and checkout, and interface text.

## Forms

- The label sits inside the field, as a placeholder (~032).
- **The label or placeholder and the value the user typed cannot share the same style.** The
  author found this "dreadful" (G17). Separate them clearly by size, weight and colour.
- In a text field, a single underline is enough instead of a full box (093). See Open
  questions 1 in `approved-pages-and-open-questions.md`.
- An error is shown below the field it concerns (~033). Validation happens while typing
  (~041).
- Do not mark required fields; mark only the optional ones (~034).
- Password rules are listed from the start and ticked off while typing (~035).
- Row layout is mixed: one field in some rows, two fields in others (036).
- A date is asked for with a single text field; do not put an "example" line below it (037).
- Four options go in a dropdown (~038).
- A checkbox that must be accepted does not come pre-ticked (039).
- In a multi-step flow, the step indicator shows the step names; use icons instead of
  numbers, and let icon and text advance together (040).
- Help text is in plain view below the field, not behind an icon (~043).
- Social login buttons carry the brand's own icon (088).

## Navigation

- Many items and much text in the top menu is "chaos"; where the user is must be clear at
  every moment (044). The evaluated example had nine links and two buttons on one line.
- Default: category links sit behind the hamburger on desktop too (~046).
- The mobile bottom tab bar is icon only (~045).
- Use a breadcrumb; the last item is plain text (~047).
- Tabs are underlined, not pill-shaped (~048).
- In an admin panel, the sidebar is shown expanded, with icons and labels (~050).
- On mobile, the back button shows the name of the page you return to, not "Back" ("Geri")
  (~051).

## Feedback

- The toast appears at bottom centre (~053).
- The "Added to cart" ("Sepete eklendi") confirmation carries no details: product name,
  quantity, total and two buttons are too much (077). What remains: a check icon, "Added to
  cart", the shipping-threshold sentence if there is one, and ×. It closes by itself within a
  few seconds.
- The free-shipping threshold is one sentence: "Add X TL more, your shipping is free"
  ("X TL daha ekle, kargon ücretsiz") (076). Do not also put labels such as "Cart: … /
  Threshold: …" ("Sepet: … / Eşik: …") next to it.
- An error message shows no technical error code; if needed, it gives a support code. It is
  not chatty (054).
- An empty state guides, but says little (055).
- While loading, a skeleton of the content instead of a spinner (~056).
- In a long operation, show determinate progress; the remaining time goes in the bar itself,
  not on a separate line (059).
- For deletion, delete at once and offer undo instead of a confirmation dialog. The operation
  is not carried out in the background until the undo period has passed (060).
- If confirmation is really needed: a short question, "Yes" ("Evet") on the right, × on the
  left (063).
- A status indicator does not rely on colour alone; add an icon (084). Its form: neutral
  background, colour only in the icon; second choice a single colour and an icon
  (G06: 1 > 2).
- Summary cards have an icon; the user understands what the card is without reading the text
  (085).
- Order confirmation: a small detail card, like the order's "ID card", with actions below it
  (057).
- Time is written relatively ("3 hours ago") (~086).

## Modals and layers

- The close control is prominent; do not use a thin grey × (064). Its form: × in a filled
  circle that overhangs the window's corner; second choice a bold dark × (G16: 1 > 2).
- Cookie notice: all three options are visible. "Accept all" is heavier, the others light
  (065).
- The newsletter window is compact and functional (066).
- On mobile, a selection list is a bottom sheet, not a centred modal; it closes once a
  selection is made (~067).
- For selections such as place, date and people, a bottom sheet is preferred. On the built
  page the author praised it as "a very nice model"; the author did not like the model where
  you type inside the field and a small suggestion list opens below it: the bottom sheet "is
  easier to use, and its possibilities are wider" (S5). Search by typing happens inside that
  sheet. It is not known at what width the author saw this; whether wide screens should also
  get a bottom sheet has been asked. Until there is an answer: a bottom sheet on narrow
  screens, a layer opening below the field on wide screens.
- Do not use two different selection models for the same kind of task on the same page. If
  place is selected with a bottom sheet in one tab, it is selected that way in the other tabs
  too (S5).
- In a product tour, everything except the element being shown is disabled (089).
- Permission is asked not as soon as the app opens, but at the moment it makes sense, with the
  reason explained (~090).
- Toggle labels are phrased positively (~091).

## Cart and checkout

- Cart row: product information on the left, cart controls (quantity, price) on the right.
  The quantity increase is on the right. Do not write "Delete" ("Sil") next to the trash icon
  (069).
- The shipping cost is shown while in the cart (~070).
- Continuing without an account is the first option (~071).
- The discount code field is behind a small link (~072).
- Card details: a minimalist, modern, dynamic card interface. No outdated or
  "flying-around" effects (073).
- The payment button states the amount and the action (~074).
- In shipping options, the delivery time is given by day name, and the price on the right of
  the row (~075).
- In a pricing table, the featured plan's label is "Popular" ("Popüler") (079).

## Text

- Address the reader informally by default (in Turkish, "sen" rather than "siz"): "your
  shipping is free" ("kargon ücretsiz") (076). If the project has its own form of address,
  use that: on the author's own site, the author wanted the formal "siz".
- Do not write needless zero decimals (",00") in prices: "4.999 TL".
- Do not say the same thing in two places; if the result count is in the header, do not
  repeat it in the bar (025).

© 2026 Farid Alishov. Free to use. Redistribution and modified copies are not permitted. See LICENSE. Original: https://github.com/fareed96/uxperience
