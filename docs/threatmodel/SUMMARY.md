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

No findings to report.

## Unmitigated Findings

All findings have been mitigated, accepted, or marked as false positives.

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

