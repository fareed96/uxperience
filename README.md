# UXperience

A Claude skill that designs and reviews interfaces with one designer's judgement, not a generic one.

Most AI-made websites look alike. UXperience gives Claude a rulebook that comes from a single designer's own decisions. The author judged 100 real interface examples and wrote down why. They then ranked options in a 20-question visual test and a 50-question motion test, and reacted to pages built from the rules. Every rule carries the code of the example it came from, so Claude knows how strong the evidence is.

The rulebook puts user experience first: what a button does, what it says, its icon, and what its colour means. Visual craft (colour, type, texture) and motion come after that.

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
