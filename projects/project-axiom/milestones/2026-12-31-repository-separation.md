# 2026-12-31 — Repository responsibilities

## Decision
Keep two complementary repositories with different responsibilities.

### Kael Learning Log
The learning record and portfolio archive:
- chronological development diary;
- genuine personal understanding and skills developed;
- decisions, iterations, failures, bugs, and fixes;
- screenshots, code excerpts, test evidence, and historical snapshots.

### Project AXIOM
The product repository:
- current implementation and source code;
- releases and version history;
- technical documentation relevant to operating and developing the product.

## Why this separation matters
The product repository should remain focused on the working product. The learning log should preserve the full story of how it was built and what Kael learned. Historical experiments must not accidentally overwrite or replace the current product.

## Next documentation rule
For each meaningful AXIOM milestone, record what was actually done, what was AI-assisted, what was tested, and what Kael can explain independently. Link to product commits or files where possible.

## Status
This is a repository-organisation decision. It does not itself implement new AXIOM capabilities.
