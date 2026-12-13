# Dependency Management

## Selection

wtf-frontend depends on npm packages declared in `package.json`:

- **Runtime** (bundled into the deployed site): `vue`, `@headlessui/vue`,
  `@flavorly/vanilla-components`, `@popperjs/core`, `@yaireo/tagify`, and the
  `@tailwindcss/*` plugins.
- **Build-time only**: `vite`, `@vitejs/plugin-vue`, `tailwindcss`,
  `postcss`, `autoprefixer`.

Before a new dependency is added, the pull request must say why it is
needed. The dependency must:

- be actively maintained (recent releases, issues being answered),
- have a licence compatible with Apache-2.0 (MIT, BSD, ISC, Apache-2.0, or
  similar permissive licences; no copyleft licences in runtime
  dependencies),
- not duplicate functionality already provided by an existing dependency.

Runtime dependencies run on the site's origin with full access to its
`localStorage`, so they get more scrutiny than build-time tools.

## Obtaining

- Dependencies are installed from the public npm registry.
- `package-lock.json` is committed and pins exact versions and integrity
  hashes. CI installs with `npm ci`, which fails if the lockfile and
  `package.json` disagree.
- GitHub Actions used in workflows are referenced by tag and updated through
  Dependabot.

## Tracking and Updates

[Dependabot](../.github/dependabot.yml) checks weekly for updates to npm
packages and GitHub Actions and opens pull requests. They go through the
same review and required checks as any other change.

## Remediation Thresholds

When a vulnerability or licence problem is found in a dependency, through
Dependabot, `npm audit`, or a report:

| Severity | Remediate within |
|----------|------------------|
| Critical | 48 hours |
| High | 7 days |
| Medium | 30 days |
| Low | Next routine update |

A licence violation in a runtime dependency is treated as High.

If no fixed version exists, the maintainer assesses whether the vulnerable
code is reachable in this app, then either replaces the dependency, applies a
workaround, or records the decision to accept the risk in the tracking issue.

Before a change is deployed, known Critical or High findings must be
resolved or explicitly accepted in the pull request.
