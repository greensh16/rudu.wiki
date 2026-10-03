# HPC Usage

`rudu` was built for shared clusters: large trees, memory-limited batch jobs, and scratch filesystems with purge policies.

## Use the static binary

Take `rudu-linux-x86_64` from [Releases](https://github.com/greensh16/rudu/releases/latest)
— it is statically linked (musl) with no libc dependency, so it runs on the
older enterprise Linux that clusters use. A glibc-linked build fails on, for
example, NCI's Gadi (Rocky 8, glibc 2.28) with `GLIBC_2.34 not found`. See
[[Installation]].

## Memory limiting

Batch schedulers kill jobs that exceed their memory request. `--memory-limit` makes `rudu` degrade instead:

```bash
rudu /scratch/ab12 --memory-limit 1800
```

| Usage vs limit | Behaviour |
|---|---|
| below 95% | Normal operation |
| 95–100% | Caching is switched off and optional work is shed; a warning is printed |
| above 100% | Scan stops early and reports **partial results** |

A truncated scan still exits `0`, with a warning on stderr:

```
⚠️  Memory limit exceeded, terminating scan early
WARNING: Memory limit reached (1800 MB). Showing partial results.
```

> Set the limit **below** your job's allocation, not equal to it — the limit governs `rudu`'s own resident memory, and the scheduler counts the whole process.

### Threads in memory-limited mode

Passing `--memory-limit` without `--threads` caps the pool at **2 threads** to reduce peak memory, and says so:

```
HPC mode: Using 2 threads to minimize memory usage
```

Pass `--threads N` explicitly to override — it always wins.

## SLURM

```bash
#!/bin/bash
#SBATCH --job-name=rudu-audit
#SBATCH --mem=2G
#SBATCH --cpus-per-task=4
#SBATCH --time=00:30:00

export RUDU_CACHE_DIR=$TMPDIR/rudu-cache

rudu /scratch/ab12/$USER \
  --memory-limit 1800 \
  --threads 4 \
  --show-atime \
  --sort size \
  --output $HOME/scratch-audit-$(date +%F).csv
```

## PBS / PBSPro

```bash
#!/bin/bash
#PBS -l mem=1gb
#PBS -l ncpus=2
#PBS -l walltime=00:20:00

export RUDU_CACHE_DIR=$PBS_JOBFS/rudu-cache

rudu /scratch/ab12/$USER \
  --memory-limit 900 \
  --threads 2 \
  --no-cache \
  --older-than 100 \
  --output $HOME/at-risk.csv
```

Point `RUDU_CACHE_DIR` at job-local storage (`$TMPDIR`, `$PBS_JOBFS`) rather than a network home directory.

## Lustre and other network filesystems

Metadata operations dominate — `rudu` issues one `lstat` per entry, and on Lustre those go to the metadata servers.

- **Do not** maximise threads. More concurrent metadata requests can slow the whole filesystem down for everyone, not just you. Start at `--threads 4` and measure.
- Exclude what you do not need: `--exclude .git node_modules`.
- Run large audits in a batch job, not on a shared login node.
- The cache pays off enormously here — a repeat scan skips the metadata round-trips entirely.

## Ownership on HPC systems

`--show-owner` resolves UIDs through `getpwuid_r`, falling back to `getent` when NSS/LDAP is slow or partly unavailable, with per-UID caching so each UID is resolved once. On a directory owned by many users this is still the most expensive display option — leave it off unless you need it.

## A practical quota workflow

```bash
# 1. What is big?
rudu /scratch/ab12/$USER --depth 2 --show-files false --sort size

# 2. What is big AND cold — i.e. what will the purge take?
rudu /scratch/ab12/$USER --older-than 100 --min-size 1GB --sort size

# 3. Keep a record before deleting anything
rudu /scratch/ab12/$USER --show-atime --no-cache --output audit-$(date +%F).csv
```

Step 3 uses `--no-cache` deliberately: cached access times can be stale, and this is the number you are about to act on. See [[Caching]].

## Group stocktakes

To survey a whole group's storage across several projects at once — who owns
what, how much is cold, who is using the inodes — see [[Stocktake Reports]],
which includes a Gadi PBS script.
