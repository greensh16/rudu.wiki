# Development

```bash
git clone https://github.com/greensh16/rudu.git
cd rudu
cargo build
cargo test
```

## The CI gates

All four are enforced on every push and PR to `main`. Run them before pushing:

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
```

`cargo test` covers unit, integration, and doc tests in one invocation.

## ⚠️ Lint for Linux too, not just your host

CI lints on Linux. `libc`'s types differ by platform, so a clean clippy run on macOS is **not** evidence CI will pass. On macOS also run:

```bash
rustup target add x86_64-unknown-linux-gnu
cargo clippy --target x86_64-unknown-linux-gnu --all-targets -- -D warnings
```

This catches two classes of failure a native run cannot see:

1. **Platform-dependent casts.** `st_nlink` is `u16` on macOS but `u64` on Linux; `st_dev` is `i32` vs `u64`; `suseconds_t` is `i32` vs `i64`. A cast that is load-bearing on one platform is a redundant-cast error on the other.
2. **`#[cfg(target_os = "linux")]` blocks**, which macOS never compiles at all.

Both classes have broken CI before. `cargo clippy` needs no linker for a cross target, so this works without a cross toolchain.

## Running a single test

```bash
cargo test --lib                                    # unit tests only
cargo test --test integration_tests                 # integration tests
cargo test test_min_size_hides_small_entries        # one test by name
cargo test cache                                    # cache module
```

## Architecture in one screen

All modules live in `src/lib.rs`; `src/main.rs` is a thin binary that imports from the library crate.

```
main.rs:  Args::parse → thread pool → exclude matcher
        → scan::scan_files_and_dirs → atime rollup
        → process_entries (display filters) → output::render_{csv,terminal}
```

| Module | Responsibility |
|---|---|
| `scan.rs` | Traversal, `lstat`, aggregation, cache integration |
| `cache/` | On-disk incremental cache (bincode, atomic writes) |
| `atime.rs` | Access-age rollups and the summary |
| `utils.rs` | `lstat` wrapper, owner resolution, glob expansion, size parsing |
| `output/` | Terminal and CSV renderers |
| `memory.rs` / `metrics.rs` | RSS monitoring, phase timing |

## Invariants worth knowing before you change things

- **Display filters do not change totals.** `--depth`, `--min-size`, and `--older-than` are applied in `process_entries`, never during the scan. Filtering during the walk would make directory sizes wrong. `--exclude` is the deliberate exception.
- **Always `lstat`, never `stat`.** Symlinks report their own size and are never followed, matching `du`. Symlinks and special files are leaf entries, never `DIR`.
- **One `lstat` per entry.** Size, mtime, atime, nlink, owner, and `(dev, ino)` all come from the same call — do not add syscalls.
- **The scan root is never a cache hit**, and a subtree hit requires every cached directory beneath it to be unchanged.
- **Only raw atime is cached, never a rollup** — the `--purge-days` threshold can change between runs.
- **A directory reports the oldest leaf beneath it**, not its own atime, because the scan's own `readdir` updates directory atimes.

## Testing gotcha: atimes on macOS

Do not write a test that backdates an atime and then reads it from a subprocess. macOS Spotlight indexes `/var/folders` (where `TempDir` lives) and resets atimes within milliseconds — such a test passes on Linux CI and fails most of the time on a Mac. In-process tests that scan immediately are fine.

## Adding a CLI flag

`Args` implements `Default` (derived by parsing an empty argument list, so it cannot drift from the clap defaults). Benches and tests build `Args` with `..Default::default()`, so adding a flag does not break every call site — keep it that way.

## Releasing

1. Update `CHANGELOG.md` and bump `version` in `Cargo.toml`.
2. Merge to `main` and let CI go green.
3. Tag and push: `git tag v1.5.0 && git push --tags`.

The release workflow re-runs the tests against the tagged commit, **fails if the tag does not match `Cargo.toml`**, then builds Linux x86_64/aarch64 and macOS arm64 binaries with SHA256 checksums and attaches them to a GitHub release.
