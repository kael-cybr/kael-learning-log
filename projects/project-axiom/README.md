# Project AXIOM — Learning Record

> A practical record of the concepts, decisions, implementation work, and open questions encountered while building Project AXIOM.

## Project overview

Project AXIOM is an evolving personal AI assistant project. The long-term vision includes natural voice interaction, persistent memory, permission-controlled tools, specialist agents, and proactive assistance.

The current application is an early web-based prototype connected to the Gemini API through a Node.js backend. The project is being developed incrementally: first establishing a working foundation, then adding capabilities as separate, testable layers.

**Project repository:** [kael-cybr/project-axiom](https://github.com/kael-cybr/project-axiom)

## Current implementation

The initial version contains:

- `index.html` — the web application's page structure.
- `style.css` — presentation and layout.
- `script.js` — browser-side application logic.
- `backend/server.js` — Node.js backend.
- `backend/package.json` and `backend/package-lock.json` — backend dependencies and dependency lockfile.
- Environment configuration for the Gemini API key, kept out of version control.

The initial source code was committed to Git and pushed to the dedicated GitHub repository.

## Concepts encountered

This project has provided practical exposure to the following areas. This list records topics encountered; it does not claim mastery of them.

### Web application structure

- Separating page structure (HTML), styling (CSS), and browser behaviour (JavaScript).
- Understanding that browser-side code and backend code run in different environments.
- Using a backend as an intermediary between the browser and an external AI API.

### APIs and backend integration

- Connecting an application to the Gemini API.
- Keeping API credentials in environment configuration rather than exposing them in frontend code.
- Using a Node.js backend to handle requests that require a secret API key.

### Git and GitHub

- Initializing a local Git repository.
- Adding a GitHub remote.
- Creating a `.gitignore` to exclude environment files and dependency folders.
- Checking ignored files before staging.
- Staging selected files, configuring repository-local commit identity, committing, and pushing to GitHub.

### AI-assisted development

The project is being built with AI assistance. Requirements and desired behaviour are specified, generated code is tried in VS Code, and the implementation is evaluated through testing and iteration.

An important learning goal is to understand the architecture and the purpose of each component rather than treating generated code as automatically correct.

## Current limitations and engineering questions

The first prototype is intentionally limited. The following are identified areas for future investigation and implementation:

1. **Persistent memory:** conversation context does not yet have a complete cross-session memory architecture.
2. **Tool access:** the browser application does not have unrestricted access to the local computer. Future computer and file operations should go through a backend tool layer with allowlists, permission checks, and approval for sensitive actions.
3. **Agent collaboration:** the current design does not yet include a specialist-worker orchestration system.
4. **Proactive operation:** the assistant primarily responds to user requests; scheduled or background missions are future work.

These are roadmap items, not features claimed to be implemented.

## Architectural direction

The current proposed development order is:

1. Design and implement persistent memory.
2. Introduce a permission-controlled tool layer.
3. Explore specialist agents and task delegation.
4. Add proactive background workflows and notifications.

For memory, the selected direction is **hybrid**: combine short-lived working context, useful long-term memories, and explicit user approval for sensitive or uncertain information. The first implementation has not yet been completed; storage technology and schema still need to be evaluated against the existing backend.

## What to learn next

- Understand the existing request flow between the frontend, backend, and Gemini API.
- Learn the fundamentals of relational databases and SQLite.
- Understand CRUD operations and data modelling.
- Explore memory extraction, retrieval, and relevance.
- Learn how to design safe, permission-scoped backend tools.

## Learning record

This page is a starting overview, not a claim that every topic above is fully understood. As the project develops, add dated entries describing specific tasks, what was explored, what was implemented, what can now be explained independently, and what remains unclear.

**Build carefully. Test honestly. Understand what you ship.**
