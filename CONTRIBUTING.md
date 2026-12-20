# Contributing to ARA 2735 — Tracker · River Fish

Thank you for helping improve this local-first, trilingual (EN/PT/ES) river-fish tracking agent.

## Principles
- **Local-first:** no accounts, no tracking, no network calls for core features. Field notes stay on the user's device unless they explicitly export them.
- **Trilingual parity:** every user-facing string, README section, and guide update must exist in English, Portuguese (pt-BR), and Spanish with the same meaning. Do not add a feature in one language only.
- **Field realism:** tracking features must reflect real river conditions — flow, turbidity, temperature, shade, and obstacles — and must never encourage disturbing spawning fish or sharing sensitive locations.

## Development
1. Open `index.html` directly in a browser; there is no build step.
2. Make focused changes and keep the page usable offline.
3. Run the test suite before committing:

```bash
node tests/run.mjs
```

All tests must pass. If you change file layout, update `tests/run.mjs` and the CI workflow together.

## i18n parity checklist
- [ ] EN, PT, and ES strings added or updated together
- [ ] README.md, README.pt-BR.md, and README.es.md kept in sync
- [ ] docs/guide.md sections updated in all three languages
- [ ] No hard-coded user-facing text outside the language tables

## Commits and pull requests
Use clear, imperative commit messages (for example, "Add flood-refuge track filter"). Describe what changed, why, and how you tested it, including the `node tests/run.mjs` result. Small, single-purpose pull requests are reviewed fastest.

## Reporting issues
Include browser, language, river conditions you were modelling, steps to reproduce, and expected versus actual behaviour. Never post exact locations of vulnerable species in public issues.
