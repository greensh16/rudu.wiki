# Caching

`rudu` keeps an on-disk cache so repeat scans skip unchanged subtrees. The second run of the same tree is typically near-instant.

```
$ rudu /data                     # first run
📦 No cache found, performing full scan
Cache updated with 10 entries

$ rudu /data                     # second run
📊 Cache stats: 4 hits, 0 misses (100% hit rate)
```

## Where the cache lives

**Never inside the tree you scanned.** Writing there would change the very directory mtimes the cache validates against.

1. `$RUDU_CACHE_DIR` if set
2. otherwise `$XDG_CACHE_HOME/rudu/`
3. otherwise `~/.cache/rudu/`

One file per scanned root, named from a hash of the root path, in `bincode` format and written atomically (temp file + rename), so an interrupted run cannot leave a corrupt cache.

## When it is invalidated

The **whole** cache is discarded if any of these differ: the `rudu` version, the TTL (`--cache-ttl`, default 604800 s = 7 days), the root path, or the root directory's own mtime.

An **individual subtree** is re-scanned unless the directory *and every cached directory beneath it* still match their recorded mtime and link count. That deep check is what catches files added, removed, or renamed at any depth.

The **scan root is never a cache hit**, because its own mtime says nothing about changes deeper in the tree.

## The one thing it cannot detect

> **Editing a file in place changes no directory's mtime.**

If a file's contents change but nothing is created, deleted, or renamed, no directory metadata changes, so the subtree still validates as a hit and its cached size is reused. This is inherent to directory-level caching, not a bug that can be fixed by checking harder.

It is picked up when the TTL expires, or immediately with:

```bash
rudu /data --no-cache
```

Use `--no-cache` whenever you need numbers you would act on irreversibly.

## Access times and the cache

Each entry's raw `atime` is cached, but **never** a derived rollup — the `--purge-days` threshold can change between runs, so directory rollups are recomputed from restored entries every time. atime is cached even when `--show-atime` was not used, so a plain run's cache still serves a later access-age run.

A restored atime can be older than reality (see [[Scratch Purge Policies]]). Since atime only moves forward, this over-states age and never hides risk.

## Controlling it

```bash
rudu /data --no-cache              # ignore and do not write the cache
rudu /data --cache-ttl 3600        # treat a cache older than 1 hour as stale
rudu /data --cache-ttl 0           # effectively always rescan
```

Clear it manually:

```bash
rm -rf ~/.cache/rudu/              # or $RUDU_CACHE_DIR
```

## Cache and `--memory-limit`

If a scan approaches its memory limit, caching is switched off mid-run to shed memory, and **nothing is saved**. A scan cut short by the limit is incomplete — persisting it would poison later runs with truncated totals. You will see:

```
⚠️  Cache saving disabled due to memory constraints
```

## Shared filesystems

The cache is per-user and keyed by root path, so two users scanning the same project keep separate caches. On a shared login node, set `RUDU_CACHE_DIR` to somewhere on fast local disk rather than a slow network home directory:

```bash
export RUDU_CACHE_DIR=/tmp/$USER/rudu-cache
```
