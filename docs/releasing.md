# Making a release

How a pakgrid release goes from a merged `main` to a published GitHub release.
Only the owner publishes releases; a workflow then builds, verifies and
attaches the files. `main` is protected: every change, including
the changelog entry for a release, reaches it through a pull request that passes
the required checks. No approving review is required while the owner is the
only maintainer; that accepted risk, and when it changes, is recorded in
[CONTRIBUTING.md](../CONTRIBUTING.md#how-changes-reach-main).

## Version numbers

pakgrid follows [Semantic Versioning](https://semver.org/):

| Change | Example | Version |
|---|---|---|
| Bug fixes only | a wrong answer corrected | `0.1.0` → `0.1.1` |
| New features, nothing removed | a new command or method | `0.1.0` → `0.2.0` |
| The public release | grid v1 frozen for good | `1.0.0` |

The **grid version** (rectangle, rows, columns, IDs) is not the package version.
Grid v1 never changes, so no release ever renumbers a cell. A release that
changes a stored format raises that format's version (see the table at the top
of `CHANGELOG.md`).

## 1. Prepare (pull request)

On a branch from `main`:

1. Set `version` in `pyproject.toml` (and `__version__` in `pakgrid/__init__.py`)
   to the new version.
2. In `CHANGELOG.md`, rename `## [Unreleased]` to `## [X.Y.Z] — YYYY-MM-DD`,
   add a new empty `## [Unreleased]` above it, and update the links at the
   bottom.
3. Update the roadmap in `project.md` §15 if the release completes an item.
4. Open the pull request, let the checks pass, and merge it.

## 2. Publish the release

On GitHub, **Releases → Draft a new release**:

- **Tag:** `vX.Y.Z` (for example `v0.1.0`), created on publish, on `main` after
  the pull request above is merged. It must match the version in
  `pyproject.toml`, or no files are attached.
- **Title:** `pakgrid X.Y.Z`
- **Notes:** the version's section of `CHANGELOG.md`, with a short summary, how
  to install, the files and the licence.

Press **Publish release**. GitHub creates the tag on the chosen commit.

## 3. The files are built and attached for you

Publishing starts the **Release files** workflow
(`.github/workflows/release.yml`). From the release's own tag it:

1. checks the tag matches the package version;
2. builds the Pakistan edition and the full edition, and runs `pakgrid verify`
   on each: both must pass every check, including **"matches the official …
   edition"** and the official places checksum;
3. builds the wheel and the source package;
4. writes `SHA256SUMS` (the files' bytes, for `sha256sum -c SHA256SUMS`); and
5. attaches all five files to the release.

It takes a few minutes. If any check fails, nothing is attached: fix the cause
and run the workflow again from **Actions → Release files → Run workflow**
with the tag, which replaces any files already attached.

The official checksums in `pakgrid/checksums.py` are over the content, so
`pakgrid verify` proves a database is the official one whatever SQLite version
wrote it. The full edition is about 840 MB, well within GitHub's 2 GB limit per
file.

## 4. After publishing

- check the release page shows every file, and download one database to run
  `pakgrid verify` on it;
- keep the previous release's files: apps roll back to them (see
  `docs/integrating.md`, "Rolling out a new grid database").

## Building the files by hand

The same as the workflow, on any machine:

```bash
pip install .
pakgrid build -o pakgrid_v1_pakistan.sqlite --pakistan-only
pakgrid verify --db pakgrid_v1_pakistan.sqlite
pakgrid build -o pakgrid_v1.sqlite
pakgrid verify --db pakgrid_v1.sqlite
python -m build -o dist .
sha256sum pakgrid_v1.sqlite pakgrid_v1_pakistan.sqlite dist/* > SHA256SUMS
```
