# Troubleshooting

## "It printed nothing and succeeded"

Scanning a path that does not exist is **not** an error. The walker skips entries it cannot read, so a typo gives you an empty result and exit code `0`.

```bash
[ -d "$target" ] || { echo "no such directory: $target" >&2; exit 1; }
rudu "$target"
```

The same applies to directories you lack permission to read: they are skipped silently, so totals under them will be understated. Run as a user who can read the tree.

## `GLIBC_2.xx not found` on startup

```
./rudu-linux-x86_64: /lib64/libc.so.6: version `GLIBC_2.34' not found
```

You have a **glibc-linked** binary on a system with an older glibc. HPC systems
run well behind: NCI's Gadi is Rocky 8 with glibc 2.28, while the binary was
built against 2.35.

Take the statically linked build instead — from v1.5.0 the default Linux assets
(`rudu-linux-x86_64`, `rudu-linux-aarch64`) are static musl binaries with no
libc dependency at all:

```bash
curl -LO https://github.com/greensh16/rudu/releases/latest/download/rudu-linux-x86_64
chmod +x rudu-linux-x86_64 && ./rudu-linux-x86_64 --version
```

Only the suffixed `rudu-linux-x86_64-gnu` asset needs a modern glibc. Check what
your system has with `ldd --version`.

To confirm a binary is static: `file rudu-linux-x86_64` should say
`statically linked` (or `static-pie linked`), and `ldd rudu-linux-x86_64` should
report `not a dynamic executable`.

> `--show-owner` still works on the static build. Static musl cannot do
> NSS/LDAP lookups through `getpwuid_r`, so rudu falls back to the system
> `getent` binary and caches each UID it resolves.

## Numbers disagree with `du`

`rudu` and `du` should agree — both report `st_blocks × 512`, never follow symlinks, count each hard-linked inode once, and include each directory's own blocks. If they differ, check:

1. **`du` flags.** `du -b`/`--apparent-size` reports *file size*, not disk usage, and will differ from both `rudu` and plain `du`. Compare against `du -s` or `du -sk`.
2. **A stale cache.** Re-run with `--no-cache`. If the numbers change, see below.
3. **`--exclude`.** Excluded content is genuinely not counted; `du` counted it.
4. **Permissions.** Unreadable subtrees are skipped silently by `rudu` while `du` prints errors.

## Sizes look stale

The cache cannot detect **in-place file edits** — changing a file's contents without creating, deleting, or renaming anything changes no directory mtime, so the subtree still validates as a cache hit.

```bash
rudu /data --no-cache        # authoritative
rudu /data --cache-ttl 0     # same effect, keeps writing a fresh cache
```

This is inherent to directory-level caching. Details in [[Caching]].

## Access ages look wrong

- **Everything shows `0d`.** Something read the files after you expected. Note that `rudu` itself updates *directory* atimes when it walks them — that is exactly why a directory reports its oldest *file*, not its own atime.
- **A directory shows `-`.** It contains no files anywhere beneath it, so there is no access data. Not an error.
- **Ages seem too old.** Cached atimes are conservative and can lag reality. Confirm with `--no-cache`.
- **Everything shows the same date.** Check whether the filesystem is mounted `noatime` — `mount | grep scratch`. If so, atime never updates and these numbers are meaningless.

See [[Scratch Purge Policies]] for the full set of caveats.

## `--threads` seems to be ignored

`--threads 0` is rejected with an error (exit `1`). Otherwise `--threads N` always wins, including over `--memory-limit`'s 2-thread default. If you passed `--memory-limit` *without* `--threads`, you will see:

```
HPC mode: Using 2 threads to minimize memory usage
```

That is the memory ceiling doing its job, not a bug. Pass `--threads` to override.

## Scan stopped early

```
⚠️  Memory limit exceeded, terminating scan early
WARNING: Memory limit reached (900 MB). Showing partial results.
```

The results are real but incomplete, and nothing was cached (a truncated scan must not poison later runs). Raise `--memory-limit`, lower `--threads`, or narrow the scan with `--exclude` / a deeper starting path.

## Owner shows `unknown`

The UID has no passwd entry — a deleted account, or an NSS/LDAP lookup that failed. `rudu` tries `getpwuid_r` then `getent`. Check with `getent passwd <uid>`.

## `cargo install rudu` installed the wrong tool

The crates.io name `rudu` belongs to an unrelated project by another author. This project is published as **`rudu-hpc`**:

```bash
cargo uninstall rudu
cargo install rudu-hpc
```

The installed command is still `rudu` either way, so check which one you have with `rudu --version` — this project reports `rudu 1.5.0` or later. See [[Installation]].

## Slow on a network filesystem

Expected: one `lstat` per entry, and on Lustre/NFS those are network round-trips. Lower `--threads`, exclude what you do not need, and let the cache work. See [[Performance Tuning]] and [[HPC Usage]].

## Reporting a bug

Please include:

```bash
rudu --version
uname -srm
rudu <your args> --profile        # timings and cache stats
```

plus the filesystem type (`df -T <path>` on Linux, `mount | grep <path>`) — behaviour genuinely differs between local disk, Lustre, and NFS. [Open an issue](https://github.com/greensh16/rudu/issues).
