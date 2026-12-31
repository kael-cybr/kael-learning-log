# 2026-12-27 — GitHub baseline

## Goal
Put the initial AXIOM product under version control and publish it to its dedicated repository.

## What happened
- Initialized Git in the local project.
- Added the GitHub remote for `kael-cybr/project-axiom`.
- Added ignore rules for environment files, dependency folders, build output, and logs.
- Checked that the backend environment file and `node_modules/` were ignored.
- Checked staged changes for whitespace errors.
- Committed the initial source and pushed the `master` branch.

## Initial commit
- Commit: `8c414d7f2c32b0ca489591aaf444620b1516bc15`
- Message: `Initial Project AXIOM version`

## Security lesson
The Gemini API key must remain private. Before future commits or pushes, verify that `.env` and `node_modules/` are still excluded. Never paste the key into chat or commit it.

## What I want to understand
- The roles of the working tree, staging area, commit, remote, and branch.
- How ignore rules affect what Git tracks.
- How to inspect a commit before pushing.
