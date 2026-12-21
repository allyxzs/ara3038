# Contributing to ARA 3038 — Myth Chronicler

Thanks for helping the Myth Chronicler keep better creature chronicles. This project is deliberately small: one self-contained `index.html`, local-first, trilingual (EN/PT/ES), with no account, server, tracking, or build step.

## Ground rules

- **Local-first stays.** Do not add network calls, analytics, accounts, or external assets. Progress and preferences live in `localStorage` under the `ara3038:` prefix.
- **i18n parity.** Every user-facing string must exist in English, Portuguese, and Spanish with the same meaning. If you add a creature fact, a prompt, or a quiz question in one language, add it in all three.
- **Honest limits.** Keep invention, tradition, and verifiable fact clearly labeled. Never present an invented myth as a real tradition or as history, and never add diagnosis, therapy, or medical guidance.
- **Single file.** Keep the app in `index.html`; supporting material belongs in `docs/` and `examples/`.

## Before you commit

Run the test suite exactly as CI does:

```bash
node tests/run.mjs
```

CI (`.github/workflows/ci.yml`) runs the same command on every push and pull request, and GitHub Pages deploys from `main`. If you change behavior, update `CHANGELOG.md`; if you change usage, update `docs/guide.md` and `examples/scenarios.md` in step, keeping the three languages in parity.

## Accessibility and style

Keep semantic HTML, visible focus states, sufficient contrast, and keyboard-operable controls. Prefer plain, warm language over jargon, name motifs consistently across variants, and credit any published tale or living culture a motif is borrowed from.
