# Architecture

## Overview

`wtf-frontend` is the web front end for the Whiskey Tasting Foundation: a
single-page application for recording and browsing whiskey tasting notes. It
is built with Vue 3 (`<script setup>` / Options API SFCs), Vite, and Tailwind
CSS, and is deployed as static files to GitHub Pages.

There is no backend. All user data lives in the visitor's own browser
(`window.localStorage`); nothing is sent to a server.

## Components

| Component | Path | Responsibility |
|-----------|------|----------------|
| Entry point | `src/main.js` | Creates the Vue app, loads global styles, mounts `App` on `#app` |
| App shell | `src/App.vue` | Holds the list of notes and the selected note; loads notes from `localStorage` on mount; persists edits |
| Note form | `src/components/WhiskeyForm.vue` | Create/edit form for a tasting note; tasting-label input via Tagify; saves new notes and user-defined labels to `localStorage` |
| Note list | `src/components/NoteSummary.vue` | Renders the list of saved notes; emits `note-selected` |
| Note detail | `src/components/NoteDetail.vue` | Shows one note; switches to `WhiskeyForm` for editing; emits `note-updated` |
| Data type | `src/types/tasting_note.ts` | `TastingNote` shape: name, type, location, private-bottling flag/company, labels, free-text notes |
| Styles | `src/style.css`, `tailwind.config.js`, `postcss.config.js` | Tailwind configuration and global CSS |

## Actors

| Actor | Description | Interactions |
|-------|-------------|-------------|
| Visitor | Anyone who opens the GitHub Pages site | Creates, views, and edits tasting notes stored in their own browser |
| Maintainer | Project owner (see [GOVERNANCE.md](GOVERNANCE.md)) | Reviews and merges pull requests to `main` |
| GitHub Actions | CI/CD | `deploy-to-pages.yaml` builds with `npm ci && npm run build` and publishes `dist/` to Pages on every push to `main`; `OSPS-*` workflows check repository security settings |
| Dependabot | Dependency automation | Opens weekly update PRs for npm packages and GitHub Actions |

## Data Flow

```
Visitor ──▶ WhiskeyForm ──▶ localStorage["submissions"], localStorage["newLabels"]
   ▲                                   │
   └──── NoteSummary / NoteDetail ◀── App.vue (refreshNotes on mount / submit)
```

1. **Input**: the visitor fills in `WhiskeyForm`; tasting labels come from a
   built-in list plus labels the visitor has added before.
2. **Persist**: on submit, the note is appended to the `submissions` array and
   any new labels to the `newLabels` array, both JSON-serialised in
   `localStorage`.
3. **Read**: `App.vue` reloads `submissions` and passes it to `NoteSummary`;
   selecting a note shows it in `NoteDetail`.
4. **Edit**: `NoteDetail` re-uses `WhiskeyForm`; `App.vue` replaces the note
   (matched by `whiskeyName`) and rewrites `submissions`.

## Security Boundaries

- **Browser origin**: data never leaves the visitor's browser; it is isolated
  per origin by `localStorage`. Anyone with access to the browser profile, or
  script running on the same origin, can read it.
- **Rendering**: note fields are rendered with Vue text interpolation
  (`{{ }}`), which HTML-escapes values. No `v-html` is used.
- **Supply chain**: third-party npm packages are bundled into the site at
  build time, so a compromised dependency runs on the site's origin. See
  [docs/DEPENDENCIES.md](docs/DEPENDENCIES.md).
- **Deployment**: only the `deploy-to-pages.yaml` workflow, triggered from
  `main`, has `pages: write`; `main` is protected and requires a reviewed pull
  request.

See [docs/threatmodel/SUMMARY.md](docs/threatmodel/SUMMARY.md) for the threat
model.
