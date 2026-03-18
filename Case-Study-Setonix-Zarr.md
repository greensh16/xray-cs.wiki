# Case Study: Zarr Metadata Bottleneck on Pawsey Setonix (IO003 + XR007)

**Cluster:** Pawsey Setonix (Lustre scratch, work partition, 128 CPU / 230 GB RAM node)
**Project:** Regional ocean model ensemble post-processing
**Xray rules caught:** IO003, XR007

---

## Background

An oceanography group at the University of Western Australia was post-processing
output from a 50-member regional ocean model (ROM) ensemble. Each ensemble member
was stored as a Zarr store on Setonix's Lustre scratch file system, one store per
member, ~80 GB each.

Their post-processing script opened each Zarr store, concatenated along a new
`member` dimension using `xr.concat`, and computed the ensemble mean temperature
anomaly. The script was submitted as a 2-hour Slurm job but consistently hit the
walltime limit on anything more than 10 members.

---

## The Code (Before xray)

```python
# post_process/ensemble_mean.py
import xarray as xr
import numpy as np
from pathlib import Path

STORES = sorted(Path("/scratch/pawsey0001/user/ensemble").glob("member_*/"))

# Concatenate members one at a time
combined = xr.open_dataset(str(STORES[0]), engine="zarr")   # IO003

for store in STORES[1:]:
    ds = xr.open_dataset(str(store), engine="zarr")         # IO003
    combined = xr.concat([combined, ds], dim="member")      # XR007

# Compute anomaly relative to ensemble mean
mean_temp = combined["temp"].mean("member")
anomaly = combined["temp"] - mean_temp
anomaly.to_netcdf("ensemble_anomaly.nc")
```

xray flagged the code as soon as it was added to the CI pipeline:

```
post_process/ensemble_mean.py:9: [IO003] xr.open_dataset with engine="zarr" called without consolidated=True. On parallel file systems, unconsolidated Zarr metadata causes O(chunks) metadata requests per open.
  fix: pass consolidated=True to xr.open_dataset

post_process/ensemble_mean.py:12: [IO003] xr.open_dataset with engine="zarr" called without consolidated=True.
  fix: pass consolidated=True to xr.open_dataset

post_process/ensemble_mean.py:13: [XR007] xr.concat called inside a loop — this is O(n²) in memory and time. Accumulate into a list and call xr.concat once.
  fix: collect datasets in a list outside the loop, then call xr.concat(list, dim=...)
```

---

## Root Cause: Two Independent Issues

### Issue 1: Zarr metadata storms (IO003)

Each Zarr store on Lustre contained ~8,000 chunk metadata files (one `.zarray`
and `.zattrs` per variable chunk). Without `consolidated=True`, each
`xr.open_dataset` call issued ~8,000 metadata stat() calls to the Lustre MDS
(metadata server). For 50 members this was 400,000 metadata operations — enough
to saturate the Lustre MDS and slow down every other user on the filesystem.

The Pawsey sysadmin team had already noticed the load from this job; xray's
IO003 diagnosis confirmed the cause.

### Issue 2: O(n²) xr.concat in a loop (XR007)

The `xr.concat([combined, ds], dim="member")` pattern inside the loop meant
that for member N, the entire dataset from members 1 through N-1 was copied.
For 50 members of 80 GB each:

- Total copies: 1 + 2 + ... + 49 = 1,225 full-dataset copies
- Total data moved: ~49 TB of intermediate copies
- Peak memory: held two full 80 GB datasets simultaneously during the last concat

---

## The Fix

```python
# post_process/ensemble_mean.py (after)
import xarray as xr
import zarr
from pathlib import Path

STORES = sorted(Path("/scratch/pawsey0001/user/ensemble").glob("member_*/"))

# Step 0 (one-time setup, run separately): consolidate metadata for each store
# for store in STORES:
#     zarr.consolidate_metadata(str(store))

# Open all stores lazily with consolidated metadata
datasets = [
    xr.open_dataset(
        str(store),
        engine="zarr",
        consolidated=True,             # IO003 fix: single metadata read per store
        chunks="auto",
    )
    for store in STORES
]

# Concatenate once outside the loop — O(n) not O(n²)
combined = xr.concat(datasets, dim="member")   # XR007 fix

# Compute anomaly
mean_temp = combined["temp"].mean("member")
anomaly = (combined["temp"] - mean_temp).compute()
anomaly.to_netcdf("ensemble_anomaly.nc")
```

A one-time metadata consolidation script was also added:

```python
# scripts/consolidate_zarr_metadata.py
import zarr
from pathlib import Path

for store in sorted(Path("/scratch/pawsey0001/user/ensemble").glob("member_*/")):
    print(f"Consolidating {store.name}...")
    zarr.consolidate_metadata(str(store))
    print(f"  done.")
```

---

## Results

| Metric | Before | After |
|--------|--------|-------|
| Time to open 50 stores | ~45 minutes | 8 seconds |
| Lustre MDS operations | ~400,000 | ~50 |
| Peak memory | ~160 GB (often OOM) | 22 GB |
| Total wall time (50 members) | Did not complete (2h limit) | 34 minutes |
| Slurm SU cost | ~256 SU (failed) | ~37 SU |

The metadata consolidation reduced open time from 45 minutes to 8 seconds — a
350× speedup for the I/O phase alone. The O(n²) → O(n) concat change reduced
peak memory by 7× and eliminated the OOM kills.

---

## Lessons

**Zarr on Lustre requires consolidated metadata.** Lustre MDS latency per
operation is 1–5 ms; 400,000 operations × 2 ms = 13 minutes just for metadata.
This cost is invisible on a local SSD where stat() is ~10 µs.

**xr.concat in a loop is a well-known anti-pattern** for pandas (where
`pd.concat` in a loop triggers the same quadratic copy behaviour), but it
is easy to write by analogy and hard to notice without a linter.

Both issues were caught in the first xray run on a freshly written script —
before the developer had ever submitted a job. The combination of the lint
warning and the fix hint (`collect datasets in a list and call xr.concat once`)
gave enough context to fix both issues without needing to understand the
internals of Zarr or Dask.
