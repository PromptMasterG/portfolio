---
layout: case-study
title: Prompt Master G
project: prompt-master-g
description: Prompt Master G is a free browser tool by Dr Xanqunnes Nursingh that writes one shot idea as the prompt each AI video and image model prefers.
dek: A free browser tool that writes one shot idea as the prompt each AI video and image model prefers, and the one place a visitor can try my work today.
og_image: assets/prompt-master-g/builder-v3.png
screens:
  - assets/prompt-master-g/builder-v3.png
  - assets/prompt-master-g/models-v3.png
  - assets/prompt-master-g/guide-v3.png
role: Designer and owner. I rebuilt it in December 2026, after the model line-up changed.
period: Live. Rebuilt and checked on 2 Dec 2026.
stack: A static web application that runs in the browser, with model profiles, guides and a change log beside it.
scale: [pmg-models, pmg-templates, pmg-guides]
key_facts: [pmg-models, pmg-templates, pmg-guides]
ledger: [pmg-models, pmg-templates, pmg-guides]
facts: [pmg-models, pmg-templates, pmg-guides]
---

## The problem

Every AI video and image model wants its prompt written a little differently. One wants a short statement of intent, another labelled shots, another symbols for music and speech. The line-up also changed fast in 2026: Google is moving from Veo to Gemini Omni, and Sora has been discontinued. A prompt written for last year's model can quietly stop working.

The first version of this tool wrote Veo 3 prompts only. I rebuilt it so that one description of a shot can be written for each model, and so that every model fact it relies on carries a source and a date. It is free for anyone to use.

## What it does

- Writes one shot description as a separate prompt for each model: {% include fact.html id="pmg-models" %} in the builder.
- Applies each model's own rules for order, dialogue format, camera syntax, multi-shot and exclusions.
- Checks each prompt against that model's published limits and warns about common mistakes.
- Starts from {% include fact.html id="pmg-templates" %}, with plain-language explanations of each term.
- Saves, opens and shares shots, and opens files saved by the first version.
- Publishes a dated, sourced profile for each model, beside {% include fact.html id="pmg-guides" %}, a glossary and a change log.
- Runs entirely in the browser, so prompts never leave it.

## How it works {#how}

```mermaid
flowchart TD
  A[Shot description] --> B[Compiler]
  C[Model profiles with sources and dates] --> B
  B --> D[One prompt per model]
  B --> E[Warnings and limit checks]
  A --> F[Save, open or share link]
```

<p class="figcap">Components and data flow, in plain English. Everything happens in the visitor's browser.</p>

The shot description is plain data. A compiler reads each model's profile, rephrases the description to that model's rules, and returns the prompt with its warnings. The profiles are data too, each with sources and a checked date, so a model change is an edit to one profile and a test.

## Decisions and trade-offs

**Everything in the browser.** Prompts never leave the browser, so no server holds them. The price is that the tool cannot learn from what visitors write.

**One description, many models.** The person decides once and the compiler handles the differences. The price is that it only knows what the makers have published, not how a model treats a particular idea.

**A source and a date on every fact.** Model facts go stale within weeks. The price is upkeep: a model change means editing its profile and the guides that mention it.

**Saying when I do not know.** Where documentation disagreed or could not be read, the page says so. The price is pages that look less certain than a competitor's.

**A free tool as a portfolio piece.** It is the only project of mine a stranger can try today, so it carries the weight of proof for anyone who does not take my word.

## Verification and results {#verification}

{% include ledger.html ids=page.ledger caption="Prompt Master G evidence ledger" %}

The three figures were counted on the live tool on the date shown. The compiler, the shot file format, the checks and the share links are covered by automated tests. The loader for first-version files is tested against files built from that format, not every file a visitor might have.

The prompts follow each maker's published guidance. I have not generated video or images on every model, so the site calls them examples of structure, not promised results. I do not report usage figures here.

## What went wrong and what I corrected

Reviewing screenshots of the finished site, I found two slips: a model name that repeated its own version number, and a missing space in an intro line. I fixed both the same day.

My hosting platform's link check also rejected the first publish, because the not-found page declared an address that does not exist. My own checker had missed it because it looked at links, not share-address tags. I corrected the page.

## Skills this demonstrates

- Public communication, through sourced guides and a free tool for AI video and image creators.
- Prompt engineering across video and image models, with each model's rules tested.
- Research with honest limits: a source and a date for each fact.
- Product thinking: a privacy design in which prompts never leave the browser.
- Delivery of a live tool that a stranger can open and judge.

## What I would do next

- Run real generations on each model, so the example prompts can be marked as tested.
- Find a way to learn how the tool is used without breaking the promise that prompts stay in the browser.

## Access {#access}

<div class="access" markdown="1">
The tool is live at [veopromptai.netlify.app](https://veopromptai.netlify.app){:rel="noopener noreferrer"} and free to use.

The source is private. I am happy to walk through it live.
</div>
