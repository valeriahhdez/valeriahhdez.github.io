---
post: true
date: 2026-08-16
title: Log entry 6 - Building an agentic pipeline for documentation quality
author: Valeria Hernandez
description: Sixth entry in my Engineer the docs series, where I build the first agent in my hybrid documentation quality pipeline.
cover: assets/images/covers/logentry6.png
tags:
  - agentic pipeline
  - docs as code
  - quality gates
  - engineer the docs
---

*This is part of a series where I document building my own docs site from scratch as I go from tech writer to docs engineer, building AI-assisted documentation pipelines.*

The roadmap said “build documentation agents.” This was the point where that stopped being a promising box on a diagram and started requiring actual decisions about what an agent should do, what it should never do, and what happens when it gets things wrong.

I started with a consistency checker. It compares documentation with a glossary and flags terminology that might be inconsistent. Not the most glamorous agent, perhaps, but a useful first one: the task has clear inputs, a concrete reference, and results I can inspect. A sensible place to learn before giving the system more interesting ways to surprise me.

## Let Python find it; let the model judge it

My central design decision was to split the work between deterministic code and an LLM. This not only saves me tokens, it also helps reduce hallucinations.

Python scans the files I have explicitly configured and finds candidate term variations. It can preserve the exact text and line number, which makes the result verifiable. The model then reviews those candidates in context and judges whether they are actually issues.

That distinction matters. A spelling or capitalization variation is not automatically a documentation problem. “Docs-as-code” in a heading may be an acceptable stylistic choice; lowercase “github” in prose may need correcting. A regular expression can find both. Context is needed to decide what to do with them.

I think of it as using a linter for detection and an LLM for judgment. The model does not need to reread an entire document and invent a line number. It gets a smaller set of candidates and a specific job.

That also gives me a useful boundary: Python owns the facts (the deterministic part), like where a match occurs; the LLM handles the contextual decision, where language is less tidy (the non-deterministic part).

## Make the scope explicit

I chose opt-in discovery: only files listed in `agents.yaml` are checked. Exclusion markers let a particular agent skip a file when needed, without disabling every other check.

This inetentional design is about cost control. It is also about making the system's behavior legible. If an agent scans a document, I want that to be because I said so, not because I gave it a broad default. In the token economy, “surprise, I checked everything” is not the kind of surprise anyone needs.

I put settings, such as which documents to scan and the glossary path, in the `agents.yaml` file separate from the Python logic. That gives me one place to review what each agent is configured to do.

## Build the shape before the clever part

Before wiring in the real scanner and model call, I built an entry point that loaded the configuration and glossary, passed mocked documents and issues through the flow, and formatted a report. In other words, some of the plumbing was real; the agent's judgment was not yet invited to the meeting.

That first skeleton let me check whether the pieces fit together before adding API behavior. It also made the boundaries visible: load configuration, find documents, analyze them, format the result. I could implement and inspect those steps independently instead of starting with one large function that did everything and explained nothing.

The next step was extracting configuration and glossary loading into a reusable module, with validation for missing files, invalid YAML, and incomplete data. When I later found mismatches between names assumed by the new code and names in the existing files, the lesson was familiar: a design is only useful if its implementation can see the system it is joining. “I assumed the field was called `marker`” is a very small sentence with a surprisingly large debugging radius.

## Keep failures visible and deployment safe

I also had to decide what failure should mean. A missing or invalid glossary is a setup problem, so the system should fail clearly rather than claim to have checked terminology without its source of truth. A model timeout or malformed response is different: the deterministic pass still found candidates, so those can be returned as unverified warnings for a person to review.

The broader pipeline is intended to report issues without blocking deployment. These agents are there to support editorial review, not silently rewrite documentation or hold a site hostage because an API had a bad afternoon. Structured outputs and human review make the result inspectable; they do not make the model infallible.

## What this first pass established

The skeleton did not prove that the model would make good judgments or that the workflow would behave perfectly in CI. It established a shape I could test: configured discovery, deterministic detection, contextual validation, and a report a human can inspect.

That gave me a pattern to try on the real consistency checker. The most useful next question was no longer “Can I build an agent?” It was “Can this division of work reduce noisy findings without hiding the evidence behind them?”

Next up: implementing the consistency checker, learning where exact matching ends and context begins, and putting the first version through its paces.
