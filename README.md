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
- `bin/mirror-add-binaries` copies a container-binary build cycle into the
  mirror, next to the sources; see
  [Using the mirror for container binary builds](#using-the-mirror-for-container-binary-builds).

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
| `EXTRA_VERSIONS` | (none) | Other versions to carry as well, space-separated, e.g. `3.23` for images still on an older release |
| `RCLONE_*` | | Passed to rclone, e.g. `RCLONE_TRANSFERS=16` |

`mirror-sync` reads the current release and devel versions from
bioconductor.org on every run, and adds any in `EXTRA_VERSIONS`. An old
release no longer changes, so one run with `EXTRA_VERSIONS` is enough;
later runs without it leave its files in place. It copies new and changed files and never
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
DEST=~/bioc-mirror REPOS=bioc INCLUDE='/src/contrib/' RCLONE_TRANSFERS=16 bin/mirror-sync
export PATH=~/.local/bin:$PATH
JOBS=48 nice -n 19 bin/index-build devel
JOBS=48 nice -n 19 bin/index-build release
```

`index-build` doesn't set a priority itself. On a shared server, run it
under `nice`, as above.

As a guide to time and space: on a 96-core server, the first sync of
release and devel took about two minutes (9.6 GB). Each index build took
about a minute with 48 jobs.

### Tools

- **uv and scip-r:** uv's installer puts both in `~/.local/bin`:
  ```sh
  curl -LsSf https://astral.sh/uv/install.sh | env UV_NO_MODIFY_PATH=1 sh
  ~/.local/bin/uv tool install "scip-r[export] @ git+https://github.com/seandavi/scip-r"
  ```
- **duckdb:** the snap duckdb fails with
  `cannot perform operation: mount --rbind /home ...` when your home
  directory isn't under `/home`, as on supermicro. Use the CLI binary
  from the [DuckDB releases](https://github.com/duckdb/duckdb/releases)
  (`duckdb-cli-linux-amd64.tar.gz`), installed as `~/.local/bin/duckdb`.
  Keep `~/.local/bin` ahead of `/snap/bin` on PATH, or set `DUCKDB`.

### Scheduling with cron

[`etc/crontab.example`](etc/crontab.example) syncs the mirror nightly and
rebuilds both indexes every Sunday at low priority. To install it:

1. Print your home directory with `echo $HOME`. Cron doesn't expand `~`,
   so the crontab needs full paths.
2. Run `mkdir -p ~/bioc-mirror-logs`.
3. Look at your current crontab with `crontab -l`.
   - If you have none, install the example with
     `sed "s#/home/USER#$HOME#g" etc/crontab.example | crontab -`.
   - If you already have one, run `crontab -e` and paste in the example's
     lines, with `/home/USER` replaced. Piping into `crontab -` would
     replace your existing crontab.
4. Check the result with `crontab -l`.
5. After the first night, look at `~/bioc-mirror-logs/mirror-sync.log`.
   A successful run ends with `done`, and `~/bioc-mirror/.mirror-sync/last-sync`
   has the run's time.

The index builds write to `~/bioc-mirror-logs/index-build.log`, and each
new build replaces `~/bioc-index-builds/biocXYZ/latest`. To bring the new
indexes to another machine, run `bin/bioc-index bundle VERSION` and then
`bioc-index install` (see [Quick start](#quick-start)).

If you build binaries with `--mirror`, don't let the nightly sync run
during a cycle if you want the cycle to use a single mirror state. See
[Using the mirror for container binary builds](#using-the-mirror-for-container-binary-builds).

## Using the mirror for container binary builds

[r-container-binaries-local-builder](https://github.com/LiNk-NY/r-container-binaries-local-builder)
can take its Bioconductor software sources from this mirror instead of
bioconductor.org. Then the binaries and the index are built from the same
tarballs. This is proposed in
[LiNk-NY/r-container-binaries-local-builder#1](https://github.com/LiNk-NY/r-container-binaries-local-builder/pull/1):

```sh
bin/bioc-build start --mirror ~/bioc-mirror ghcr.io/bioconductor/bioconductor_docker:devel
```

- The builder mounts the mirror read-only into every build container and
  replaces the `BioCsoft` repository with
  `file:///.../packages/<bioc_version>/bioc`.
- CRAN, annotation and experiment-data packages still come from their
  usual repositories.
- Each cycle keeps a copy of `.mirror-sync/last-sync`, as a record of
  which mirror state it built from.

The mirror is the only source tree; the index and the binaries are both
built from it:

```
mirror-sync (rclone)  ->  ~/bioc-mirror/packages/<v>/bioc/src/contrib
                               |                       |
                         index-build              bioc-build --mirror
                               |                       |
                    ~/bioc-index-builds/     <cycle>/data/tarballs
                                                       |  mirror-add-binaries
                                                       v
                 ~/bioc-mirror/packages/<v>/container-binaries/<image>/src/contrib
```

`bin/mirror-add-binaries` does the last step once a cycle is finished and
indexed:

```sh
bin/mirror-add-binaries --dry-run ~/bioc-builds/<cycle>   # show what it would copy
bin/mirror-add-binaries ~/bioc-builds/<cycle>
```

- It reads `<v>` and `<image>` from the cycle's `bioc_version` and
  `container_name`, the same files the builder's `bioc-upload` uses for
  the bucket path. The mirror must already have `packages/<v>`.
- It copies the cycle's tarballs with rsync and never deletes any. The
  copies belong to you, not root, and are world-readable.
- It rewrites `PACKAGES` over the whole folder with
  `tools::write_PACKAGES(latestOnly = TRUE)`, using R in the cycle's image
  (or the host's `Rscript` if the image is gone). Binaries from earlier
  cycles stay listed unless this cycle built a newer version, so an
  `--only` cycle adds to the index rather than replacing it.
- It refuses a cycle that isn't indexed or whose driver is running, and
  appends each run to `$MIRROR/.mirror-add-binaries/history.tsv`.
- `MIRROR` (default `~/bioc-mirror`) and `DOCKER` (default `docker`) are
  the settings.

R in the same image can then install from the mirror:

```r
install.packages("S4Vectors", repos =
  "file:///home/USER/bioc-mirror/packages/3.24/container-binaries/bioconductor_docker")
```

The builder's cycle library (`<cycle>/data/library/`) holds every built
package for the image's R. That makes it a ready-made library for
`index-build ... -- --resolve`, when the build runs in the same image.

## License

MIT; see [LICENSE](LICENSE).
