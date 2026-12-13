# Testing

## Current State

The project does not yet have an automated test suite; `package.json`
defines no `test` script. The checks below are what every change must pass
today.

## Prerequisites

- Node.js 20 and npm
- `npm ci`

## Required Checks

1. **Build**: `npm run build` must succeed. CI runs the same build in
   `.github/workflows/deploy-to-pages.yaml` on every push to `main`.
2. **Manual smoke test** in `npm run dev` (or `npm run preview` for the
   production build):
   - Create a note with every field filled, including a new tasting label.
   - Reload the page; the note and the new label are still there.
   - Select the note; the detail view shows every field.
   - Edit the note and save; the change persists after reload.
   - Toggle "Private Bottling" and check the bottling-company field shows
     and hides.

Clearing site data in the browser resets `localStorage` to a clean state.

## Test Policy

- Every pull request that changes behaviour must describe how it was tested.
- Once an automated suite is added, major and functional changes must add or
  update tests in it, and bug fixes must include a regression test.

## Adding Automated Tests

The intended setup is [Vitest](https://vitest.dev/) with
[@vue/test-utils](https://test-utils.vuejs.org/), which integrate with the
existing Vite configuration:

- add a `"test": "vitest run"` script to `package.json`,
- place tests next to components as `*.spec.ts`,
- run the suite in a pull-request workflow so it can be a required status
  check on `main`.
