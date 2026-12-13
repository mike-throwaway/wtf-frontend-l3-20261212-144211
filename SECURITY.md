# Security Policy

## Scope

This policy covers the wtf-frontend source in this repository and the site
deployed from it to GitHub Pages. The app is a static, client-side Vue
application; tasting notes are stored only in the visitor's browser
(`localStorage`). See [ARCHITECTURE.md](ARCHITECTURE.md).

## Supported Versions

The project has no numbered releases. Only the latest commit on `main`, which
is what is deployed, receives security fixes. See [SUPPORT.md](SUPPORT.md).

## Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues, pull
requests, or discussions.**

Report privately by either:

1. **GitHub private vulnerability reporting** (preferred): Security tab →
   *Report a vulnerability*
   (<https://github.com/mike-throwaway/wtf-frontend-l3-20261212-144211/security/advisories/new>).
2. **Email**: test@example.com

### What to Include

- Description of the issue and its impact (e.g. cross-site scripting,
  dependency compromise, workflow injection)
- Affected file(s), commit, or URL of the deployed page
- Steps to reproduce, and a proof of concept if you have one
- Browser and version, if relevant

## Response Timeline

| Step | Target |
|------|--------|
| Acknowledge receipt | Within 48 hours |
| Initial assessment and status update | Within 7 days |
| Fix deployed | Within 90 days, sooner for Critical/High severity |

## Coordinated Disclosure

- We confirm the issue, determine affected code, and prepare a fix privately.
- We agree a disclosure date with you; by default, once the fix is deployed
  and no later than 90 days after the report.
- We publish a GitHub Security Advisory for the repository and credit you
  unless you ask us not to.

## Published Vulnerability Information

Confirmed vulnerabilities are published as GitHub Security Advisories at
<https://github.com/mike-throwaway/wtf-frontend-l3-20261212-144211/security/advisories>.

## Vulnerabilities in Dependencies (VEX)

When a vulnerability is reported in a dependency but does not affect this
project (for example, the vulnerable code is not reachable from the app),
we record a "not affected" statement with its justification as an
[OpenVEX](https://openvex.dev/) document in `docs/vex/` in this repository.
Remediation timelines for affected dependencies are in
[docs/DEPENDENCIES.md](docs/DEPENDENCIES.md).
