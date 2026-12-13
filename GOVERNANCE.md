# Governance

## Model

wtf-frontend uses a **BDFL** (benevolent dictator for life) model. The
project lead makes final decisions on direction, scope, and what is merged.

## Roles

### Project Lead (Maintainer)

Current: **@mlieberman85**

Responsibilities and permissions:

- Sets the project's direction and roadmap.
- Reviews and merges pull requests; is the default code owner for every file
  (see [CODEOWNERS](CODEOWNERS)).
- Administers the repository: branch protection, GitHub Actions, GitHub Pages,
  and secrets.
- Receives and handles security reports as described in
  [SECURITY.md](SECURITY.md).
- Decides on releases and dependency updates, including Dependabot PRs.

### Contributors

Anyone who opens an issue or pull request.

Responsibilities and permissions:

- Follow [CONTRIBUTING.md](CONTRIBUTING.md), including its pull request
  requirements.
- Can open issues and pull requests; cannot push to `main` or merge.

## Decision Making

- **Routine changes** (bug fixes, dependency updates, docs): merged by the
  project lead after review and passing checks.
- **Significant changes** (new features, new dependencies, changes to how data
  is stored): proposed in an issue first; the project lead decides after
  discussion.
- **Changes to this document or to security policy**: made by pull request
  and decided by the project lead.

## Becoming a Maintainer

The project lead may invite sustained, high-quality contributors to become
maintainers. Doing so updates this file and [CODEOWNERS](CODEOWNERS) in the
same pull request.

## Related Documents

- [Contributing Guide](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Support](SUPPORT.md)
