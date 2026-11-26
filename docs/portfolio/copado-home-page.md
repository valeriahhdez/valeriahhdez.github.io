---
portfolio: true
year: 2026
role: technical writer
title: Copado documentation home page redesign
author: Valeria Hernandez
description: A redesign of Copado's Agentia documentation home page that introduced clear user journeys and sections to serve different user intents.
cover: assets/images/covers/copado-homepage.png
tags:
  - ux
  - information architecture
---

## Summary

Copado's documentation homepage assumed readers already knew where to go: a flat grid of eight product cards, a legacy product sitting beside current ones, and generic descriptions. I spotted the gap, built the new homepage on my own initiative, and took it through feedback and sign-off from marketing, product, and UX design before it went live. 
I restructured the page into four sections (edition, lifecycle stage, product index, resources) built around the questions readers arrive with, wrote all the microcopy in a consistent verb-first docs register, and ran a full WCAG 2.2 AA audit, resolving every failure it found. I also authored the HTML and CSS for the ClickHelp portal, across sandbox and production.

I used Claude grounded in Copado's marketing decks and connected to the in-house design system through MCP. The page now reflects a six-agent architecture that the previous version didn't have.

- Role: Technical writer
- Company: Copado
- Product: Agentia
- Timeline: August 2026
- Stack: ClickHelp, HTML/CSS, Copado design system, Claude (via MCP)

## Problem 

The previous documentation homepage assumed readers already knew where to go. It was a flat grid of eight product cards with no way to orient someone new to Copado, a legacy product sitting beside current ones, and generic descriptions that didn't say what each product does. Developer resources and release notes sat at the same level as products.

he page had never been audited for accessibility. My audit found three failing success criteria across five issues: images without an `alt` attribute, no landmark regions, cards that weren't marked up as lists, a heading jump from level 1 to level 3, and no skip link.

![](../assets/images/portfolio/homepage-before.png){: .rounded }

*The documentation home page before the redesign*

## Approach

- Mapped the page to four reader needs. Each section answers a different question: which docs apply to my edition, and how do I get started (Choose your edition); how do I use the DevOps AI agents (Browse by lifecycle stage); where is a specific product (All products); and where do I find releases, community and support (Resources). Search sits above all four for readers who already know what they want.
- Treated naming as a single source of truth. I reconciled the naming and packaging architecture with the Agentia Messaging Framework, keeping concrete specifics and filtering out promotional language, so docs don't contradict marketing or sales.
- Defined a reusable copy pattern. Verb-first, function-before-brand descriptions are applied identically across six agent cards and two edition cards. Adding a seventh agent means filling in the pattern, not reinventing it.
- Built accessibility into the system. A full WCAG 2.2 AA audit led to color contrast fixes without breaking the decorative palette, plus distinct aria-labels per card and sticky-header scroll padding, all checked against the in-house design system.
- Worked within platform constraints. I debugged stylesheet conflicts in ClickHelp, including injected styles overriding the page CSS and a logo max-height override, across sandbox and production. 

## How I used AI and where I kept control

I used Claude throughout the project, with constraints on what it could use and what it could ship.

- Grounded in source material. I gave Claude the Agentia, Advanced and Pro marketing decks, so product names, packaging and positioning came from the source of truth rather than from the model's assumptions.
- Constrained by the design system. I connected Claude to Copado's design system through MCP, so generated markup and styling followed the system instead of generic defaults.
- Used for benchmarking. Claude helped me analyze the homepages of award-winning documentation portals for structural patterns and gaps, which I turned into a proposed structure and iterated on.
- Held to a factual standard. I rejected copy that sounded like marketing promotion and wasn't grounded in a factual description of what a product does.
- Gated by people. Once structure, information and messaging held up, I added links to product articles and took the prototype through feedback and sign-off from marketing, product, and UX design.

The same rule governs the page and the process: every claim has to trace back to a source.

## Results

| Measure | Original | Redesign |
|---|---|---|
| Structure | One flat list of 8 cards | 4 labelled sections plus search |
| Start by edition or delivery stage | Absent | 2 edition cards, 6 stage cards |
| Images without `alt` attribute | 8 of 8 | 0 of 12 |
| Heading structure | Level 1, then level 3 | Level 1, four level 2 sections, level 3 cards |
| Landmark regions | None | Main, search, four named regions, footer |
| Skip link | None | Yes |
| Failing criteria in audit scope | 3 criteria, 5 issues | None known |

These figures come from my markup, CSS, and Chrome checks, not from user testing. Beyond the audit, the redesigned homepage delivers the following:

- A six-agent architecture (one agent in beta) that the previous page didn't reflect.
- WCAG 2.2 AA conformance, where the page was previously unaudited.
- A shared copy pattern that lowers the maintenance cost of future updates.
- Alignment with the official messaging, which reduces the risk of docs contradicting marketing and sales materials.

![](../assets/images/portfolio/copado-homepage-after.png){: .rounded }
*The documentation home page after the redesign*

## Decisions and trade-offs
 
The page lives in a shared documentation portal, so each decision below protects pages I don't own.
 
- One stylesheet instead of two. I merged the page styles into the ClickHelp stylesheet so the design and the accessibility fixes live in one place. A visual comparison showed 0 pixels differing from the version I had already tested.
- Scoped global rules. The reset, link, and focus styles apply only to the home page, so they can't change other portal pages. A test page without the home page class showed no style differences.
- Prefixed CSS variables. I renamed the page's custom properties with a prefix so they can't collide with the portal's own variables. My first rename also hit class names such as .pubItem--teal, which a check caught before delivery, so I limited the rename to real variables.
- Original class names kept. The portal hooks into several existing class names, so I left them alone.
- Landmarks that fit the template. I checked the portal for existing landmarks before adding mine. The template had no main landmark and its footer was hidden, so the page keeps its own, and no landmark is duplicated.
 
## What I'd do next
 
Conformance can't be guaranteed from a static review, and several checks are still open.
 
- Test with a screen reader (NVDA and VoiceOver). I haven't yet.
- Measure usage. The IA changes are structural, and I had no pre-launch baseline, so I'd compare search use and click-through for each section across equal periods before and after launch, if the portal's analytics retain that data.
