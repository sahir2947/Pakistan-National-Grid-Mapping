# Downloading pakgrid

How to download a pakgrid release and prove that what you have is the official
one. Each release on GitHub carries the Python package and the grid databases,
built and verified by the release workflow (see [releasing.md](releasing.md)).

pakgrid is licensed under the *Pakgrid Org License 1.0* ([LICENSE](../LICENSE)):
free for non-commercial use; **commercial use needs a commercial licence** from
the owner (a 30-day evaluation in testing and staging is allowed). Apps show
`Location grid: Pakgrid © Ali Hassan`, and the data credits in section 8 of the
licence.

## 1. Choose what you need

| File | What it is | Size (v0.1.0) | Who needs it |
|---|---|---:|---|
| `pakgrid-X.Y.Z-py3-none-any.whl` | The Python package (wheel) | 4.4 MB | Everyone using pakgrid in Python |
| `pakgrid-X.Y.Z.tar.gz` | The source package | 4.4 MB | Only to build or inspect the package from source |
| `pakgrid_v1_pakistan.sqlite` | Grid database, **Pakistan edition**: every cell touching Pakistan | 327 MB | Apps working inside Pakistan (addresses, deliveries, riders) |
| `pakgrid_v1.sqlite` | Grid database, **full edition**: the whole grid rectangle | 837 MB | Work outside Pakistan's border, or the complete grid |
| `SHA256SUMS` | The SHA-256 of each file above | | Everyone: it is how you check the downloads |

Both editions use the **same IDs and codes**, and both carry the border flags
and the places layer. Most apps need only the wheel and the Pakistan edition.
The databases are read-only: download one once per release and keep it beside
your app (see [integrating.md](integrating.md) for rolling one out).

## 2. Download

From the release page,
<https://github.com/sahir2947/Pakistan-National-Grid-Mapping/releases/latest>,
or from the command line (replace `v0.1.0` with the release you want):

```bash
base=https://github.com/sahir2947/Pakistan-National-Grid-Mapping/releases/download/v0.1.0
curl -fLO "$base/SHA256SUMS"
curl -fLO "$base/pakgrid-0.1.0-py3-none-any.whl"
curl -fLO "$base/pakgrid_v1_pakistan.sqlite"
```

With the GitHub CLI:

```bash
gh release download v0.1.0 -R sahir2947/Pakistan-National-Grid-Mapping \
  -p SHA256SUMS -p "pakgrid-*.whl" -p pakgrid_v1_pakistan.sqlite
```

Always download `SHA256SUMS` from the **same release** as the other files.

## 3. Check the files

Every file must match its line in `SHA256SUMS`. A file that does not match is
corrupt or not the official one: delete it and download it again. Never use it.

**Linux:**

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

**macOS:**

```bash
shasum -a 256 -c --ignore-missing SHA256SUMS
```

**Windows (PowerShell):**

```powershell
Get-FileHash pakgrid_v1_pakistan.sqlite -Algorithm SHA256
Get-FileHash pakgrid-0.1.0-py3-none-any.whl -Algorithm SHA256
```

and compare each hash with its line in `SHA256SUMS` (PowerShell prints it in
capitals; the letters are the same).

Each command must print `OK` for every file you downloaded (Linux and macOS).

## 4. Install and verify the database

```bash
pip install pakgrid-0.1.0-py3-none-any.whl
pakgrid verify --db pakgrid_v1_pakistan.sqlite
```

`pakgrid verify` reads every record and must end with `OK`. The lines that
matter most are:

```
PASS  matches the official pakistan edition (grid v1)
PASS  places layer matches the official places version 2
```

This is the stronger check. The file's SHA-256 (step 3) proves the download is
the file the release published; `pakgrid verify` proves its **content** is the
official grid, whatever machine or SQLite version wrote it.

## 5. The identities of v0.1.0

For anyone approving a download, these are the exact identities of release
`v0.1.0`, published on 2 December 2026:

| Item | Exact identity |
|---|---|
| Tag | `v0.1.0` |
| Tag commit | `ec00970f7c5f8f6d6b7495c3ade111b8376ece9f` |
| Wheel | `pakgrid-0.1.0-py3-none-any.whl` |
| Wheel SHA-256 | `9bc3c92c046d9b4334616060758c9ad78309aa6451dbc006d48ef8d00cd0ae04` |
| Source package SHA-256 (`pakgrid-0.1.0.tar.gz`) | `0556167f2e1df3f021ce0869e51d5650b34da5e6e2329af5d05f206bec248ac2` |
| Pakistan database file SHA-256 (`pakgrid_v1_pakistan.sqlite`) | `0ec75cfe8aaf3681849e8b326e44017882c8f1ffd7156696578bf133159dd2b6` |
| Full database file SHA-256 (`pakgrid_v1.sqlite`) | `ac0f5acbaf754fb029707d666f24a71ad9654d744821778d9a5b74a3c7754f62` |
| Grid-content SHA-256, Pakistan edition | `6c5c2ec492a38f93020b593c554e9d437b39d859948a2cc82e94e6605c30cb01` |
| Grid-content SHA-256, full edition | `f8da541f3865862a18ac25dded339c2a84eeea4b5ff26e59d27676a4309e0109` |
| Places version | `2` |
| Places-content SHA-256 | `03ff666089c56b32c31348902d8ab87ff5276072ed74eb30c64bb94f17892ba7` |

Where they come from:

- **File SHA-256s** are in the release's `SHA256SUMS`, and GitHub records the
  same value for each file on the release.
- **Grid-content and places-content SHA-256s** are the official checksums in
  [`pakgrid/checksums.py`](../pakgrid/checksums.py). `pakgrid verify` prints
  them and compares against them.

File SHA-256s belong to one release: a later release has new files and a new
`SHA256SUMS`. The content checksums belong to the grid and places versions: they
stay the same in every release while grid v1 and places version 2 do, because
the grid never changes.

## 6. Or build it yourself

The databases can also be built from the package, with the same content:

```bash
pakgrid build -o pakgrid_v1_pakistan.sqlite --pakistan-only    # about 1 minute
pakgrid verify --db pakgrid_v1_pakistan.sqlite
```

A self-built database has a different file SHA-256 (SQLite files differ by
machine), but `pakgrid verify` proves it has exactly the official content.

## If a check fails

- **SHA-256 mismatch:** download the file again from the release page. If it
  still does not match, do not use it, and report it privately (see
  [SECURITY.md](../SECURITY.md)).
- **`pakgrid verify` fails:** the database is not the official one, or it was
  changed after download. Do not use it. Download it again, or build it.
- **`verify` says "partial build":** the database covers only part of the grid,
  so there is no official checksum to compare. Use a complete edition.
