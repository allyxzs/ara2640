# Contributing to ARA 2640 — Mountaineer · Earthquakes

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth and climate agent. Contributions of code, documentation, translations and field-informed examples are welcome.

## Ground rules

- **Local-first:** the page must work by opening `index.html` or via GitHub Pages, with no account, server, tracking or required network calls. User notes stay in the browser unless the user exports them.
- **Trilingual parity (i18n):** every user-visible string, label, prompt and checklist must exist in English, Portuguese and Spanish. When you add or change text in one language, update the other two in the same change and check that language switching updates the whole interface.
- **Safety and accuracy:** earthquake and mountain guidance is educational. Cite official geological or rescue sources for factual claims, never present estimates as official warnings, and keep advice conservative for high camps, ridges and glaciers.
- **Small, focused changes:** one topic per commit or pull request, with a clear message such as `Add aftershock checklist to guide`.

## Running the tests

```bash
node tests/run.mjs
```

Run this before and after your change. The tests check required files, trilingual markers and the Mountaineer/Earthquakes identity of the page. CI runs the same command on every push and pull request.

## Making a change

1. Open `index.html` locally and reproduce or explore the behaviour in all three languages.
2. Edit the smallest set of files that solves the problem; keep `docs/guide.md` and `examples/scenarios.md` consistent with the interface.
3. Run `node tests/run.mjs` and fix any failures.
4. Describe what changed, why, and how you verified it, noting any translation decisions.

## Translations

Prefer natural, field-tested wording over literal translation. Keep units, magnitudes and place names consistent across languages, and flag any term you are unsure about so a native speaker can review it.
