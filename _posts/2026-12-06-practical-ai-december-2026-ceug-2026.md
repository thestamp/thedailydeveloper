---
layout: post
title: "Practical AI - December 2026"
date: 2026-12-05 12:00:00 -0000
permalink: /ceug2026-practical-ai
categories: [CEUG, Presentations, AI, PrairieDevCon]
tags: [CEUG, Presentations, Practical AI, PrairieDevCon]
excerpt: "Slides from my Practical AI - December 2026 presentation at CEUG 2026 in Vancouver (updated from PrairieDevCon Winnipeg 2026)."
---

I presented **Practical AI - December 2026** at CEUG 2026 in Vancouver, and at PrairieDevCon Winnipeg 2026!

[PowerPoint Slides](/assets/ceug2026/practical-ai-december-2026.pptx)

---

### What This Session Covers

AI tools are fluent, fast, and increasingly embedded in everyday workflows—but fluent output is not the same as a sound decision. This session bridges **strategic AI governance** with **hands-on prompting techniques** so teams can move from raw outputs to accountable outcomes.

---

### 1. Responsibility & AI-Augmented Decision Making
Before writing a single prompt, we need guardrails. Drawing from real-world cautionary incidents and UBC’s *Strategic AI Decision Making* frameworks, this section covers:

* **AI Provides Insights; Humans Make Decisions:** Treating model outputs as hypotheses rather than final verdicts, and choosing the right architecture (**Embedded**, **Hosted Platform**, or **Bespoke**).
* **The Two-Filter Decision Pipeline:**
  * **Filter 1 — The Analytics Question Ladder:** Moving through *Descriptive*, *Diagnostic*, *Predictive*, and *Prescriptive* questions without letting fluent AI language skip the evidence.
  * **Filter 2 — The TRACE Framework:** Stress-testing decisions by **T**argeting the decision, **R**evealing the roots, **A**sking for alternatives, **C**onsidering consequences (false positives vs. false negatives), and **E**xecuting with escalation paths.
* **Guardrails in Practice:** Applying the **5-Criteria Assessment**, watching for bias and automation drift ("rubber-stamping"), and using the **4-Part Recommendation Format** so you never have to say *"because the AI said so."*
* **Academic Advising Walkthrough:** Applying TRACE to a student advising trigger—examining proxy-variable bias, advisor alert fatigue, student experience, and feedback loops.

---

### 2. The Basics: Prompting & Output Control
Practical techniques to turn an LLM from an unpredictable autocomplete into a reliable collaborator:

* **Personas:** Assigning specific roles (e.g., *Director of IT*, *Impatient CEO*, *Service Desk Manager*) to align tone, uncover blind spots, and test assumptions.
* **Managing Hallucinations:** Being a "good boss" by supplying full context, breaking tasks into smaller steps, and explicitly giving the model permission to ask clarifying questions.
* **Formatting Outputs:** Moving from **Telling** (specifying format, length, and tone) to **Showing** (few-shot examples for consistent documentation and ticket formatting).
* **Two-Step Meta Prompting:** Having the AI *"think it through, step by step"* to draft a requirements spec first, then *"walk it through, step by step"* to build the solution—creating living documentation and enabling AI-assisted code reviews.

---

### 3. Next Level: Trees of Thought
Because complex problems rarely yield the right answer on the first pass, this section introduces structured multi-path reasoning:

* **Branching:** Generating three distinct approaches, weighing pros and cons against real constraints, and synthesizing a "Golden Path" (illustrated with a UI architecture decision ahead of an Azure migration).
* **Adversarial Validation:** Running a four-step loop where one persona drafts, a second persona *brutally* critiques, and the first persona analyzes the feedback to produce a stronger final version.

---

### Core Takeaways
1. **Augmentation, Not Replacement** — Keep humans in the loop where stakes and context matter.
2. **Interrogate Fluency** — Polished prose can hide missing data or weak assumptions.
3. **Climb the Ladder** — Never jump from a prediction straight to an automated action without diagnosis.
4. **Own the Outcome** — Models generate options; accountable people make decisions.
