---
title: "Consistent documentation pipeline without docs-as-code"
description: "An automated weekly pipeline that drafts release notes and checks every draft against the style guide, built for a team that doesn't work docs-as-code."
author: Valeria Hernandez
year: 2026
portfolio: true
#cover: assets/images/covers/copado-release-notes-pipeline-cover.png
tags:
  - documentation systems
  - ai-assisted workflows
  - vale
  - style guide
  - automation
---

## Summary

Consistency is part of documentation quality, but a style guide only works if someone checks it. In docs-as-code teams, a linter can do that on every change. My team works in Salesforce, Google Docs, and ClickHelp, so the check was manual.

I designed a pipeline that keeps release notes consistent without docs-as-code. Every Monday morning, it collects the week's user stories, drafts release notes for six product groups, and checks each draft against our style guide before I read it. Nothing is published without me. I estimate that it cut my weekly release notes work by about 40%.

- Role: Technical writer, pipeline designer and owner
- Company: Copado
- Timeline: December 2026
- Scope: Weekly release notes for six product groups
- Stack: Claude Code, Vale, Python, Salesforce CLI, Google Docs, ClickHelp, MCP

![Diagram of the pipeline. An automated Monday run fetches stories, routes them, removes customer identifiers, drafts, checks style, and reports. I then review the drafts and approve each step before content reaches Google Docs or ClickHelp, and I publish.](../assets/images/portfolio/copado-release-notes-pipeline.png){: .rounded }

*The automated run ends with drafts to review. Every step after that needs my approval. Select the diagram to enlarge it.*

## Problem

Release notes took me 8 to 12 hours a week, and much of that time went into moving information between tools:

- Collecting: I opened up to about 12 release records a week to find the stories that needed documentation.
- Moving content: I passed stories to an AI model for a first draft, copied the draft into Google Docs for review, and copied it again into ClickHelp.
- Checking style: I compared each draft with the style guide by eye. A manual check depends on how much time and attention is left that week.

The usual fix for the last problem is a linter in a docs-as-code workflow. My team doesn't work that way, so I brought the check to the tools we already had.

## Approach

### 1. Separate the repetitive work from the judgment

Tom Johnson's [course on agent skills](https://idratherbewriting.com/ai/skills.html) helped me identify which parts of my workflow I could delegate to AI. I turned them into nine skills that cover drafting release notes, suggesting updates to existing articles, and recording what was delivered. Deciding what customers need to know stayed with me.

### 2. Let code decide and the model write

A scheduled job pulls the stories from a Salesforce report and sorts them into six product groups with plain Python rules. The model only writes the drafts. The same story follows the same rules every week, and when one lands in the wrong place, I can see which rule put it there.

### 3. Make the style guide a check, not a reminder

I had used Vale, a prose linter, in docs-as-code projects. Vale only needs text files, not a docs-as-code team, so I made the pipeline draft in Markdown and lint the drafts before they go anywhere else.

Two things keep the release notes consistent:

- Structure: every draft follows a release notes template, so readers find the same information in the same place.
- Style: Vale checks each draft against the Google style guide, our own rules, and rules specific to release notes. The model corrects the draft and runs the check again until no errors remain.

### 4. Limit what the automation can do

The unattended run can't reach Google Docs, ClickHelp, or Salesforce. It can only edit that week's drafts, and each draft has a cost cap and a time limit. All customer-related fields are removed before drafting, and any draft that repeats one field is deleted.

### 5. Keep a person at every gate

I start my Mondays reading a report that lists the drafts, the open questions, and anything that failed. From there:

1. I review the drafts for accuracy and cut what customers don't need.
2. When I approve, Claude Code pushes the drafts to Google Docs. I share them with stakeholders for review.
3. After sign-off and my approval, Claude Code creates the topics in ClickHelp and adds the content.
4. I publish.

### 6. Close the feedback loop

Each run records which style rules were triggered. If a rule keeps coming up, I update the skill or the rule, so the same correction doesn't come back every week.

## How I used AI and where I kept control

I designed the pipeline, and Claude Code wrote the code. My part was deciding what to automate, which rules define a good draft, what the model can access, and where a person has to approve.

The first runs shaped those decisions. In one, a story was dropped, but the report still listed its draft as "drafted." Now an empty draft is flagged, a timeout is marked as a failure, and a crash leaves an error file. An automated system has to tell me when it hasn't done the work.

## Results

| Measure | Before | With the pipeline |
|---|---|---|
| Weekly time on release notes | 8–16 hours | About 40% less |
| Finding stories to document | Up to about 12 release records, opened by hand | One report, collected automatically |
| Style guide check | By eye | Automated on every draft |
| Moving content between tools | Copy and paste | Pushed after I approve |
| Publishing | Manual | Still manual, by design |

The time figures are my own estimates, not tracked hours. The change I value most is the style check: it now runs on every draft, including in the weeks when I'm short of time.

I've since extended the style check to product documentation. Those drafts start from different sources, such as feature records and product requirements, and use their own templates for tutorials, how-to guides, and overviews. The style rules stay the same.

## Decisions and trade-offs

- A linter outside docs-as-code: I get automated style checks without changing the tools my team uses. The cost comes after stakeholder review: to check the final text again, I have to bring it from Google Docs back into Markdown and rerun Vale.
- Consistent doesn't mean correct: Vale finds only what is written as a rule. When I compared earlier AI drafts with the published notes, some included internal details or missed an action customers had to take. That's why I review everything before it gets to customers.
- A local job over shared infrastructure: The pipeline runs on my computer, with its history in a local Git repository. That keeps it simple, but it depends on one machine and one person.

## What I'd do next

- Move the checks from my computer to a shared pipeline. I've proposed a workflow where every article goes through a pull request, automated quality checks, and a second writer's review before it's published.
- Track weekly review time and recurring style errors, to replace my estimate with measurements.

A team doesn't need docs-as-code to have consistent documentation. It needs a system that checks every draft, and a person who decides what gets published.
