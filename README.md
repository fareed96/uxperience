# UXperience

A Claude skill that designs and reviews interfaces with one designer's judgement, not a generic one.

<p align="center"><img src="assets/compare-first-screen.png" width="880" alt="The same clinic website made twice. Left, by Claude alone: a navy hero with a booking form card beside it. Right, by Claude with UXperience: an orange hero with a large serif headline and drawn pets looking over a stitched line."></p>
<p align="center"><sub>Same brief, same model, one run each. Left: Claude alone. Right: Claude with UXperience installed.</sub></p>

Most AI-made websites look alike. UXperience gives Claude a rulebook that comes from a single designer's own decisions. The author judged 100 real interface examples and wrote down why. They then ranked options in a 20-question visual test and a 50-question motion test, and reacted to pages built from the rules. Every rule carries the code of the example it came from, so Claude knows how strong the evidence is.

The rulebook puts user experience first: what a button does, what it says, its icon, and what its colour means. Visual craft (colour, type, texture) and motion come after that.

## See the difference

On its own, Claude made the page on the left: clean and correct, but familiar, and it stays still as you scroll. With UXperience, the same brief became the page on the right.

<p align="center"><img src="assets/compare-scroll.gif" width="680" alt="Both pages scrolled side by side on a phone. The left page scrolls past without moving. On the right, the opening arrives in sequence, an emergency card draws a heartbeat line, a pet passport fills with vaccine stamps, and the vets' cards stack."></p>

- **It has a character.** A warm palette, a characterful headline typeface and drawn animals, in place of the usual navy hero and form card.
- **It moves, and the motion explains.** The opening arrives in sequence. As you scroll, the emergency card draws a heartbeat line, the vaccine schedule becomes a pet passport that fills with stamps, and the vets' cards stack. Without the skill, nothing on the page moves while you scroll.

<details>
<summary>How the test was run</summary>

- **Brief:** a one-page website for a fictional veterinary clinic in İzmir, Turkey: services and prices, three vets, opening hours, an emergency line, an appointment form, and a vaccine schedule for kittens and puppies. Tone: warm and reassuring. The brief was written in Turkish, so the pages are in Turkish.
- **Same conditions:** both pages were made in Claude Code with the same model (Claude Opus 5.5), the same brief and the same limits: no photos or outside images, and any visuals drawn with CSS or SVG.
- **One run each.** Neither page was edited afterwards.
- **What differed:** for the right-hand page, Claude was told to read the skill first, with attention to its motion rules, and to check the motion in a real browser.
- **Recording:** Chrome at 390 × 844 (phone) and 1280 × 720 (desktop), with the same scroll for both pages.
- The business, people, address, phone numbers and prices are invented. Each page says so in its footer.

</details>

## About

> I have worked for more than ten years with dozens of startups and companies, in graphic design, digital design and UI/UX. I trained this skill by combining my own perspective and my approach to user experience with the speed and ability of AI. It carries traces of my experience from ten years ago and from today. Use it to build simple but useful websites for your business or your app.
>
> **Note:** This approach represents my expert view: grounded in years of practice, not arbitrary taste, and still one designer's perspective rather than a universal standard.
>
> — Farid Alishov

## What it does

- **Design and build:** new pages, screens, forms, lists, checkout flows, modals and landing pages.
- **Review:** audits an existing interface against the rules and reports what to change, with the rule behind each point.
- **Motion:** scroll-driven and small interface motion, with measured durations and easing curves.
- **Visual craft:** limited palettes, characterful display type with plain body text, texture, and ways to avoid the generic AI look.

## Install

### Claude Code

```
claude plugin marketplace add fareed96/uxperience
claude plugin install uxperience@uxperience
```

Claude uses the skill on its own when you ask for interface work. You can also call it by name.

### Claude apps (claude.ai, desktop)

1. Download [`dist/uxperience.zip`](dist/uxperience.zip) from this repository.
2. Upload it as a custom skill in Claude's settings.

Custom skills in the Claude apps need a paid plan with code execution turned on.

## What's inside

```
skills/uxperience/
  SKILL.md                         purpose, evidence key, how to work, checklist
  references/
    actions-search-lists.md        buttons, search, product lists, tables
    forms-feedback-layers.md       forms, feedback, modals, checkout, navigation, copy
    visual.md                      visual language, visual craft, default palette
    motion.md                      scroll, 3D, micro-interactions, explainer scenes
    approved-pages-and-open-questions.md
```

## License

Free to use for personal and commercial work, including client projects. What you make with it is yours.

Copying, redistributing or publishing modified versions of the skill files is not permitted. To share it, link to this repository. See [LICENSE](LICENSE).

© 2026 Farid Alishov
