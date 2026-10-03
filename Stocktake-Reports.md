# Stocktake Reports

> **New after 1.5.1.** `--report` is not in a tagged release yet; until the next
> release, build from source (see [[Installation]]). `rudu --help` lists
> `--report` if your build has it.

A stocktake answers three questions across several data sources at once — for
example, every NCI project your group stores data in:

1. **Who owns the data?**
2. **How much of it has not been read for 100 days or more?**
3. **Who is using up the inode quota?**

`rudu --report` scans each source and writes the answers to a single,
self-contained HTML page.

```bash
rudu --report gadi_stocktake.html \
     --source /g/data/gb02 /g/data/if69 /g/data/fy29 /g/data/ng72 /g/data/su28 \
     --report-title "Gadi Data Stocktake"
```

```
[1/5] Scanning gb02 (/g/data/gb02)
...
        gb02    80.53 TB   22% not accessed for 100+ days  2274342 inodes
        if69    18.88 TB   59% not accessed for 100+ days  545828 inodes
...
Report written to gadi_stocktake.html
```

The page needs no server and no internet connection; copy it to your laptop and
open it in any browser.

## Naming sources

Each `--source` is a directory, written `PATH` or `LABEL=PATH`:

| You write | Label in the report |
|---|---|
| `--source /g/data/gb02` | `gb02` (the directory's own name) |
| `--source climate=/g/data/gb02` | `climate` |
| *(no `--source`)* `rudu --report r.html /g/data/gb02` | `gb02` — the positional PATH is the only source |

`--source` takes several paths after one flag, or you can repeat it. Two sources
that would get the same label (`/g/data/gb02/work` and `/scratch/gb02/work`) are
rejected — give one an explicit label.

Every source is checked **before scanning starts**: a missing directory or a
duplicate label fails immediately with exit code `1`, so a typo in the fifth path
doesn't surface an hour into the run. (This is stricter than a normal scan, where
a missing PATH silently produces an empty result — see [[CLI Reference]].)

## What the page shows

| Section | What it tells you |
|---|---|
| **Summary tiles** | Total stored, total not accessed for `--purge-days`+ days, total inodes, number of owners |
| **By source** | One bar per source, split into recently accessed and not accessed, with size, % old and inode count |
| **By owner** | Top 25 owners as stacked bars. Switch between **Storage** and **Inodes**; colour storage by **Source** or by **Access age**; search by username; "Show all" for the rest |
| **Full table** | Every owner, with a column per source. Click a header to sort |

Two flags call attention to owners worth a conversation:

- **Mostly old** — at least 100 GB, of which 90%+ has not been read for `--purge-days` days.
- **Small files** — at least 50,000 inodes with an average file under 5 MB; usually fixed by bundling into `tar` archives.

The page follows the browser's light/dark setting and works on a phone.

## Options that apply

| Option | Effect on a report |
|---|---|
| `--purge-days <DAYS>` | The "not accessed" threshold (default `100`, NCI `/scratch`'s policy). All labels on the page follow it |
| `--report-title <TEXT>` | Page title (default `Data Stocktake`) |
| `--exclude <PATTERN>...` | Applied to every source; excluded data is not counted |
| `--memory-limit <MB>` | As for a normal scan. A source cut short is flagged on the page as a lower bound |
| `--threads <N>` | As for a normal scan |
| `--no-cache`, `--cache-ttl` | As for a normal scan — each source has its own cache |

`--depth`, `--sort`, `--show-*`, `--older-than` and `--min-size` do not apply:
the report always covers everything. `--report` cannot be combined with
`--output`, and `--source` requires `--report` (both exit `2`).

Owners are always resolved for a report, whether or not you pass `--show-owner`.

## How the numbers are counted

- **Bytes** are disk usage (`st_blocks × 512`), summed over files and attributed
  to each file's own owner. Sizes are in decimal units (1 TB = 10¹² bytes).
- **Inodes** are files plus directories, each attributed to its own owner.
- **Not accessed** means a file's last access time is at least `--purge-days`
  days old. A file whose access time can't be read is never counted as old.
  Files carrying a 1970 access time (common after extracting an archive) count as old.

### Differences from `du`

A report's totals can be slightly **higher** than `du -s` for the same directory:

- **Hard links count once per link name.** `du`, and rudu's normal output, count
  each inode once. Trees with many hard links — Cargo `target/` directories, conda
  environments, `rsync --link-dest` backups — show the biggest gap. On one
  developer's `~/GitHub`, 64,745 hard-linked names added 1.8 GB (3.6%).
- **Directories' own blocks are not attributed** to any owner, which pulls the
  other way by a few KB per directory.

Inode counts can also run a little **below** a project's quota figure (NCI's,
for example), because quota tools also count group-owned files that live outside
the scanned directory. Read them as a lower bound.

### Access times and the cache

On a repeat run, unchanged subtrees are restored from the [[Caching|cache]].
A cached access time can be older than reality, never newer, so a cached report
can only **over**-state how much data is old. For numbers you are about to act
on, run with `--no-cache`. See [[Scratch Purge Policies]] for `relatime` and
`noatime` caveats.

## Running a large stocktake on Gadi

Scanning several `/g/data` projects issues millions of metadata calls — run it in
a batch job, not on a login node.

```bash
#!/bin/bash
#PBS -P ab12
#PBS -q normal
#PBS -l ncpus=4,mem=16GB,walltime=04:00:00,jobfs=10GB
#PBS -l storage=gdata/gb02+gdata/if69+gdata/fy29+gdata/ng72+gdata/su28

export RUDU_CACHE_DIR=$PBS_JOBFS/rudu-cache

rudu --report $HOME/stocktake-$(date +%F).html \
     --source /g/data/gb02 /g/data/if69 /g/data/fy29 /g/data/ng72 /g/data/su28 \
     --report-title "Gadi Data Stocktake" \
     --threads 4 \
     --memory-limit 14000
```

- The `storage=` directive must list every project you scan, or the job can't see it.
- Sources are scanned **one at a time**, and only per-owner totals are kept
  between them, so memory use is set by the *largest* source, not their sum.
- Size `mem` for the largest single project: budget about **3 KB per file and
  directory** in it (about 2 KB with `--no-cache`). For example, a project with
  2.3 million inodes needs roughly 7 GB. These figures come from a 335,000-entry
  tree, which peaked at 1.06 GB with the cache and 0.55 GB without. Set
  `--memory-limit` a little below `mem` so rudu stops cleanly instead of being
  killed.
- Unreadable directories (other users' private areas) are skipped without
  error, so a report run by one user may count less than one run by a project
  lead or administrator.

See [[HPC Usage]] for memory limits and Lustre advice.
