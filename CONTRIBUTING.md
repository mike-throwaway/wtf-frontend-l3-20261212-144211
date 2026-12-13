# Contributing to wtf-frontend

Thanks for your interest in improving the Whiskey Tasting Foundation front
end. This guide covers how to set up the project and what a pull request must
meet before it can be merged.

## Development Setup

Requirements: Node.js 20 (the version CI uses) and npm.

```bash
git clone https://github.com/mike-throwaway/wtf-frontend-l3-20261212-144211.git
cd wtf-frontend-l3-20261212-144211
npm ci            # install exact versions from package-lock.json
npm run dev       # start the Vite dev server with hot reload
npm run build     # production build into dist/
npm run preview   # serve the production build locally
```

## Workflow

1. Fork the repository (or create a branch if you have write access).
2. Create a branch: `git checkout -b feature/short-description`.
3. Make your change.
4. Check it: `npm run build` must succeed, and exercise the change in
   `npm run dev` (see [docs/TESTING.md](docs/TESTING.md)).
5. Open a pull request against `main`.

`main` is protected: changes land only through a pull request with one
approving review and passing required status checks.

## Pull Request Requirements

A pull request is ready for review when:

- [ ] `npm run build` completes without errors or new warnings.
- [ ] The change has been tried in the browser, and the PR description says
      what was tested (for UI changes, include a screenshot).
- [ ] Functional changes add or update automated tests once a test suite
      exists (see [docs/TESTING.md](docs/TESTING.md)); until then, the manual
      test steps in the PR description are required.
- [ ] New dependencies are justified in the PR description and have a licence
      compatible with Apache-2.0 (see [docs/DEPENDENCIES.md](docs/DEPENDENCIES.md)).
- [ ] Code follows the existing style: Vue single-file components, TypeScript
      for new component logic, Tailwind utility classes for styling.
- [ ] Documentation (README, ARCHITECTURE.md) is updated when behaviour or
      structure changes.
- [ ] The PR is focused on one change and commit messages describe *why*.

By contributing, you agree that your contributions are licensed under the
[Apache License 2.0](LICENSE).

## Reporting Bugs

Open an issue at
<https://github.com/mike-throwaway/wtf-frontend-l3-20261212-144211/issues>
after searching for duplicates. Include:

- what you did (steps to reproduce),
- what you expected and what happened instead,
- browser and version, and the commit or date of the deployed site,
- any errors from the browser developer console.

**Do not report security vulnerabilities in public issues**; follow
[SECURITY.md](SECURITY.md).

## Questions

Open an issue, or see [SUPPORT.md](SUPPORT.md).
