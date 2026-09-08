# Scratch Purge Policies

HPC scratch filesystems delete files that have not been **accessed** for some number of days. NCI's `/scratch` uses 100 days, which is `rudu`'s default threshold. `du` cannot help you here — it reports size, not last access.

```bash
rudu /scratch/ab12/$USER --show-atime --sort size
```

```
       SIZE                    LAST ACCESS        AT RISK (>=100d) PATH
[DIR]  2.15 MB                 2026-01-01  250d   1.84 MB (86%)
[DIR]  1.23 MB                 2026-01-01  250d   1.23 MB (100%)   cold
[FILE] 819.20 kB               2026-03-02  190d                    cold/run2019.nc
[DIR]  716.80 kB               2026-04-11  150d   614.40 kB (86%)  mixed
[FILE] 614.40 kB               2026-04-11  150d                    mixed/stale.nc
[DIR]  204.80 kB               2026-09-06    2d   -                hot
[DIR]  0 B                     -                  -                empty
```

## Reading the columns

**`LAST ACCESS`** — for a **file**, its own `atime` and age in days.

For a **directory**, the *oldest* entry anywhere in its subtree — the one that will be purged first. `cold` showing `250d` means something under it is 150 days past the policy.

> A directory's *own* atime is deliberately ignored. Merely listing a directory updates it, and the scan does exactly that — so a directory's own atime is always "now" and tells you nothing. A directory holding no files at all shows `-` rather than a misleading `0d`.

**`AT RISK`** — bytes beneath a directory belonging to files already past the threshold, and what share of the directory that is. `cold` is 100% doomed; `mixed` loses 86% but keeps a recently-read file.

## The summary

Printed to **stderr**, so it survives piping the table to `less` and never contaminates `--output` CSV:

```
--- Access age summary (policy: 100 days) ---
  <30d        307.20 kB  ( 14.3%)          2 files
  30-90d            0 B  (  0.0%)          0 files
  90-100d           0 B  (  0.0%)          0 files
  >=100d        1.84 MB  ( 85.7%)          3 files  <-- purgeable
  oldest access: 250 days ago
```

It describes the **whole scan**, not the filtered rows — so the totals stay honest even when you filter the table down.

## Find exactly what will be deleted

```bash
rudu /scratch/ab12/$USER --older-than 100 --sort size
```

`--older-than` implies `--show-atime`. It keeps any entry at least that old; for a directory that means "something beneath it is that old", so it works as a drill-down alongside `--depth`:

```bash
# Which top-level projects hold at-risk data, biggest first?
rudu /scratch/ab12 --older-than 100 --depth 1 --sort size
```

## A different policy window

```bash
rudu /scratch/proj --show-atime --purge-days 30      # 30-day policy
rudu /scratch/proj --older-than 30 --purge-days 30   # and list what it takes
```

`--purge-days` sets the "at risk" threshold and the summary's bands. `--older-than` sets which rows are shown. They are independent, so you can, for example, view everything while flagging risk at 30 days.

## Export an audit

```bash
rudu /scratch/ab12/$USER --show-atime --output access-audit.csv
```

Adds `atime`, `atime_unix`, `age_days`, and `at_risk_bytes` columns — see [[Output Formats]].

## Accuracy caveats

Please read these before deleting anything.

**Cached access times are conservative.** Reading a file updates its atime but *not* its parent directory's mtime, so an unchanged subtree still counts as a cache hit and may report an atime older than reality. Because atime only ever moves forward, this **over-states** age and therefore purge risk — it never reports at-risk data as safe. For exact values:

```bash
rudu /scratch/ab12/$USER --show-atime --no-cache
```

**`noatime` mounts.** If a filesystem is mounted `noatime`, access times never update and no tool can recover them — these numbers are meaningless there, as is any purge policy built on them. `relatime` (the common Linux default) updates atime at least daily and is accurate at day granularity. Check with `mount | grep scratch`.

**Hard links** are counted once per link name in the at-risk rollup but once per inode in directory totals, so at-risk bytes are clamped to the directory size rather than exceeding 100%.

**Running `rudu` does not protect your data.** Walking a tree updates *directory* access times, not file ones, and scratch policies purge on file atime. Scanning is not touching.

**One fresh file masks a cold directory.** A directory reports its *oldest* entry, so a directory reading `2d` may still hold ancient files. Use `--depth` to drill in, or read the `AT RISK` column, which counts bytes rather than picking one entry.
