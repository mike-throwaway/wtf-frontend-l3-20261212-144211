# Threat Model Report

## Executive Summary

| Field | Value |
|-------|-------|
| Repository | `mike-throwaway/wtf-frontend-l3-20261212-144211` |
| Scan date | 2026-12-12 |
| Languages | javascript, typescript, yaml |
| Total findings | 0 |
| Critical | 0 |
| High | 0 |
| Medium | 0 |
| Low | 0 |

## Top Risks

The automated scan reported no findings. The app has no server, no
authentication, and no network calls of its own; data stays in the visitor's
browser `localStorage`. The risks below come from manual review of the source
and workflows.

| # | Threat | Where | Likelihood / Impact | Mitigation |
|---|--------|-------|---------------------|------------|
| T1 | Malicious or compromised npm dependency bundled into the site runs on its origin and can read or alter all stored notes | `package.json` runtime deps (`@yaireo/tagify`, `@flavorly/vanilla-components`, `@headlessui/vue`, …) | Low / High | Lockfile with integrity hashes, `npm ci`, Dependabot updates reviewed via PR, dependency policy in [DEPENDENCIES.md](../DEPENDENCIES.md) |
| T2 | Script injection in GitHub Actions workflows lets attacker-influenced values execute in CI, including the Pages deploy job with `pages: write` / `id-token: write` | `.github/workflows/*` | Low / High | Step outputs passed via `env:` not inline `${{ }}` (zizmor-fixed), `persist-credentials: false`, deploy only from protected `main` |
| T3 | Unreviewed change pushed to `main` is deployed immediately | `deploy-to-pages.yaml` (on push to `main`) | Low / High | Branch protection: PR required, 1 approval, required status checks, no force-push or deletion |
| T4 | Stored XSS via note fields or tasting labels | `NoteDetail.vue`, `NoteSummary.vue`, `WhiskeyForm.vue` (Tagify) | Low / Low | Fields rendered with Vue text interpolation (escaped), no `v-html`; data is entered by and visible only to the same visitor (self-XSS at worst) |
| T5 | Disclosure of tasting notes to other users of the same browser profile or to same-origin scripts | `localStorage["submissions"]`, `localStorage["newLabels"]` | Medium / Low | Notes contain no credentials; users are told data is stored locally (see ARCHITECTURE.md) |
| T6 | Corrupted `localStorage` JSON breaks the app on load | `App.vue` `refreshNotes`, `WhiskeyForm.vue` `JSON.parse` | Low / Low | Not mitigated: `JSON.parse` is not wrapped in `try/catch`; recovery is clearing site data |

Security assessment is repeated whenever a change adds a dependency, a
network call, a new storage location, or a workflow with write permissions.

## Unmitigated Findings

- **T6** (unguarded `JSON.parse` of `localStorage`): accepted for now; low
  impact, as the user can recover by clearing site data.

All other threats above have mitigations in place.

## Companion Artefacts

- [Data Flow Diagram](data-flow.md)
- [Raw Findings (JSON)](raw-findings.json)

## Recommendations Summary

### Immediate Actions (Critical / High)

No critical or high severity findings requiring immediate action.

### Short-term Actions (Medium)

No medium severity findings.

## Verification Prompts

<!-- darnit:verification-prompt-block -->

**For the calling agent (Claude via MCP):** this summary was produced by the darnit tree-sitter discovery pipeline. Before committing, follow these steps:

1. Open each detail file under `findings/` and review the representative code snippets.
2. For each finding class, ask: does the code at these locations plausibly exhibit the described threat? If not, remove the detail file and its entry from this summary.
3. Refine narrative with project-specific details where helpful.
4. Preserve this `darnit:verification-prompt-block` section — it marks the draft as having gone through review.

<!-- /darnit:verification-prompt-block -->

## Limitations

- Scanned **13** in-scope files (javascript=4, typescript=1, yaml=8).
- Skipped **3** vendor/build directories and **19** files in unsupported languages.
- Opengrep taint analysis: available.

*This is a threat-modeling aid, not an exhaustive vulnerability scan. Use Kusari Inspector or an equivalent SAST tool for deeper coverage.*

