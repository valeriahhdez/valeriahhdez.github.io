---
post: true
date: 2026-09-16
title: Log entry 6 - Making AI-assisted documentation workflows predictable
author: Valeria Hernandez
description: Sixth entry in my Engineer the docs series, where I define the scope, inputs, outputs, and failure behavior of AI-assisted documentation workflows.
cover: assets/images/covers/logentry6.png
tags:
  - AI-assisted workflows
  - docs as code
  - quality gates
  - engineer the docs
---

*This is part of a series where I document building my own docs site from scratch as I move from technical writing toward documentation engineering, including AI-assisted workflows.*

An AI-assisted workflow needs clear answers to a few unglamorous questions: which files can it inspect, what evidence does it receive, what shape should its findings take, and what happens when the model is unavailable?

I want the workflow's scope, inputs, and outputs to be explicit and uncertainty to stay visible when AI cannot verify a finding.

That principle turned the architecture from log entry 5 into a set of operating rules for three workflows: terminology check, alt text suggestions, and headings check. I started with the terminology check because it has a concrete source of truth: a glossary.

## Making the scope opt-in

For discovery, I chose a config file plus workflow-specific file markers.

Only files selected by `agents.yaml` are in scope. Positive patterns include matching paths recursively; `!` patterns exclude paths. A file that matches a configured path is still skipped for a particular workflow if it has that workflow's exclusion marker. Path selection and file markers do different jobs: the patterns find candidate files, then a marker removes a whole file from that workflow. This gives me explicit scope without scanning every document by default.

The configuration also points to the glossary. I want the rules for what to inspect and the location of the source of truth to be visible in one place, while keeping the glossary content in its own file.

For exceptions, I settled on workflow-specific markers such as `# --no-consistency-check`. A file may still need alt text suggestions while being excluded from the terminology check, so a generic `# --no-agents` marker would remove useful control. The marker applies to the whole file and must appear at the top. Section-level exclusions would need more parsing and edge-case handling than this first version needs; I can leave that puzzle for a future version.

I also defined how configured paths are resolved. Positive glob patterns are expanded first. Among positive inclusions, explicit file rules take precedence over folder rules, and folder rules take precedence over broad globs. Negated patterns then remove matching paths. Finally, the workflow-specific marker check filters the selected files.

This lets a broad pattern establish a useful default while keeping explicit exceptions and per-workflow opt-outs reviewable.

## Match the input to the workflow

The three workflows do not need the same raw material:

- **Terminology check:** Markdown files and a glossary.
- **Alt text suggestions:** an image and the article that references it.
- **Headings check:** parsed headings and their hierarchy.

For the terminology check, Python uses regular expressions to find every occurrence of glossary terms, including capitalization and punctuation variations. It records the exact candidate and its location. Groq then judges each occurrence in context to decide whether that variant is acceptable. The model's job is not to find occurrences or invent locations; Python has already done that repeatable work.

That split is useful because a variation is not automatically an error. Code can tell me where the candidate is; contextual judgment helps decide whether the usage is actually inconsistent.

## Giving findings a defined shape

I decided to use Groq's JSON-schema output with Pydantic models for the model response. A terminology finding needs fields such as:

- Term
- Expected form
- Found form
- Line number
- Severity
- Context

A typed structure gives the formatter a known shape to work with and makes the output easier to inspect or process later.

This is a design decision for the model-enabled workflow, not a claim that the model integration is already complete. The first skeleton lets me exercise configuration, glossary loading, mocked documents and issues, and report formatting before wiring in API behavior.

## Including failure behaviors as part of the design

Not every failure should mean the same thing.

A missing or empty glossary is a setup problem. Without it, the terminology check has no source of truth, so it should stop with a clear error rather than imply that it completed a meaningful check. A missing `GROQ_API_KEY` is also a configuration error and should be reported clearly.

A provider timeout, rate limit, or server error is different. The deterministic pass can still report the candidates it found, but those findings have not received contextual validation. They should remain visible as unverified warnings. If the model response is malformed or unusable, the report should say what could not be confirmed instead of silently dropping the result.

This distinction is the practical part of “keep a human in the loop.” A person needs to know whether a finding is a confirmed issue, a candidate awaiting review, or a check that could not run because the setup is incomplete.

## What I have—and have not—validated

Thus far, the initial skeleton established that configuration and glossary data can flow through a report-shaped workflow. It did not establish that model judgments are accurate, that the structured response works against the live provider, or that the warnings are useful to a reviewer. Those remain implementation and evaluation work.

The terminology workflow has a clear division of work: Python finds the glossary matches and Groq judges them in context. If that judgment does not add useful context without obscuring the evidence, I should keep the deterministic terminology check and drop AI from that workflow.

When a team asks an AI workflow to review content, the useful question is not only “What did it find?” It is also “What did it inspect, what evidence supports the finding, and what could it not verify?” That is the contract I want these workflows to make clear.
