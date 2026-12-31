# Project AXIOM — Learning Archive

> The chronological engineering diary of building Project AXIOM: what was explored, decided, implemented, tested, fixed, and genuinely understood.

**Product repository:** [kael-cybr/project-axiom](https://github.com/kael-cybr/project-axiom)

## Purpose of this archive

This directory records the *journey* behind AXIOM. It is not the product's source-code repository and should not become a second copy of the live application.

Use it to preserve:
- dated milestones and meaningful development sessions;
- design decisions, alternatives considered, and reasons;
- experiments, bugs, failed approaches, and fixes;
- screenshots, snippets, diagrams, and other technical evidence;
- what Kael actually understood and can explain, plus what remains uncertain;
- skills and concepts developed along the way.

AI assistance can be documented honestly: distinguish requirements supplied, code generated with assistance, tests actually performed, and concepts independently understood. Do not present generated code as independently authored or claim unverified understanding.

## Archive structure

- `milestones/` — chronological entries for meaningful project events.
- `versions/` — historical snapshots or references to significant versions, kept separate from the current product.
- `decisions/` — important architecture and product decisions, including later revisions.
- `evidence/` — screenshots, test output, diagrams, and other supporting material.

Add folders and files as the project grows. Do not create empty claims just to fill the structure.

## Current baseline

The first implementation is a browser-based prototype using HTML, CSS, and JavaScript, with a Node.js/Express backend calling the Gemini API. Its tracked source is maintained in the product repository.

The initial audit identified four major gaps:
1. Persistent cross-session memory.
2. A permission-controlled tool/execution layer.
3. Specialist-agent collaboration.
4. Proactive/background operation.

The chosen memory direction is **hybrid**: short-lived working context plus useful long-term memories, with user approval for sensitive or uncertain information. This is a design direction, not an implemented feature.

## How to write each milestone

Use this structure where it applies:

1. **Date and milestone**
2. **Goal / why it mattered**
3. **What happened** — actions and implementation, with links to relevant product commits/files.
4. **Decisions and reasoning**
5. **Problems, experiments, and fixes**
6. **What I understand now** — written in Kael's own words.
7. **Evidence** — screenshots, diffs, test results, or diagrams.
8. **Still unclear / next steps**

Keep entries factual. If a detail, test, or understanding has not been confirmed, label it as unknown or pending.

## Chronological milestones

- [Initial concept and web prototype](milestones/2026-12-27-initial-prototype.md)
- [GitHub publication and project baseline](milestones/2026-12-27-github-baseline.md)
- [Repository roles and architecture direction](milestones/2026-12-31-repository-separation.md)

**Observe. Understand. Build. Improve.**
