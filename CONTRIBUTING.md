# Contributing to Gemini Web Optimizer

Thanks for taking the time to contribute! Below are the guidelines for setting up the project locally, verifying changes, and submitting pull requests.

## Prerequisites
- Node.js 18+ (for running the zero-dependency unit and guardrail test suite)
- A Chromium-based browser (Chrome, Edge, Brave, Opera, or Arc)

## Local Setup
```bash
git clone https://github.com/Raincl-oud/gemini-optimizer-ext.git
cd gemini-optimizer-ext
```

Load the extension locally:
1. Open `chrome://extensions` (or `edge://extensions` / `opera://extensions`).
2. Enable **Developer mode**.
3. Click **Load unpacked** and select this repository folder.
4. Open or reload `https://gemini.google.com/`.

## Development & Verification
This extension has **zero external dependencies** and no build step. Verify syntax, behavior, and CSS/JS guardrails before committing:

```bash
node tests/unit-checks.mjs
```

### Key Architectural Rules
- Stay **Angular-safe**: never detach or reparent Angular-owned DOM nodes; append extension-owned nodes (`data-gopt-owned`) rather than prepending before Angular anchors.
- Follow CSS performance guardrails enforced by `tests/unit-checks.mjs` (no `transition: all`, no `scale(0)`, no `ease-in`, no layout properties in permanent transitions, no `var()` in `transform`, hover rules gated under `@media (hover: hover) and (pointer: fine)`, and `prefers-reduced-motion` support).

## Branch & Commit Conventions
- Create a descriptive branch from `main` (e.g., `feat/folder-shortcuts`, `fix/latex-streaming`).
- Follow [Conventional Commits](https://www.conventionalcommits.org/):
  - `feat:` new user-facing feature
  - `fix:` bug fix or edge-case patch
  - `docs:` documentation or README updates
  - `refactor:` code restructure without behavior change
  - `test:` test additions or updates
  - `chore:` tooling, `.gitignore`, or version/release sync
- Keep each commit focused on one logical change.

## Pull Request Checklist
- [ ] `node tests/unit-checks.mjs` passes with zero errors.
- [ ] No secrets, `.env` files, or release `.zip` archives are committed.
- [ ] `README.md` and `VERSION.md` / `manifest.json` stay accurate for user-facing changes.
- [ ] PR description explains **what** changed and **why**.
