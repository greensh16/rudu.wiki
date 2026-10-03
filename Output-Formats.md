# Output Formats

## Terminal table

The default. One row per entry:

```
[DIR]  1.23 MB      alice      42     data/raw
[FILE] 819.20 kB    alice             data/raw/run.nc
 │      │            │          │      │
 │      │            │          │      └─ path, relative to the scan root
 │      │            │          └─ inode count (--show-inodes)
 │      │            └─ owner (--show-owner)
 │      └─ size, human-readable
 └─ entry type
```

The scan root itself appears as the first row with an empty path.

With `--show-atime`, a header row and two extra columns appear — see [[Scratch Purge Policies]].

### stdout vs stderr

**stdout** carries only the table. The banner, cache stats, warnings, `--profile` output and the access-age summary all go to **stderr**:

```bash
rudu /data --sort size 2>/dev/null | head -20     # clean table
rudu /data --show-atime 2>summary.txt             # keep the summary separately
```

## CSV

```bash
rudu /data --output report.csv
rudu /data --output /dev/stdout      # or straight to a pipe
```

### Schema

Column order is stable across runs. The access-age columns are empty unless `--show-atime` was passed, so the shape never changes.

| Column | Type | Notes |
|---|---|---|
| `entry_type` | `DIR` / `FILE` | Symlinks and special files are `FILE` |
| `size_bytes` | integer | Disk usage in bytes (`st_blocks × 512`) |
| `size_human` | string | e.g. `1.23 MB` |
| `owner` | string | Empty unless `--show-owner` |
| `path` | string | Absolute path |
| `inodes` | integer | Directories only; empty unless `--show-inodes` |
| `atime` | `YYYY-MM-DD` | Empty unless `--show-atime` |
| `atime_unix` | integer | Last access, seconds since epoch |
| `age_days` | integer | Whole days since last access |
| `at_risk_bytes` | integer | Directories only; bytes past `--purge-days` |

Example:

```csv
entry_type,size_bytes,size_human,owner,path,inodes,atime,atime_unix,age_days,at_risk_bytes
DIR,1228800,1.23 MB,,/scratch/ab12/cold,,2026-01-01,1767243060,250,1228800
FILE,819200,819.20 kB,,/scratch/ab12/cold/run2019.nc,,2026-03-02,1772427060,190,
```

Note `path` is absolute in CSV, unlike the terminal table which strips the scan root.

### Analysing it

```python
import pandas as pd

df = pd.read_csv("audit.csv")
files = df[df.entry_type == "FILE"]

# Biggest cold files
print(files[files.age_days >= 100].nlargest(20, "size_bytes")[["path", "size_human", "age_days"]])

# Reclaimable total
print(f"{files[files.age_days >= 100].size_bytes.sum() / 1e12:.2f} TB at risk")
```

```bash
# Same thing, no Python: top 20 at-risk files by size
awk -F, 'NR>1 && $1=="FILE" && $9>=100 {print $2, $5}' audit.csv | sort -rn | head -20
```

> Directory rows aggregate the files beneath them. Filter to `entry_type == "FILE"` before summing, or you will count every byte many times over.

## HTML stocktake report

```bash
rudu --report stocktake.html --source /g/data/gb02 /g/data/if69
```

A single self-contained HTML page — summary tiles, a bar per source, an
interactive per-owner chart and a sortable table — instead of the terminal
table. Nothing is written to stdout; progress and a one-line-per-source summary
go to stderr. See [[Stocktake Reports]].

The aggregated numbers are embedded in the page as JSON, so a script can read
them back without re-scanning:

```python
import json, re

html = open("stocktake.html").read()
data = json.loads(re.search(r'id="data">(.*?)</script>', html, re.S).group(1))

for s in data["sources"]:
    print(s["label"], s["bytes"], s["stale"], s["inodes"])
for o in data["owners"]:          # o["b"] / o["i"]: bytes / inodes by source label
    print(o["o"], sum(o["b"].values()), o["stale"], o["files"], o["dirs"])
```

Treat this as a convenience, not a stable schema — it is the page's own data and
may change between releases. Use `--output` CSV for anything long-lived.

## Profiling output

```bash
rudu /data --profile
```

Prints per-phase timings (`Setup`, `Cache-load`, `WalkDir`, `Disk-usage I/O`, `Aggregation`, `Filtering`, `Output`), peak RSS, and cache hit rate — all to stderr.

Combined with `--output`, it also writes a machine-readable sidecar next to the CSV: `report.csv` produces `report.stats.json`.
