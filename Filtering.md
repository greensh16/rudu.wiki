# Filtering

`rudu` has four filters. They combine with **AND** — an entry must satisfy every one you pass.

| Filter | Kind | Affects totals? |
|---|---|---|
| `--exclude PATTERN` | prunes the walk | **Yes** — excluded content is never counted |
| `--depth N` | display | No |
| `--min-size SIZE` | display | No |
| `--older-than DAYS` | display | No |

The distinction matters. A **display filter** hides rows while every hidden entry still counts toward its parent directories' totals, so the sizes shown stay correct and keep matching `du`. `--exclude` genuinely removes content from the scan, so totals shrink.

## `--min-size` — hide small entries

> "If it's smaller than N bytes, I don't want to know about it."

```bash
rudu /project --min-size 10MB --sort size
```

```
[DIR]  1.10 MB      
[DIR]  1.08 MB      data
[FILE] 921.60 kB    data/big.nc
[FILE] 155.65 kB    data/medium.nc
```

The six 4 kB log files it hides are still inside that 1.10 MB root total — the number is unchanged with or without the flag.

It applies to directories too, and hiding a small directory can never hide something you wanted: a directory's size is the total of its whole subtree, so if it is under the threshold, everything beneath it is too.

### Units

A bare number is bytes. Suffixes are case-insensitive and may be fractional (`1.5GB`).

| Form | Base | Example |
|---|---|---|
| `B`, `KB`, `MB`, `GB`, `TB`, `PB` (or bare `K`, `M`, `G`, `T`, `P`) | 1000 | `--min-size 10MB` = 10,000,000 bytes |
| `KiB`, `MiB`, `GiB`, `TiB`, `PiB` | 1024 | `--min-size 1GiB` = 1,073,741,824 bytes |

Decimal is the default on purpose: `rudu` *prints* decimal sizes (`819.20 kB`), so `--min-size 819kB` matches the row you just read.

An unparseable threshold is rejected rather than silently treated as zero:

```
$ rudu . --min-size "10 flurbs"
error: invalid value '10 flurbs' for '--min-size <SIZE>': unknown unit 'flurbs'
       (expected B, KB, MB, GB, TB, PB, or the 1024-based KiB, MiB, GiB, TiB, PiB)
```

## `--exclude` — skip paths entirely

```bash
rudu /project --exclude .git node_modules target
```

Takes multiple values and may be repeated. Patterns without a `/` are expanded to match at any depth, so `--exclude .git` skips `.git` anywhere in the tree, and `--exclude '*.log'` skips log files anywhere.

Quote globs so your shell does not expand them first:

```bash
rudu /project --exclude '*.log' '*.tmp'
```

Patterns containing a `/` are used as-is, so `--exclude 'build/cache'` matches that path shape specifically.

Because `--exclude` prunes the walk, excluded data does **not** appear in any total. That is usually what you want (ignore `node_modules` entirely), but it means two scans with different `--exclude` values are not comparable.

## `--depth` — limit how deep the output goes

```bash
rudu /data --depth 2 --sort size
```

Deeper entries are still scanned and still counted — `--depth` only limits what is printed. A depth-limited run also stores the full subtree in the cache, so a later unlimited run still benefits.

Pair with `--show-files false` for a directories-only overview:

```bash
rudu /data --depth 2 --show-files false --sort size
```

## Combining

```bash
# Big, cold things in the top two levels, ignoring version control
rudu /scratch/ab12 \
  --depth 2 \
  --min-size 1GB \
  --older-than 100 \
  --exclude .git \
  --sort size
```
