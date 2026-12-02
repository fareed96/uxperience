# Actions, search and lists

This file holds the rules for buttons and actions, search, product lists and cards, and tables and data.

## Buttons and actions

- The primary button sits on the right, in last position (001).
- Do not write "Cancel" ("İptal") for the dismiss action; × is enough (001, 004, 006, 063).
  Its form: × in a circle with a tinted background; second choice a × with no background
  (G10: 1 > 2).
- Three actions in the same bar do not carry equal weight (002). The primary stays filled;
  the secondary is outlined, with no fill; an action with a known meaning, like "Preview",
  comes down to an icon.
- The button label states the action: "Exit without saving" ("Kaydetmeden çık") (004). Avoid
  generic labels such as "OK", "Yes/No" ("Tamam", "Evet/Hayır"); the only exception is a
  short confirmation question (063).
- Make the label one word: "Add" ("Ekle"); if one word does not fit, use sentence case. Do
  not use upper case, Title Case or all lower case (G12: 1 > 2).
- A button has either only an icon or only text. If both are needed, the icon sits at the end
  of the button in its own circle. Do not use an icon attached to the text (on the left or
  right), or a layout with the icon on top and the text below (G11: icon only > icon in a
  separate circle > text only). This rule is for action buttons; an icon carrying a counter
  badge and a filter chip with a remove × are out of scope.
- Icon buttons in toolbars, in the top bar (account, favourites and cart included) and on
  cards: icon only. On desktop, on mouse hover they open into icon and text; on mobile the
  icon alone is enough (007, 024).
- Until the condition is met the button stays disabled, but say why next to it with a red
  warning (005). In a form not yet touched, this line is not red: it still states the reason
  ("Missing: name, phone") but stays in a neutral colour; it turns red when the person presses
  the faded button or leaves a required field empty and moves on. Do not show an error before
  anyone has done anything (S6).
- Loading state: the button text turns into the action in progress: "Saving"
  ("Kaydediliyor"); the × next to it stays in place. Removing the text and showing only a
  spinner is "too bare" (006).
- Irreversible action (deleting an account): do not repeat on the button the action written
  in the title. The confirm button reads "I confirm" ("Onaylıyorum"), with a red outline and
  no fill. The dismiss × button is in the main colour. A destructive action is not the most
  prominent filled button on the screen (003).
- Segmented control: the selected segment is filled, the others are plain text without a box
  (009).
- Do not use a round floating action button (FAB) (010). Instead, in this order: a tab stuck
  to the right edge of the screen, a flat triangle covering the bottom-right corner, a button
  in the middle of the bottom bar (G14: 1 > 2 > 3).
- On mouse hover the button colour gets lighter; second choice the fill empties and turns
  into an outline. Do not use darkening, lifting, growing or a ring (G13: 1 > 2).

## Search

- An empty search field has no button; the field has an icon and searches with Enter (011).
  Once text is typed, a submit button with an icon appears at the end of the field and stays
  visible while the field is filled. The button does not carry the word "Search" ("Ara")
  (016).
- If no field is required and the button carries information (the result count:
  "141 tours"), the button is visible from the start. This feature was kept on the author's
  site; the author did not object. The button's form (the number, and a magnifier in its own
  circle) is an inference.
- The scope selector ("All categories") is not a separate box: it sits inside the search box,
  without its own border or background, and is separated from the field by a thin divider
  (016).
- On mobile, search is not hidden behind an icon; it is an always-visible bar (017).
- If the search field overlaps a hero image, the image is kept short; the image does not push
  the search down. When the search started at pixel 511 in a 1280×900 window, the author
  said: "there's too much distance between the picture and the search; the picture doesn't
  need to be that tall". The image went from 589 px to 435 px, and the search started at
  pixel 357 (S3). To keep the main subject in frame in the shortened image, set the focal
  point per image.
- A filled field has a clear × and a voice search icon. The × stays neutral; helper icons
  such as voice search can take a light cloud blue or a colour that suits the theme (020).
- In the suggestion list, the part the user typed is bold (~013).
- Clicking the empty field opens recent searches and popular searches (~014).
- Correct a typo without asking, and put a short "Search instead: …" ("Bunun yerine ara: …")
  below it (019).
- If there are no results: "No results found" ("Sonuç bulunamadı") with suggestions below it.
  No "Did you mean" ("Şunu mu demek istediniz"), no long explanation (015).
- Results header: result count, applied filter chips, clear all (~018). Each chip carries its
  own ×; clear all is a single × icon button at the end of the chips (026).

## Product list and card

- A card can be dense, but the information is spread over the image and below it: discount
  rate, favourite, shipping info ("Ships tomorrow", "Free shipping") or brand, and rating can
  sit on the image (021). Default layout: discount top left, favourite top right, shipping
  bottom left, rating bottom right (one star and a number); below the image, brand, name,
  price and cart icon.
- Each label on the image has its own colour: discount in the attention colour, shipping in
  the main colour, rating in yellow; second choice all white pills (G18: 1 > 2).
- The large figure is the list price. The discount is shown below it in the attention colour
  as "… TL in cart" ("Sepette … TL") (023). Use this form only if the discount really is
  applied in the cart; see Open questions 8 in `approved-pages-and-open-questions.md`.
- On the card, the long text "Add to cart" ("Sepete ekle") is unnecessary; the cart icon is
  enough. Text only where the icon is not enough (024).
- Favourite and compare controls on the card image are accepted (~030).
- A long product name is truncated to one line (~087).
- The filter and sort bar is one line and compact. Do not write "Filter" ("Filtrele"); the
  filter icon is enough (025).
- Filters apply instantly. No "Apply" ("Uygula") button; × instead of "Clear" ("Temizle")
  (026).
- A continuing list instead of page numbers; if possible it loads as you scroll, without even
  a button (027).
- Stock and urgency information above the buy button is accepted (~028).
- In variant selection, a sold-out option is visible but cannot be selected; low stock is
  stated next to the selected option (~031).

## Tables and data

- Rows are airy, dividers thin; no zebra stripes (~082).
- Columns are left-aligned (~080).
- When a selection is made, a bulk action bar appears (~081).
- Sortable columns and the current sort are shown in the header (~083).

© 2026 Farid Alishov. Free to use. Redistribution and modified copies are not permitted. See LICENSE. Original: https://github.com/fareed96/uxperience
