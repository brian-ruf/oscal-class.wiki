# Publishing to PyPI

Releasing is split across GitHub Actions workflows, with the **tag** as the dividing line:
pre-tag work (validation and the support-data refresh) runs in CI on `main`; the
**Release** workflow (tag-triggered) builds the artifact, its SBOM, and the **immutable**
GitHub Release; and a separate, manually-dispatched **Publish to PyPI** workflow uploads the
release's exact artifacts to PyPI and can be safely re-run.

> **Immutable releases:** once a GitHub Release is published it is immutable, and its
> version tag is permanently reserved — a published tag can never be reused. Plan to bump
> the version rather than re-tag. (A Release-workflow run that fails *before* the release is
> sealed does not reserve the tag, so that tag can still be reused — see Recovery below.)

## Prerequisites (one-time setup)

- **Immutable releases** enabled for the repository.
- A **`pypi` environment** (Settings → Environments → `pypi`) with **yourself as a required
  reviewer** — this is the admin gate for publishing to PyPI.
- A **Trusted Publisher** on PyPI linking this project to the **`pypi.yml`** workflow and the
  **`pypi`** environment. Note it is `pypi.yml`, not `publish.yml` — PyPI trusted publishing
  is scoped to the workflow filename.

## Workflows involved

| Workflow | Trigger | Role |
|---|---|---|
| `ci.yml` | push / PR | lint, tests, SBOM smoke test; on `main`, refresh + commit the support database |
| `docs.yml` | push to `main`, manual | regenerate API docs and deploy the docs site |
| `publish.yml` (*Release*) | push tag `vX.Y.Z` | build, generate SBOM, create the immutable GitHub Release with assets attached |
| `pypi.yml` (*Publish to PyPI*) | manual dispatch | upload the release's wheel/sdist to PyPI (re-runnable) |

## Release steps

### 1. Bump the version

In `oscal/_version.py`, bump the version per [Semantic Versioning](https://semver.org/):

```python
__version__ = "X.Y.Z"
```

### 2. Open a PR into `main` and merge it

```bash
git add oscal/_version.py
git commit -m "Bump version to X.Y.Z"
git push origin <your-branch>
# open a PR into main and merge it (we do not push to main directly)
```

### 3. Let CI finish on `main`

Merging triggers **CI Pipeline** on `main`. Wait for it to go green. Its `support-data`
job rebuilds the OSCAL support database and, if it changed, commits the fresh
`oscal/data/oscal_support.zip` to `main` with `[skip ci]`. The released wheel bundles
whatever support data is in the tagged commit, so the tag must come **after** this commit.

### 4. Pull `main` and tag it

```bash
git checkout main
git pull origin main          # picks up the support-data refresh commit, if any
git tag vX.Y.Z                # digits must match oscal/_version.py (the workflow verifies)
git push origin vX.Y.Z        # the tag push triggers the Release workflow
```

The **Release** workflow builds the wheel/sdist, generates the CycloneDX SBOM and
`THIRD-PARTY-LICENSES.md`, and creates the **immutable GitHub Release** with all of those
attached. **Do not create the GitHub Release by hand** — the workflow creates it.

### 5. Publish to PyPI

Once the Release workflow has created the release:

1. Go to **Actions → Publish to PyPI → Run workflow**.
2. Enter the tag (e.g. `vX.Y.Z`) and run it.
3. Approve the `pypi` environment when prompted (only the repository owner can).

This uploads the exact wheel/sdist attached to the release. **If it fails, just run it
again** — it uses `skip-existing`, so re-runs are safe and no version bump is needed.

### 6. Verify

- **Workflows:** https://github.com/brian-ruf/oscal-class/actions
- **Release + SBOM:** https://github.com/brian-ruf/oscal-class/releases
- **PyPI listing:** https://pypi.org/project/oscal/

## Recovering from a failed release

- **Release workflow failed _before_ the release was sealed** (e.g. the build or SBOM step):
  the tag is **not** reserved. Fix the issue, then delete and re-push the same tag:
  ```bash
  git push origin :refs/tags/vX.Y.Z
  git tag -d vX.Y.Z && git tag vX.Y.Z
  git push origin vX.Y.Z
  ```
- **Release was sealed but the PyPI upload failed:** just re-run **Publish to PyPI** (step 5).
  No version bump is needed.
- **A published (sealed) release is wrong:** its tag is permanently reserved by immutable
  releases — bump to the next version and release that.

## Version numbering guidelines

| Change type | Example | When to use |
|---|---|---|
| Patch `X.Y.Z+1` | `1.0.1` → `1.0.2` | Bug fixes, no API changes |
| Minor `X.Y+1.0` | `1.0.2` → `1.1.0` | New features, backward-compatible |
| Major `X+1.0.0` | `1.1.0` → `2.0.0` | Breaking changes |
