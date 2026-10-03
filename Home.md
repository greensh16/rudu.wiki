# rudu

A fast, Rust-powered replacement for `du`, built for large filesystems and HPC scratch space.

`rudu` walks a tree in parallel, reports **true disk usage** (`st_blocks × 512`, the same number `du` gives), and adds the things `du` never had: an incremental cache, a memory ceiling for batch jobs, and access-age reporting that tells you how close your data is to a scratch purge policy.

```bash
rudu /scratch/ab12/$USER --older-than 100 --sort size
```

> Lists exactly what a 100-day purge will delete, largest first.

```bash
cargo install rudu-hpc     # the package is rudu-hpc; the command is rudu
```

Or grab a pre-built binary from [Releases](https://github.com/greensh16/rudu/releases) — see [[Installation]].

---

## Start here

| I want to… | Page |
|---|---|
| Install it | [[Installation]] |
| See every flag | [[CLI Reference]] |
| Find what a scratch purge will delete | [[Scratch Purge Policies]] |
| Report who owns the data across several projects | [[Stocktake Reports]] |
| Hide noise — small files, `.git`, deep trees | [[Filtering]] |
| Understand why the second run is instant | [[Caching]] |
| Run it inside a SLURM/PBS job | [[HPC Usage]] |
| Make a big scan faster | [[Performance Tuning]] |
| Parse the output in a script | [[Output Formats]] |
| Work out why something looks wrong | [[Troubleshooting]] |
| Build, test, or contribute | [[Development]] |

---

## What makes it different from `du`

- **Parallel traversal** via `rayon`, with a configurable thread pool.
- **Incremental cache** — unchanged subtrees are skipped on repeat scans.
- **Access-age reporting** — `--show-atime` shows how long since data was *read*, which is what scratch purge policies act on. `du` cannot tell you this.
- **Stocktake reports** — `--report` scans several data sources and writes one HTML page of storage, inodes and access age per owner and per source.
- **Memory ceiling** — `--memory-limit MB` degrades gracefully instead of being OOM-killed in a batch job.
- **Structured output** — CSV with a stable schema, an HTML stocktake report, plus per-phase timings with `--profile`.

It matches `du` where it counts: symlinks are never followed, hard links are counted once, and each directory's own inode blocks are included in its total.

## Supported platforms

| Platform | Status |
|---|---|
| Linux (x86_64, aarch64) | Supported, tested in CI |
| macOS (Apple Silicon, Intel) | Supported, tested in CI |
| Other Unix (BSD, etc.) | Likely builds; untested |
| Windows | **Not supported** — the scanner uses Unix-only APIs (`std::os::unix`, `lstat`, `getpwuid_r`) |

## Project links

- [Repository](https://github.com/greensh16/rudu) · [Issues](https://github.com/greensh16/rudu/issues) · [Releases](https://github.com/greensh16/rudu/releases)
- [Changelog](https://github.com/greensh16/rudu/blob/main/CHANGELOG.md) · [Roadmap](https://github.com/greensh16/rudu/blob/main/ROADMAP.md)
