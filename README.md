# bioc-mirror-index

A local mirror of Bioconductor source packages and a code index built from
it. The index records every function definition and call in the
packages' R code as Parquet tables, with a DuckDB database of views over
them.

- `bin/mirror-sync` copies packages from bioconductor.org with rclone,
  following the [mirror how-to](https://seandavi.github.io/bioc-infrastructure/mirror-how-to.html).
- `bin/index-build` indexes one version's current source tarballs with
  [scip-r](https://github.com/seandavi/scip-r) and makes the DuckDB
  database.
- `bin/bioc-index` bundles a build into a tarball and installs that bundle
  on another machine.

The scripts started as the gist
[bc994fbd18f2f099157319995c36c9c5](https://gist.github.com/LiNk-NY/bc994fbd18f2f099157319995c36c9c5)
from the post
[Mirroring Bioconductor and indexing it with DuckDB](https://link-ny.github.io/post/bioc-mirror-duckdb-index/).
Changes since the gist:

- `mirror-sync` accepts the `../` symlinks that bioconductor.org's
  `index.json` now has. The gist's version stopped with
  `unsafe symlink in index.json`.
- `mirror-sync` takes a lock, so overlapping cron runs exit, and records
  each run in `$DEST/.mirror-sync/`.
- `index-build` is new. It replaces the manual `scip-r batch` and
  `make_duckdb.sh` steps and indexes only the tarballs listed in
  `PACKAGES`.
- `bioc-index bundle` reads `index-build`'s output by default, so it no
  longer needs the hard-coded `/home/exouser/...` path.

## Requirements

- Mirror: `bash`, `curl`, `gunzip`, `jq`, `rclone`, and optionally `flock`.
- Index: [uv](https://docs.astral.sh/uv/) (or pip), a C compiler, `git`,
  and the `duckdb` CLI.
  ```sh
  uv tool install "scip-r[export] @ git+https://github.com/seandavi/scip-r"
  ```
  For `--resolve` you also need R with `pkgload`, `codetools`,
  `jsonlite` and the indexed packages' dependencies installed.
- Disk: about 8 GB of source tarballs per Bioconductor version, and about
  1 GB per index build (`KEEP` builds per version are kept).

## Quick start

```sh
# 1. Mirror the bioc source packages of the current release and devel
mkdir -p ~/bioc-mirror
DEST=~/bioc-mirror REPOS=bioc INCLUDE='/src/contrib/' bin/mirror-sync

# 2. Index devel (or release, or a version number such as 3.25)
bin/index-build devel
#    -> ~/bioc-index-builds/bioc325/<YYYYMMDD-HHMMSS>/bioc325.duckdb
#       ~/bioc-index-builds/bioc325/latest -> that build

# 3. Query it on the server ...
duckdb -readonly ~/bioc-index-builds/bioc325/latest/bioc325.duckdb

# ... or bundle it and install it on another machine
bin/bioc-index bundle 3.25
scp bioc325-index-*.tar.gz* bin/bioc-index workstation:
ssh workstation ./bioc-index install bioc325-index-YYYYMMDD.tar.gz
#    -> ~/bioc-index/bioc325-index-YYYYMMDD/bioc325.duckdb
```

`bioc-index install` regenerates the views with that machine's paths. With
a Snap-installed duckdb, install somewhere under `$HOME` that isn't hidden:
Snap confinement blocks `/tmp` and dot-directories.

## Settings

`mirror-sync`

| Variable | Default | Meaning |
| --- | --- | --- |
| `DEST` | (required) | Site root of the mirror; files land in `DEST/packages/<version>/...` |
| `REPOS` | `bioc data-annotation data-experiment workflows books` | Repositories to carry |
| `INCLUDE` / `EXCLUDE` | (none) | Extended regexes on manifest paths; `INCLUDE='/src/contrib/'` copies source packages only |
| `BASE` | `https://bioconductor.org` | Site to mirror |
| `RCLONE_*` | | Passed to rclone, e.g. `RCLONE_TRANSFERS=16` |

`mirror-sync` reads the current release and devel versions from
bioconductor.org on every run. It copies new and changed files and never
deletes anything. That has two consequences:

- When a package gets a new version, the old tarball stays in
  `src/contrib`. `index-build` skips such superseded tarballs, and so
  does R, because both go by `PACKAGES`.
- After a release, remove the old version yourself:
  `rm -rf $DEST/packages/<old>`.

`index-build VERSION [-- SCIP_R_BATCH_ARGS...]`

| Variable | Default | Meaning |
| --- | --- | --- |
| `MIRROR` | `~/bioc-mirror` | The `DEST` that `mirror-sync` writes to |
| `INDEX_ROOT` | `~/bioc-index-builds` | Where builds go |
| `JOBS` | CPUs − 2 | scip-r workers |
| `KEEP` | 3 | Builds kept per version |
| `SCIP_R`, `DUCKDB` | `scip-r`, `duckdb` | Commands |

Each build directory holds:

- one directory per package
- `summary.jsonl`
- `parquet/`
- `biocXYZ.duckdb`
- `sources.txt`, the tarballs that were indexed
- `mirror-sync.txt`, the mirror's last-sync record

Exit status 0 means every package was indexed. Exit status 1 means some
packages failed; the build is still kept and linked as `latest`, and the
failures are in `summary.jsonl`.

## Running on supermicro

```sh
ssh supermicro
git clone https://github.com/LiNk-NY/bioc-mirror-index ~/bioc-mirror-index && cd ~/bioc-mirror-index
mkdir -p ~/bioc-mirror ~/bioc-mirror-logs
DEST=~/bioc-mirror REPOS=bioc INCLUDE='/src/contrib/' bin/mirror-sync
JOBS=32 nice -n 19 bin/index-build devel
```

`index-build` doesn't set a priority itself. On a shared server, run it
under `nice`, as above. To keep things up to date, see
[`etc/crontab.example`](etc/crontab.example): it refreshes the mirror
nightly and rebuilds the indexes weekly.

## Using the mirror for container binary builds

The goal is for
[r-container-binaries-local-builder](https://github.com/LiNk-NY/r-container-binaries-local-builder)
to build its binaries from this mirror's source tarballs instead of
downloading them from bioconductor.org. Then a binary build and an index
build of the same mirror state see exactly the same sources. This isn't
wired up yet. The plan is:

1. **Mount the mirror.** `bioc-build` bind-mounts the version's
   repository read-only into each build container, for example
   `-v $MIRROR/packages/<bioc_version>/bioc:/bioc-mirror:ro`.
2. **Point the install at it.** In `pod/build_pkg.sh`, make
   `file:///bioc-mirror` the `BioCsoft` repository for
   `BiocManager::install()` and for the dependency graph in
   `deps_json.R`. Two caveats:
   - Passing it as `site_repository` only puts the mirror ahead of
     bioconductor.org. If bioconductor.org has a newer version than the
     mirror, R still downloads from bioconductor.org, so `BioCsoft`
     itself has to be replaced to pin builds to the mirror.
   - CRAN, annotation and experiment-data packages still come from their
     usual repositories, unless the mirror carries those repositories
     too.
3. **Record the mirror state.** Copy `$MIRROR/.mirror-sync/last-sync` into
   the cycle directory, so every cycle records which mirror state it
   built.

The builder's cycle library (`<cycle>/data/library/`) holds every built
package for the image's R. That makes it a ready-made library for
`index-build ... -- --resolve`, when the build runs in the same image.

## License

MIT; see [LICENSE](LICENSE).
