## Purpose

This project is a minimal static website (HTML, CSS, JS). These instructions give an AI coding agent concise, actionable guidance to be immediately productive editing or extending the site.

## Big picture

- Single-page static site rooted at the workspace root:
  - `home.html` — main HTML file (current file contains an <h1> inside the <head> which should be moved into the <body>).
  - `home.js` — project JS (currently empty).
  - `home.css` — project CSS (currently empty).
- No build tool, package manager, or tests detected. Edits are applied directly to these files and previewed in the browser.

## Quick local dev / preview

- Recommended: open `home.html` directly in the browser for quick checks.
- For a file server preview (preferred for relative asset paths), run a simple static server from the project root.
  - Using Python (PowerShell):
    - `python -m http.server 8000` then open `http://localhost:8000/home.html`
  - Or use an editor extension like Live Server to auto-reload on save.

## Project-specific patterns & conventions

- Keep markup, styles, and behavior separated:
  - Link CSS in the `<head>` with `<link rel="stylesheet" href="home.css">`.
  - Include scripts at the end of the `<body>`: `<script src="home.js"></script>` so DOM is available.
- When adding content to `home.html`, ensure semantic HTML and valid structure: move visible content (like `<h1>Meu Site`) into `<body>` — currently it is in the `<head>` which is incorrect.
- `home.js` and `home.css` are intentionally empty placeholders. If you add JS, prefer using `document.addEventListener('DOMContentLoaded', ...)` instead of inline onload attributes.

## Examples (do this in this repo)

- Correct the current heading placement in `home.html`:
  - Move `<h1>Meu Site</h1>` from inside `<head>` into the top of `<body>`.
- Add CSS and JS references (example):
  - In `<head>`: `<link rel="stylesheet" href="home.css">`
  - Before `</body>`: `<script src="home.js"></script>`

## Integration points & dependencies

- No external services or third-party build steps detected. If you add dependencies or a bundler, update this file with exact commands.

## Editing guidance for AI agents

- Only modify these three files unless the user asks for new files.
- Keep changes minimal and well-scoped (single responsibility per commit). Example commit messages: `fix: move h1 into body` or `feat: add navbar and styles`.
- Preserve encoding and DOCTYPE. The project expects a simple, standards-compliant HTML file.
- If adding non-trivial JS/CSS, include a short comment at the file top explaining purpose and any assumptions (e.g., `/* home.js: small DOM helpers for homepage; no frameworks */`).

## What not to do

- Do not introduce a build system, dependencies, or new folders without explicit user approval.
- Do not convert the repo to a framework scaffold (React/Vue/etc.) unprompted.

## Where to look for more context

- Start with `home.html`, `home.js`, `home.css` at the repository root. Those files are the single source of truth.

---
If anything here is unclear or you want the agent to follow stricter rules (commits, code style, tests), tell me what to add and I will update this file.
