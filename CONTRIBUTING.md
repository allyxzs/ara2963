# Contributing to ARA 2963 — Everyday Guide · Neighborhood

Thanks for helping the Everyday Guide make daily life smoother. ARA 2963 is a local-first, trilingual (EN/PT/ES) home and everyday agent that runs as a single static page.

## Principles
- **Local-first:** no accounts, no servers, no tracking. Routes, contacts and notes stay in the browser (local storage) and must never be sent anywhere.
- **Trilingual parity (i18n):** every user-visible string must exist in English, Portuguese (pt-BR) and Spanish (es) with the same meaning and tone. Update all three languages in the same commit, and mirror changes in `README.md`, `README.pt-BR.md` and `README.es.md`.
- **Static and dependency-free:** `index.html` must work opened directly from disk and on GitHub Pages. No build steps or external requests.

## Before you commit
Run the test suite:

```sh
node tests/run.mjs
```

All checks must pass. The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request.

## Making changes
1. Keep commits small and focused, with clear messages (e.g. "Add errand route grouping").
2. Test the page in all three languages and at mobile width.
3. Update `docs/guide.md` and `examples/scenarios.md` when behavior changes.
4. Add a line to `CHANGELOG.md` under "Unreleased".

## Reporting issues
Describe the language, browser, what you expected and what happened. Please anonymize personal contacts and addresses in screenshots.
