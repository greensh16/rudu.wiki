# Installation

## Pre-built binaries (recommended)

Every tagged release publishes static binaries plus SHA256 checksums on the [Releases page](https://github.com/greensh16/rudu/releases).

| Asset | Target |
|---|---|
| `rudu-linux-x86_64` | Linux, Intel/AMD 64-bit |
| `rudu-linux-aarch64` | Linux, ARM64 |
| `rudu-macos-arm64` | macOS, Apple Silicon |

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

## From source

Requires a Rust toolchain (edition 2024, so Rust 1.85+; the code uses let-chains, which need 1.88+).

```bash
git clone https://github.com/greensh16/rudu.git
cd rudu
cargo build --release
# binary at ./target/release/rudu
cargo install --path .   # or install to ~/.cargo/bin
```

## ⚠️ Do not `cargo install rudu`

The name `rudu` on crates.io belongs to **a different, unrelated project**. Running `cargo install rudu` will install that tool, not this one. Install from a release binary or from source as above.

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
