# Making a release

How a pakgrid release goes from a merged `main` to a published GitHub release.
Only the owner publishes releases. `main` is protected: every change, including
the changelog entry for a release, reaches it through a pull request that passes
the required checks.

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

## 2. Build and verify the databases

From the merge commit on `main`, on any machine:

```bash
pip install .
pakgrid build -o pakgrid_v1_pakistan.sqlite --pakistan-only
pakgrid verify --db pakgrid_v1_pakistan.sqlite
pakgrid build -o pakgrid_v1.sqlite
pakgrid verify --db pakgrid_v1.sqlite
```

Both `verify` runs must pass every check, including **"matches the official …
edition"** and the official places checksum. A database that does not match is
never published. Then build the Python packages and the file checksums:

```bash
python -m build -o dist .
sha256sum pakgrid_v1.sqlite pakgrid_v1_pakistan.sqlite dist/* > SHA256SUMS
```

`SHA256SUMS` lists the files' bytes, so a download can be checked with
`sha256sum -c SHA256SUMS`. The official checksums in `pakgrid/checksums.py` are
over the content, so `pakgrid verify` proves a database is the official one
whatever SQLite version wrote it.

## 3. Draft the release

Create a **draft** GitHub release:

- **Tag:** `vX.Y.Z` (for example `v0.1.0`), target the merge commit on `main`.
  The tag is created when the release is published.
- **Title:** `pakgrid X.Y.Z`
- **Notes:** the version's section of `CHANGELOG.md`, with a short summary, how
  to install, and the licence.
- **Files:** the wheel, the source package, both databases and `SHA256SUMS`.
  Each file must be under GitHub's 2 GB limit (the full edition is about
  800 MB).

## 4. Publish

The owner reads the draft, then presses **Publish release**. GitHub creates the
tag on the chosen commit. Afterwards:

- check the release page shows every file, and download one database to run
  `pakgrid verify` on it;
- keep the previous release's files: apps roll back to them (see
  `docs/integrating.md`, "Rolling out a new grid database").
