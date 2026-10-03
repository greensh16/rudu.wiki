# CLI Reference

```
rudu [OPTIONS] [PATH]
rudu --report <FILE> [--source <[LABEL=]PATH>...] [OPTIONS]
```

`PATH` defaults to the current directory. The second form writes an HTML stocktake report instead of a table; see [[Stocktake Reports]].

## Options

| Option | Default | Description |
|---|---|---|
| `--depth <N>` | unlimited | Only show directories up to N levels deep |
| `--sort <name\|size>` | `name` | Sort output by name or by size (largest first) |
| `--show-files <true\|false>` | `true` | Show individual files, not just directories |
| `--exclude <PATTERN>...` | none | Skip matching paths (see [[Filtering]]) |
| `--min-size <SIZE>` | none | Hide entries smaller than SIZE (`10MB`, `1.5GiB`, `4096`) |
| `--show-owner` | off | Show the owning username |
| `--show-inodes` | off | Show the number of entries in each directory |
| `--show-atime` | off | Show last access time and access age in days |
| `--purge-days <DAYS>` | `100` | Access-age threshold for "at risk" reporting |
| `--older-than <DAYS>` | none | Only show entries not accessed in DAYS days (implies `--show-atime`) |
| `--output <FILE>` | stdout table | Write CSV to FILE instead of a terminal table |
| `--report <FILE>` | none | Write an HTML stocktake report to FILE instead of a table (see [[Stocktake Reports]]) |
| `--source <[LABEL=]PATH>...` | PATH | Data sources for `--report`; requires `--report` |
| `--report-title <TEXT>` | `Data Stocktake` | Title of the `--report` page |
| `--threads <N>` | all cores | Limit worker threads |
| `--memory-limit <MB>` | none | Cap memory use; degrades gracefully (see [[HPC Usage]]) |
| `--no-cache` | off | Ignore and do not write the cache; force a full rescan |
| `--cache-ttl <SECONDS>` | `604800` (7 days) | How long a cache stays valid |
| `--profile` | off | Print per-phase timings and cache hit rate |
| `-h`, `--help` / `-V`, `--version` | | |

### Hidden / experimental

Not shown in `--help`; behaviour may change.

| Option | Default | Description |
|---|---|---|
| `--threads-strategy <STRATEGY>` | `default` | `default`, `fixed`, `num-cpus-minus1`, `io-heavy`, `work-stealing-uneven` |
| `--memory-check-interval-ms <MS>` | `200` | How often memory usage is sampled |

## Environment variables

| Variable | Effect |
|---|---|
| `RUDU_CACHE_DIR` | Where cache files are written. Overrides the XDG location. |
| `XDG_CACHE_HOME` | Used when `RUDU_CACHE_DIR` is unset; cache goes to `$XDG_CACHE_HOME/rudu/`. |

## How filters combine

`--depth`, `--exclude`, `--min-size`, and `--older-than` are all **AND**ed — an entry must satisfy every one you pass to appear.

`--exclude` is the odd one out: it prunes during the walk, so excluded content is genuinely not counted. The others are **display filters** — hidden entries still count toward their parent directories' totals, so the sizes shown stay correct. See [[Filtering]].

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Scan completed — **including when the path does not exist**, and when a memory limit truncated the results (a warning goes to stderr) |
| `1` | Runtime error, e.g. `--threads 0`, the `--output` file could not be created, or a `--report` source is missing or has a duplicate label |
| `2` | Argument parsing or validation failed, e.g. an unknown flag, `--min-size 10flurbs`, `--source` without `--report`, or `--report` with `--output` |

> **Watch out:** scanning a path that does not exist is **not** an error
> (except for `--report` sources, which are checked up front). The
> walker skips entries it cannot read, so a typo produces an empty result and
> exit code `0`. If a script depends on the path existing, test for it first:
>
> ```bash
> [ -d "$target" ] || { echo "no such directory: $target" >&2; exit 1; }
> rudu "$target"
> ```

## stdout vs stderr

**stdout** carries only the table or the CSV. Everything else — the banner, cache statistics, memory warnings, the `--profile` summary, and the access-age summary — goes to **stderr**, so piping never contaminates your data:

```bash
rudu /data --show-atime --sort size 2>/dev/null | head -20
```
