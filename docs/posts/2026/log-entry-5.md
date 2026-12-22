---
post: true
date: 2026-08-20
title: Log entry 5 - Code finds it, AI judges it, a person decides
author: Valeria Hernandez
description: Fifth entry in my Engineer the Docs series, where I designed shared pipeline infrastructure for three AI-assisted documentation checks, and decided exactly where the model gets a say.
#cover: assets/images/covers/logentry5.png
tags:
  - AI-assisted documentation pipeline
  - docs as code
  - quality gates
  - engineer the docs
---

*This is part of a series where I document building my own docs site and the engineering systems around it, including AI-assisted workflows. The AI writes the code, I make the decisions, and I ask a lot of questions until I can put my name in all caps on what ships. [Here's how I do it](#vibe-coded-not-unattended).*

Picture the pull request. Someone has added an AI step to the docs pipeline, and the job summary now lists a dozen findings: a glossary term spelled wrong here, a heading that skips a level there, an image with no alt text. It looks helpful. But the real question is *can I trust any of this without pulling an engineer in to double-check the robot?*

That's the question this entry is about. Docs that stay accurate as the product ships are only useful if the thing doing the checking can be trusted, and if nobody has to babysit it.

## Three workflows and one collage waiting to happen

I had put "build AI-assisted documentation workflows" on the roadmap. That was the exciting part. The less exciting, more consequential question was how to support more than one without ending up with unrelated scripts held together like a collage.

I planned four workflows: drafting, a headings check, alt text suggestions, and a terminology check. I parked drafting to focus on the narrower tasks first. So the pipeline needed to check terminology, headings, and image descriptions.

Three different jobs that under the hood do the same five things:

- Discover the right inputs
- Detect the candidates
- Validate what matters
- Format the findings
- Make them visible to a human reviewer

That overlap became the architecture. But before building anything, I had to settle the decision everything else depended on: where does an LLM actually help?

## The tempting shortcut

The easy version is to hand the model a whole document and ask it to review it. Lots of context, one prompt, done.

It's also the version that hands you a confident finding on line 212 of a 140-line file.

Whole-document review asks the model to do the work computers already do reliably (matching and reporting locations). Models miss occurrences, invent findings, and guess at line numbers. Sending whole documents also burns more tokens.

The opposite extreme has its own problem. Deterministic checks alone (Python, parsers, linters) are fast, repeatable, and great at exact patterns. They spot a skipped heading level or a glossary term with the wrong capitalization. What they can't tell you is whether a finding matters in context. A style variation in a heading might be fine even if it differs from the glossary.

So I split the work. Code finds the candidates and keeps the evidence, like the exact line. The model only sees the candidates that need semantic judgment. A person decides what to change.

Code finds it. AI judges it. A person decides.

## The AI-assisted pipeline's architecture

Every workflow runs through the same plumbing:

```text
Discover → Detect → Validate → Format → Report
```

### Discover: scan what I meant to scan

Discovery is explicit and opt-in. A config file, `agents.yaml`, lists the folders and files each workflow scans. Patterns starting with `!` are excluded:

```yaml
sources:
  - "**/*.md"                 # Catch-all: all Markdown in docs/
  - "!generated/**/*.md"      # Reserved for generated API reference (not yet present)
```

The globbing runs in two passes: collect everything that matches the positive patterns, then remove anything that matches a negative one.

For one-off exceptions, each workflow has its own marker on the first line of a file, such as `# --no-terminology-check`. I chose workflow-specific markers over a generic `# --no-agents` so a page can skip the terminology check and still get alt text suggestions. Section-level exclusions stayed out of this first version; they'd need more parsing and edge-case handling than they're worth right now.

### Detect: flag *that*, not *why*

Each workflow owns its detection logic, but all three follow the same rule: they find candidates deterministically, classify them, and stop short of judging them.

- **Terminology check:** regular expressions find glossary-term variants and classify the mismatch (case, punctuation, abbreviation). They skip fenced code blocks, inline code, link URLs, and code fence lines.
- **Headings check:** a shared parser walks the heading tree and flags hierarchy violations (skipped levels, excessive nesting) against the rules in `agents.yaml`.
- **Alt text suggestions:** a classifier sorts each image into "already has alt text", "decorative, skip", or "needs a suggestion", and flags broken image paths before any model call happens.

Every detector records the exact line number and a context snippet as evidence. Detection says *that* something looks off. *Why it matters* is the next layer's job.

### Validate: the model's one job

This is the only place the model gets a say, and it never sees a whole document.

- **Terminology check:** the model gets the glossary plus each candidate with its line and snippet, and assigns a severity (error, warning, or info) with a short reason.
- **Headings check:** one batched call per document. The model assigns a severity and a suggested fix to each violation, and scores every heading's clarity, flagging anything below a configurable threshold with a suggested rewrite.
- **Alt text suggestions:** one call per image. A vision model gets the image, its heading breadcrumb, and the surrounding text, then writes alt text and rates its confidence.

Two rules apply to all three workflows:

1. **The model has to answer in a shape I can check.** Its JSON must fit a Pydantic schema, and code validates it before anything uses it. Each workflow has its own schema, because terminology findings and heading findings need different fields.
2. **A failed call degrades instead of breaking the pipeline.** Terminology and heading findings still get reported, as warnings without the model's judgment. Alt text falls back to a text-only model, then to a basic description built from the filename and headings.

### Format and report: put it where the reviewer already is

Formatters are deliberately boring. A finished report goes in, a string comes out, no config reads, no disk writes.

Each workflow registers its own JSON and Markdown formatter in a shared registry, and one `format_report()` function dispatches to them. For any future workflow this means adding a formatter without touching the existing ones.

Severity filtering lives here too, and only affects what's *displayed*. The total issue count and pass/fail status always reflect every finding, so the trimmed report still tells you something was left out.

Then the findings go where reviewers already spend their day. In CI, the Markdown report is appended to the GitHub Actions job summary, so a reviewer can skim it without leaving the PR. The JSON is uploaded as a build artifact for anyone who wants it later.

Two small decisions keep the reports honest about when a workflow ran at all:

- A **path filter** skips a workflow unless the push or PR actually touched docs, the glossary, or that workflow's code.
- A **fork-PR check** skips workflows on pull requests from forks, because GitHub withholds secrets like the Groq API key from fork runs. "Skipped, no credentials" is more honest than a job failing on a call that was never going to succeed.

![Architecture diagram showing a five-layer AI-assisted workflow pipeline: discovery layer, detection layer (Markdown, image, and heading scans), validation layer (terminology check, alt text suggestions, and headings check via Groq API), output (GitHub post-build artifact for human review), and GitHub actions integration.](../../assets/images/figures/assisted-workflows-architecture.png){: .rounded }

## You can't veto this!

The last question I had to answer was about the role of these workflows in CI. Should a finding stop a deployment?

For now, the answer is no. A workflow that finds issues exits non-zero, but its CI job runs with `continue-on-error`. The site still deploys. A person reads the findings and decides what to change. If a model call fails, the report says what couldn't be verified.

But here's the trade-off that comes with that decision: non-blocking checks aren't a strict quality gate. This is deliberate as I don't trust these checks blindly yet. Once I have enough data to know which checks are reliable or useful, I'll consider giving them blocking permission.

Until then, it's an editorial support system, not an autonomous editor with a deployment veto.

## Earning the growth, one workflow at a time

The architecture was designed for several workflows. I didn't build them all at once.

The terminology check went first. Its input is simple, the glossary is a clear source of truth, and it exercises the whole pattern without bringing in subjective content decisions. I built it in three stages:

1. An entry point and a mocked flow.
2. Configuration and file scanning.
3. The model call and report formatting.

That let me prove the shape before adding the least predictable part. I was designing for growth, but I had to earn it one working piece at a time.

Some of the reuse that came out of this is shared code. One parsing utility for heading extraction, because both the headings check and alt text suggestions need document structure, and one formatter registry. Some of it is just a principle I kept applying. Every detector does the same deterministic-candidates-then-model-judgment split. Nothing enforces that; I just made the same decision every time a new workflow needed detection.

## Vibe coded, not unattended

I didn't type the Python in this pipeline. An AI coding assistant did. So it's fair to ask how I can vouch for it.

My answer is that the AI proposes and I decide.

- **I ask the AI to apply the scientific method and try to falsify my hypotheses** (an old habit from my PhD in life sciences). Before anything gets built, I ask for alternative solutions, the pros and cons of each, the edge cases, trade-offs, unintended consequences, and the blind spots I'm not seeing.
- **I get second opinions.** I don't have engineers to review with on this project, so I take one model's suggestion to other models and ask them to poke holes in it.
- **I read until I can explain it.** I read the code and ask about every part I can't explain, until I have a mental map of what each layer does and why it's there.

A caveat of this strategy is that a second model isn't a second engineer. Models can share blind spots, and an explanation of code isn't proof that the code does what it should. Proof comes from running the checks on real docs and looking at what they catch, which is exactly what's next.

## What I'd tell myself at the start

I used to think the hard part of AI-assisted docs was getting the prompt right. Now I think the hard part is drawing the lines around the model, so that code finds the problems, the model judges them, and a person decides what to change.

Drawing those lines is a docs problem as much as an engineering one. Knowing which terminology slips are fine, which heading is unclear, and which image is decorative takes the same judgment I've been applying to documentation for years.

That's the work I want to keep doing. I take a manual review that depends on someone remembering to do it, and I turn it into a checked, repeatable system, with a person exactly where judgment matters.

So the next time an AI tool offers to review your docs, open the job summary and ask three questions. What did code find? What did the model judge? Where does a person decide?

Code finds it. AI judges it. A person decides.

**Next up:** an experiment to find out whether the terminology check actually earns its place. If I find it doesn't add value, then I'll say "hasta la vista, baby".