# Installation

## Pre-built binaries (recommended)

Every tagged release publishes static binaries plus SHA256 checksums on the [Releases page](https://github.com/greensh16/rudu/releases).

| Asset | Target | Linkage |
|---|---|---|
| `rudu-linux-x86_64` | Linux, Intel/AMD 64-bit | **static (musl)** — no glibc needed |
| `rudu-linux-aarch64` | Linux, ARM64 | **static (musl)** — no glibc needed |
| `rudu-linux-x86_64-gnu` | Linux, Intel/AMD 64-bit | dynamic, needs glibc ≥ 2.35 |
| `rudu-macos-arm64` | macOS, Apple Silicon | — |

**On an HPC system, take `rudu-linux-x86_64`.** It is statically linked and has
no libc dependency, so it runs on the older enterprise Linux these systems use.
The `-gnu` build is only worth taking on a modern distro, where glibc's
allocator is somewhat faster under heavy multi-threaded work.

```bash
VERSION=v1.5.0
curl -LO https://github.com/greensh16/rudu/releases/download/$VERSION/rudu-linux-x86_64
curl -LO https://github.com/greensh16/rudu/releases/download/$VERSION/rudu-linux-x86_64.sha256

# Verify before running anything you downloaded over a proxy
shasum -a 256 -c rudu-linux-x86_64.sha256

chmod +x rudu-linux-x86_64
mkdir -p ~/bin && mv rudu-linux-x86_64 ~/bin/rudu
```

Add `~/bin` to your `PATH` if it is not already there. On a shared HPC system this is usually the right place — you rarely have write access to `/usr/local/bin`.

> Checksum files are published from v1.5.0 onward. Earlier releases ship the binaries only.

## From crates.io

```bash
cargo install rudu-hpc
```

The package is named **`rudu-hpc`**, but the installed command is still `rudu`.
See [the naming note](#the-crate-is-rudu-hpc-not-rudu) below.

Requires a Rust toolchain. On an HPC login node without one, use the pre-built
binaries above.

## From source

Requires a Rust toolchain (edition 2024, so Rust 1.85+; the code uses let-chains, which need 1.88+).

```bash
git clone https://github.com/greensh16/rudu.git
cd rudu
cargo build --release
# binary at ./target/release/rudu
cargo install --path .   # or install to ~/.cargo/bin
```

## The crate is `rudu-hpc`, not `rudu`

[![crates.io](https://img.shields.io/crates/v/rudu-hpc)](https://crates.io/crates/rudu-hpc)
[![docs.rs](https://img.shields.io/docsrs/rudu-hpc)](https://docs.rs/rudu-hpc)

⚠️ **Install `rudu-hpc`, not `rudu`.**

```bash
cargo install rudu-hpc     # ✅ this project
cargo install rudu         # ❌ an unrelated project by another author
```

The name `rudu` on crates.io was already taken by a different, unrelated tool
before this project was published, so this crate is published as `rudu-hpc`.

Only the *package* name changed. Everything else is unaffected:

| | Name |
|---|---|
| crates.io package | `rudu-hpc` |
| Installed command | `rudu` |
| Library crate (`use rudu::...`) | `rudu` |
| Cache directory | `~/.cache/rudu/` |

API documentation is published at **[docs.rs/rudu-hpc](https://docs.rs/rudu-hpc)**.

## Verify

```bash
rudu --version   # rudu 1.5.0
rudu --help
```

## Uninstall

`rudu` is a single binary with no installed state except its cache:

```bash
rm ~/bin/rudu                 # or: cargo uninstall rudu
rm -rf ~/.cache/rudu/         # cached scan metadata
```

See [[Caching]] for where the cache lives when `RUDU_CACHE_DIR` or `XDG_CACHE_HOME` is set.
