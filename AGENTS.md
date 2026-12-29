# Agent Guide — ep_cursortrace

Show cursor/caret movements of other users in real time.

<!-- BEGIN etherpad-shared-rules -->
## Shared Etherpad rules

This plugin follows Etherpad core's agent rules: https://github.com/ether/etherpad/blob/develop/AGENTS.md (section "Rules for plugin repositories"). The most important ones are copied below for agents that can't follow links. Don't edit this block here: change it in core (`bin/plugins/lib/agents-shared-rules.md`). CI fails when this copy differs from core's.

- **Name:** the project is "Etherpad". Never call it "etherpad-lite" in new text.
- **i18n:** every user-facing string (text, `title`, `aria-label`, `placeholder`, alt text, error messages) goes through i18n, e.g. `data-l10n-id` with the key in `locales/en.json`. Only edit `en.json`; other languages come from translatewiki. Don't put a hardcoded English `aria-label` next to a `data-l10n-id`.
- **Tests:** every bug fix ships with a regression test in the same commit. Never edit an existing test just to make it pass; fix the code instead.
- **UI changes:** a human clicks through the change on a running instance before the PR is opened, and the PR includes screenshots of the changed element.
- **Branches:** work on a feature branch and open a PR. Never push to the default branch.
- **PRs:** conventional title (`fix: …`, `feat: …`, `docs: …`) and a short, plain description. Say which AI tool wrote the code, and add its Co-Authored-By trailer to commits.
- **Node:** `engines.node` is `>=22`.
- **Compatibility:** don't break existing pads, export formats or settings. New features are off by default.
<!-- END etherpad-shared-rules -->

## Tech stack

* Etherpad plugin framework (hooks declared in `ep.json`)

## Project structure

```
ep_cursortrace/
├── AGENTS.md
├── CONTRIBUTING.md
├── coalescer.js
├── docs/
├── ep.json
├── handleMessage.js
├── package.json
├── static/
│   ├── css/
│   ├── js/
│   ├── tests/
```

## Helpers used

_None — `ep_plugin_helpers` is not a dependency. Adoption is part of the helpers-adoption sweep (Phase 4)._


## Helpers NOT used

_To be audited in the helpers-adoption sweep (Phase 4)._


## Running tests locally

`ep_cursortrace` runs inside Etherpad's test harness. From an etherpad checkout that has installed this plugin via `pnpm run plugins i --path ../ep_cursortrace`:

```bash
# Backend (Mocha) — harness boots its own server
pnpm --filter ep_etherpad-lite run test

# Playwright — needs `pnpm run dev` in a second terminal
pnpm --filter ep_etherpad-lite run test-ui
```

## Standing rules for agent edits

* PRs target `main`. Linear commits, no merge commits.
* No nested interactive elements (no `<button>` inside `<a>`).

## Quick reference: hooks declared in `ep.json`

* Server: `handleMessage`
* Client: `aceEditorCSS`, `aceInitInnerdocbodyHead`, `postAceInit`, `aceEditEvent`, `handleClientMessage_CUSTOM`

When adding a hook, register it in both `ep.json` *and* the matching `exports.<hook> = ...` in the JS file.
