# Motion rules

This file holds the motion rules from the motion test and the narrative scenes drawn from the motion board.

## Motion

This section comes from the motion test (H01–H50). First four tendencies, then the
individual rules.

**Four tendencies**

1. **The person scrolling drives the motion.** The author preferred motion tied to scrolling
   over motion that plays on its own or plays once and ends: reveal (H03), headline (H04), the
   product coming apart into its pieces (H07), counter (H14), background colour (H15), logo
   strip (H16), 3D product (H22). When the user stops, the motion stops; when they go back, it
   rewinds. Motion that plays by itself in a loop was not chosen (H07).
2. **On a showcase page, motion can be generous.** On promotional, agency, hotel and product
   landing pages, the author always chose the most animated option: strong depth (H10),
   elements arriving in sequence (H02), sticky storytelling (H05), cards flowing sideways
   (H06), stacking cards (H09), section-by-section snapping (H17), a menu whose links arrive
   in sequence (H43).
3. **On the action itself, motion stays plain.** On hover a button only gets lighter in
   colour (H31), on press it shrinks slightly (H32), while waiting a ring spins inside it
   (H33), on success a tick draws itself and there is no confetti (H34). Notifications do not
   spring (H40). Page transitions are short (H41).
4. **What carries information stays flat and readable; 3D is decoration.** The map is flat
   (H29), product photos come before the 3D model (H23), a 3D object does not go behind text
   (H27), a few objects on stage (H25).

These tendencies were tested on showcase pages.

**Dose: dynamism is required (S7)**

On two clinic pages built with this rulebook, the author noticed that motion was barely
visible, and said "the most critical thing is dynamism". The earlier version of the rulebook
held motion back too much. From now on:

- **Every showcase page is alive.** It has at least three layers: an orchestrated opening
  moment (elements arrive in sequence, with a steady rhythm); at least one scroll-driven motion
  in every section (depth, sticky storytelling, stacking or flowing cards, a counting number, a
  line that draws itself); at least one narrative scene that shows what the product or service
  does (P2).
- **Motion is noticeable.** While scrolling, the person must see that something changes. A
  20–30 px shift or a faint fade-in does not count as dynamism on its own. (This measure is
  the rulebook compiler's inference: the motion on the two clinic pages was this size, and the
  author did not see it.)
- **A serious subject does not lower the dose.** A health, finance or legal page is alive too;
  what changes is the tone: no spring, no bounce, no humour; soft, steady, measured motion.
- **Task screens are calm but alive.** No big scenes on forms, lists and checkout; but a
  response to every choice, fields that open softly, transitions between steps, a waiting
  indicator and a confirmation tick that draws itself are always there. If motion delays the
  task, do not remove it; shorten it or change its form.
- **It works in every browser.** Do not rely only on CSS features that some browsers support
  (such as `animation-timeline: view()`); everyone outside those browsers sees a still page.
  Build scroll-driven motion with a small script (scroll position with
  `requestAnimationFrame`, or `IntersectionObserver`); use the CSS feature only as an extra.
- **Verify by looking.** Watch the motion in real time, as consecutive frames; a still
  screenshot does not show motion. If you could not look, say so in the report.
- With "Reduce motion" on, H50 applies as before.

**On scroll**

- The hero image scrolls slower than the page (H01, hotel). Depth can be strong: layers
  separate clearly (H10, travel).
- When a section enters the screen, its elements arrive in sequence; arriving as one block
  and staying still were not chosen (H02). The reveal is tied to scrolling: it stops when you
  stop and rewinds when you go back (H03). The two were chosen in separate questions; how they
  look together was not tested.
- Large headline text darkens word by word as you scroll. Rising line by line from below and
  typing out letter by letter were not chosen (H04, agency).
- While the product's features are described, the image stays sticky and the text passes
  beneath it. Sections stacked one under another and a full screen per scroll were not chosen
  (H05, product landing).
- On a showcase page, a row of cards flows sideways as you scroll down (H06; scope asked). Do
  not use it on a task page (list, cart, checkout, panel, long text); there, the browser's own
  scrolling stays.
- The inside of the product comes apart into its pieces as you scroll (H07, product landing).
- When a photo enters the screen, it settles by zooming out from close up; opening like a
  curtain was not chosen (H08, architecture).
- Consecutive feature cards stack on top of each other (H09, bank landing). When the author
  saw this on the built tourism page, the author said "it was really nice" and wanted it on
  another page too; the author also gave the dose: "use it in some places, it's a small, nice
  detail" (S4). Do not stack every row; use it in a few places, and let the other rows stay
  as plain rows.
- Numbers count as you scroll; they stop when you stop (H14).
- Between sections, the background colour shifts slowly as you scroll (H15, event).
- The logo strip follows the scroll speed and direction (H16).
- On a showcase page made of full-screen sections, scrolling snaps section by section (H17;
  scope asked). Do not use it on a task page.

**Finding your way while scrolling**

- In long text, the top bar hides while you scroll down and comes back when you scroll up
  (H11). A thin progress bar sits at the top; section dots at the edge were not chosen (H12).
- On a full-height opening screen, a bouncing arrow says there is content below (H13,
  agency). In the test the arrow also had the word "Scroll" next to it; whether the arrow
  alone is enough was not tested.
- When the buy button leaves the screen, a bar with the product name and the button appears
  at the bottom; a small button in the top bar was not chosen (H18).
- In a mobile app, the large page title shrinks on scroll and settles into the top bar (H19).
- A video plays when it enters the screen and stops when it leaves. Playing as soon as the
  page opens and starting with a button were not chosen (H20).

**Three dimensions**

- The decorative object in the opening follows the mouse (H21, agency). What it should do on
  a touch screen was not tested.
- The 3D product stays on screen, rotating and moving as you scroll (H22, product landing).
- On a product page, the product is seen first through photos. The 3D model is the second
  choice; it rotates by itself and hands over control when touched (H23: 1 > 3). A model that
  rotates only when dragged was not chosen.
- The opening's background can be a slowly drifting cloud of colour; dots that flee the mouse
  were not chosen (H24, AI product).
- There are a few objects on stage (five in the test). One object and forty objects were not
  chosen (H25).
- While a 3D model loads, a flat image is shown first; when the model is ready, it smoothly
  takes its place. An empty area and a percentage-counting screen were not chosen (H26).
- A 3D object sits below the text, in a separate area; it does not go behind the text (H27).
- An informative visual stays flat: a map is not turned into a globe (H29).
- A decorative object grows and glows on hover; scattering on click was not chosen (H30).
- The surface is glossy and reflective (H28). This was a question of taste; if the brand
  calls for another surface, follow it.

**Buttons and small responses**

- On hover the colour gets lighter (H31; same direction as G13). A sliding fill and the
  button being pulled toward the mouse were not chosen.
- On press it shrinks slightly; a spreading ripple was not chosen (H32).
- While waiting, a ring spins inside the button and the width does not change. The text
  turning into "Sending…" and the button turning into a filling bar were not chosen (H33).
- On success a circle grows and a tick draws itself; no confetti (H34).
- On hover, the card's image switches to a second photo (H35, hotel).
- A light that follows the mouse moves over the card; lifting and tilting were not chosen
  (H36).
- A showcase site can have a ring that follows the cursor; a ring that grows over links and
  shows text was not chosen (H37, agency). It works only on devices with a mouse.
- On a showcase page, content that expands (such as FAQs) opens slowly and with a spring,
  0.65 s (H38; scope asked). On a task screen (shop, form, panel), expanding is fast and
  springless, around 0.3 s.
- A bottom panel arrives in 0.3 s; 0.12 and 0.7 s were not chosen (H39).
- A notification starts fast and slows to a stop; constant speed and springing were not
  chosen (H40).

**Transitions and waiting**

- The page-to-page transition is a 0.2 s fade out and in; a curtain transition was not chosen
  (H41).
- When a card is pressed, its photo grows and settles at the top of the detail page (H42).
- The menu opens full-screen, and the links arrive in sequence (H43, agency).
- A counting intro curtain is shown only while heavy content that is genuinely being waited
  for (3D scene, video) loads. The percentage shows real progress, and the curtain opens as
  soon as loading finishes (H44; scope asked). No heavy content, no curtain; the content comes
  straight in.
- While data loads, the page's skeleton is visible, with a light passing over it (H45; same
  direction as 027).
- When a price changes, the digits roll like a counter (H46).
- When the tab changes, the underline slides to the new tab and the content slides sideways
  too (H47, panel).
- A chart rises up from its baseline when it first appears (H48).
- While waiting for an AI response, three dots appear; when the response is ready, it all
  arrives at once (H49). If the wait will exceed a few seconds, the response is shown as it is
  written, word by word (scope asked).
- For a user with the "Reduce motion" setting on, sliding and rotation are removed, and
  elements fade in gently in place (H50). Implement it with `prefers-reduced-motion`.

**Narrative scenes** (P2)

Drawn from six motion videos the author liked and sent (sites for a home repair service, a
design studio and a finance app). Durations were found by measuring the videos frame by
frame; the principles were derived by the rulebook's compiler. These scenes were rebuilt with
travel content, but the author has not yet evaluated that build.

A narrative scene is a small animation on a showcase page that shows what the product does.
The buttons, lists and phones in it are drawings; the person does not press them. On real
buttons, the "Buttons and small responses" rules above still apply.

- **Motion shows the work.** A scene tells a before, a frame and an after: scattered bookings
  pass through a frame and turn into a single package; a broken item comes out repaired. A
  scene where the motion is decoration is weak.
- **One object carries the story; there are no cuts.** A search field turns into a progress
  line, then a results list, then a ticket on a phone. The box stays in place and at the same
  width; its contents change in 0.25 s.
- **The guide object ends up as the product itself.** A small object (a light, a marker) that
  travels along a path down the page turns into a search or question field at the last stop.
- **Two curves, no spring.** The motion that carries the scene starts slow, speeds up in the
  middle and slows down over a long tail (`cubic-bezier(.55,.1,.15,.9)`, about 1.1 s). Motion
  triggered by something starts abruptly and decays exponentially
  (`cubic-bezier(.2,.95,.5,1)`, about 1.0 s; 40% of the path in 0.1 s).
- **Rhythm: go, stop, change in sequence.** First a 1.0–1.15 s movement, then small
  0.2–0.65 s changes (badge, counter, label, status text) follow one after another without
  overlapping. One step in the loop lasts about 2.7 s.
- **The less important, the shorter the interval.** Pins arrive on the map 0.5 s apart, the
  pins' cards 0.15 s apart, logos 0.075 s apart.
- **The skeleton covers only the unknown.** The known part (price, name) is visible from the
  start; the skeleton sits only where the part still coming will go. This refines H45.
- **An outgoing element is not erased at once.** When the row of cards advances, the outgoing
  card drops its image in 0.15 s and stays at the edge as a faded trace.
- **Pull back, then dive in.** To show the whole, the scene shrinks (scale 1 → about 0.35,
  half of the way in 0.2 s, 90% in 0.45 s), then zooms into one of its parts.

Points that contradict the test choices are in Open questions 14
(`approved-pages-and-open-questions.md`).

© 2026 Farid Alishov. Free to use. Redistribution and modified copies are not permitted. See LICENSE. Original: https://github.com/fareed96/uxperience
