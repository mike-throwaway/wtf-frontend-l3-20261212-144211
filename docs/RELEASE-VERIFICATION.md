# Verifying Releases

## Current State

wtf-frontend does not publish versioned releases or downloadable artifacts.
The only distributed output is the static site that
`.github/workflows/deploy-to-pages.yaml` builds and deploys to GitHub Pages
from `main`.

## Verifying What Is Deployed

- **Source**: every deployment comes from a commit on `main`, which is
  protected. Changes reach it only through a reviewed pull request with
  passing required checks.
- **Build provenance**: the Pages deployment for a given commit appears in the
  repository's *Actions → Deploy static content to Pages* run history, which
  records the commit SHA, the workflow file, and the uploaded artifact.
- **Commit authorship**: GitHub shows a *Verified* badge on commits and merges
  signed by a key registered to the author's account. Check the badge on the
  merge commit for the deployed SHA.
- **Source provenance**: `.github/workflows/compute_slsa_source.yml` computes
  SLSA source attestations on each push to `main`.

## If Releases Are Introduced

Any future release will be published as a signed Git tag, and its build
artifacts will be attested with GitHub artifact attestations (Sigstore), so
users can verify it with:

```bash
git tag -v <tag-name>
gh attestation verify <artifact> --repo mike-throwaway/wtf-frontend-l3-20261212-144211
```
