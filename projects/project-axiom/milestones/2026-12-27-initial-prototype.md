# 2026-12-27 — Initial AXIOM prototype

## Goal
Establish an initial working foundation for a personal AI assistant.

## What was built
The first prototype used:
- `index.html` for the page structure;
- `style.css` for presentation;
- `script.js` for browser-side interaction;
- a Node.js/Express backend in `backend/server.js`;
- the Gemini API called from the backend.

The API credential was kept in a backend environment file rather than frontend code.

## Development approach
Kael supplied requirements and desired behaviour, then used AI-generated code in VS Code, implemented it, and tried the result. This was AI-assisted development, not a claim that every line was independently authored.

## Known limitations identified later
- Conversation context was limited to the current session.
- The browser did not have unrestricted local computer access.
- There was one direct model request rather than specialist-agent orchestration.
- The assistant did not run proactive background missions.

## What I want to understand
- The full request path from browser to backend to Gemini and back.
- Why the API key belongs on the backend.
- How frontend state and conversation history are handled.

## Evidence
The initial product source is preserved in the [Project AXIOM repository](https://github.com/kael-cybr/project-axiom).

## Accuracy note
This entry records the known initial architecture and later audit findings. Add personal reflections and screenshots when available; do not invent details about tests or bugs.
