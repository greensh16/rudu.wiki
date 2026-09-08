# Performance Tuning

## Measure first

```bash
rudu /data --profile
```

Reports peak RSS, cache hit rate, and per-phase timings:

```
Scan phase timings
  Setup                 0 ms
  Cache-load            2 ms
  WalkDir             184 ms     <-- usually the one that matters
  Disk-usage I/O       61 ms
  Aggregation          12 ms
  Filtering             1 ms
  Output                3 ms
```

Tune the phase that actually dominates.

## Where the time goes

The pipeline is a fork-join over a sequentially collected entry list:

```
WalkDir traversal   (single-threaded)   ← readdir + cache checks
        ↓
lstat per entry     (parallel)          ← one syscall per entry
        ↓
aggregation         (mostly sequential)
        ↓
build + sort        (parallel)
```

The **directory walk is single-threaded** and usually dominates a cold scan, so adding threads has limited effect on the walk itself. Threads help the `lstat` phase, which is where the syscalls are.

## Threads

```bash
rudu /data --threads 8
```

Defaults to all cores. More is not always better:

- **Local SSD/NVMe** — all cores is usually fine.
- **Lustre / NFS / network filesystems** — start low (4) and measure. Excessive concurrent metadata requests slow the filesystem for every user on it.
- **Memory-limited jobs** — fewer threads means lower peak memory. `--memory-limit` caps at 2 threads unless you pass `--threads`.

## Cheapest wins

**Exclude expensive subtrees.** Skipping them avoids the walk entirely:

```bash
rudu /project --exclude .git node_modules target __pycache__
```

**Leave `--show-owner` off** unless needed — UID resolution goes through NSS, which can be slow on LDAP-backed HPC systems. Results are cached per UID, so the cost is per distinct owner, not per file.

**Let the cache work.** A repeat scan of a mostly-unchanged tree skips whole subtrees. Do not reach for `--no-cache` by habit — use it when correctness matters more than speed (see [[Caching]]).

**Reduce output, not work.** `--depth` and `--min-size` only shrink what is printed; the scan cost is the same. They make output readable, not scans faster.

## Experimental thread strategies

Hidden flags; behaviour may change.

```bash
rudu /data --threads-strategy io-heavy               # 2× CPU count, for I/O-bound trees
rudu /data --threads-strategy work-stealing-uneven   # for very uneven trees
rudu /data --threads-strategy num-cpus-minus1        # leave a core free
```

> `work-stealing-uneven` takes a different code path that **does not use the cache** and does not support `--memory-limit`. It is experimental; measure before trusting it.

## Realistic expectations

`rudu` wins on large trees, where parallel `lstat` and the cache pay off. On a small directory, process startup and thread-pool setup outweigh any benefit — plain `du` will win on a few hundred files. The crossover is in the low thousands.

## Benchmarks

```bash
cargo bench --bench profiling
cargo bench --bench profiling -- --quick
RUDU_BENCHMARK_PATH=/large/dir cargo bench
```

Criterion writes HTML reports to `target/criterion/`.
