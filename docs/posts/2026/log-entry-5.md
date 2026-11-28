---
post: true
date: 2026-08-20
title: Log entry 5 - Designing an AI-assisted documentation pipeline that can grow
author: Valeria Hernandez
description: Fifth entry in my Engineer the docs series, where I design shared pipeline infrastructure for distinct AI-assisted documentation workflows.
cover: assets/images/covers/logentry5.png
tags:
  - AI-assisted documentation pipeline
  - docs as code
  - quality gates
  - engineer the docs
---

*This is part of a series where I document building my own docs site and the engineering systems around it, including AI-assisted workflows.*

I had put “build AI-assisted documentation workflows” on the roadmap. That was the exciting part. The less exciting, more consequential question was how to support more than one without creating four unrelated scripts held together like a collage.

I planned four AI-assisted workflows: drafting, a headings check, alt text suggestions, and a terminology check. I momentarily dropped drafting to focus on simpler tasks, so the pipeline needed to check terminology, heading structure, and image descriptions. Those tasks do not share the same judgment rules. But they do share a process: discover the right inputs, detect candidates, decide what matters, format the findings, and make them visible to a human reviewer.

That shared shape became the basis for the architecture.

## The first choice: who does what?

I considered three broad approaches.

**Use deterministic checks alone.** Python, parsers, and linters are fast, repeatable, and good at finding exact patterns. They can spot a heading-level skip or a glossary term with the wrong capitalization. But they cannot always tell whether a finding matters in context. A style variation in a heading might be acceptable even if it differs from the glossary.

**Ask an LLM to review whole documents.** That gives the model plenty of context, but also asks it to do the parts computers already handle reliably: find every match and report its location. It can miss occurrences, invent findings, or guess at line numbers. Sending whole documents also means more tokens and less predictable costs.

**Combine deterministic detection with contextual judgment.** This was the option I chose. Code finds the candidates and preserves evidence such as the exact line. An LLM reviews only the candidates that need semantic judgment. That keeps the repeatable work repeatable and uses the model where language is ambiguous.

The short version: tools find things; models help judge what they mean.

## A shared pipeline with room for distinct workflows

I mapped the common flow:

```text
Discover → Detect → Validate → Format → Report
```

Discovery is configured explicitly. In `agents.yaml`, I specify which AI-assisted workflows are enabled and which files they can inspect. Each workflow owns its detection logic: Python uses regular expressions to find glossary-term variants for the terminology check, the headings check parses headings, and the alt text suggestions workflow finds images that need descriptions.

Validation is also workflow-specific. For terminology, Groq reviews the regex matches in context and decides whether each capitalization or punctuation variant is acceptable. A separate readability check uses Vale to flag sentence length, passive voice, and complexity; AI then filters those warnings by importance. Heading hierarchy can be checked deterministically; only a context-dependent assessment would need a model. Alt text suggestions may need a vision model. “Use an LLM because this is an AI project” is not an architecture principle. It is how you end up paying tokens to confirm that a heading starts with `##`.

Each workflow gets a result schema that describes its own domain, rather than forcing every finding into one generic issue shape. A terminology finding needs a canonical term and the variant found; a heading finding needs heading context and a suggested fix. A little extra structure is preferable to a universal schema with fields that mean different things to different workflows.

The shared parts are the plumbing: configuration, document discovery, parsing utilities where tasks overlap, output dispatch, and reporting. 

## A reusable pattern

I wanted the system to be modular so I could easily scale it. New AI-assisted workflows should fit the existing system without requiring an architectural redesign. That did not mean every workflow should be a copy of the first one.

For example, heading extraction can be a shared parsing utility because more than one workflow may need document structure. Output formatting can also use a registry: each workflow registers its JSON and Markdown formatter, and a shared dispatcher selects the requested format. That keeps report handling consistent while allowing the actual finding fields to differ.

The configuration gives each workflow its own sources and options. Explicit, opt-in discovery also avoids scanning documents just because they happen to exist in the repository.

This was the balance I was after: reuse recurring infrastructure, keep domain logic close to the workflow that owns it, and avoid inventing abstractions for hypothetical future workflows.

## CI should surface findings, not block deployment

I also decided the workflows should run as non-blocking quality checks. Their reports should be visible in the GitHub Actions summary, with structured JSON saved as an artifact. That gives me both a quick human-readable review and the underlying data for later inspection.

If a workflow finds an issue, a person decides what to change. If a model call fails, the report should say what could not be verified. The documentation site should still deploy while I improve the check. This is an editorial support system, not an autonomous editor with a deployment veto.

But there's a trade-off: non-blocking checks do not enforce a strict quality gate. For this project, that is deliberate because I want to learn how useful and trustworthy the findings are before making them a condition of deployment. I didn't want to blindly trust these systems.

## Start with one workflow

The architecture file describes a pipeline that could eventually support several AI-assisted workflows. I did not want to build all of them at once. This was an opportunity to test how easily the shared plumbing could support another workflow.

I decided to build the terminology check first because its input is simple, the glossary gives me a clear source of truth, and it would exercise the basic pattern without introducing subjective content decisions.

The plan was to build it in stages:

1. An entry point and mocked flow.
2. Configuration and file scanning.
3. Model call and report formatting.

That would let me validate the shape before adding the least predictable part. I was designing for growth, but I have to earn that growth one working piece at a time.

This architecture is not a promise that adding workflows will be effortless. It makes the recurring decisions visible: what is shared, what belongs to each workflow, where AI can help judge, and how a person sees the result.

Next up: putting this pattern to work with the terminology check and finding out how much of the tidy architecture survives contact with actual files and actual model responses.
