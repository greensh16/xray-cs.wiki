# Case Study: Out-of-Memory Kills on NCI Gadi (XR001 + DK001)

**Cluster:** NCI Gadi (normal queue, 48 CPU / 192 GB RAM node)
**Project:** CMIP6 ensemble precipitation analysis
**Xray rules caught:** XR001, DK001

---

## Background

A climate research group at the Australian National University was running a
96-member CMIP6 precipitation ensemble analysis on NCI Gadi. The job was
consistently killed by the PBS walltime limit (4 hours) or the OOM killer
after ~90 minutes, even though the intended computation — computing the
99th-percentile precipitation intensity across the ensemble — should have
required only about 20 minutes of compute time.

The pipeline read 96 NetCDF files (each ~12 GB, 50 years of daily data at
0.25° resolution), performed a spatial regrid, computed a time-series
percentile, and wrote one summary NetCDF file per member.

---

## The Code (Before xray)

```python
# analysis/compute_percentiles.py
import xarray as xr
import numpy as np

MEMBERS = sorted(glob.glob("/g/data/xy34/cmip6/pr_*.nc"))

results = []
for f in MEMBERS:
    ds = xr.open_dataset(f)                            # XR001, IO002
    pr = ds["pr"]
    p99 = float(np.percentile(pr.values, 99))          # XR002, DK001 (via .values)
    results.append({"file": f, "p99": p99})

summary = pd.DataFrame(results)
summary.to_csv("percentiles.csv", index=False)
```

When xray was added to the project's pre-commit hooks, it immediately flagged
three issues:

```
analysis/compute_percentiles.py:7: [XR001] open_dataset called without chunks= — data will be loaded eagerly. Pass chunks="auto" or a concrete dict to enable lazy/Dask loading.
  fix: add chunks="auto" to open_dataset call

analysis/compute_percentiles.py:9: [XR002] .values on lazy xarray variable forces immediate compute of the entire array.

analysis/compute_percentiles.py:9: [DK001] .compute() (via .values) called inside a for loop — consider batching outside the loop.
```

---

## Root Cause

`xr.open_dataset(f)` without `chunks=` loads the entire file into memory
eagerly using the NetCDF4-C library. The 12 GB file filled most of the node's
192 GB RAM on the first iteration. By iteration 16, memory was exhausted.

Even if memory had been sufficient, `.values` on the full `pr` variable
transferred all 12 GB of data from disk to RAM for every member, making the
loop sequential and memory-bound.

---

## The Fix

```python
# analysis/compute_percentiles.py (after)
import xarray as xr
import numpy as np
import dask

MEMBERS = sorted(glob.glob("/g/data/xy34/cmip6/pr_*.nc"))

# Open all members lazily as a single Dask-backed dataset
ds = xr.open_mfdataset(
    MEMBERS,
    chunks={"time": 365, "lat": 90, "lon": 90},
    combine="nested",
    concat_dim="member",
    parallel=True,          # parallelise file opens
)

# Compute all 96 percentiles in one Dask graph
p99 = ds["pr"].quantile(0.99, dim="time")   # lazy xarray operation
p99_values = p99.compute()                  # single .compute() outside loop

summary = p99_values.to_dataframe(name="p99").reset_index()
summary.to_csv("percentiles.csv", index=False)
```

---

## Results

| Metric | Before | After |
|--------|--------|-------|
| Peak memory | > 192 GB (OOM kill) | 31 GB |
| Wall time | Did not complete | 18 minutes |
| Job cost (SU) | ~96 SU (failed) | ~14 SU |

The fix reduced peak memory by 6× and eliminated the job failures entirely.
The Dask scheduler also overlapped file I/O and computation across the 48
CPUs, which is why wall time dropped well below the expected 20 minutes.

---

## What Made the Difference

xray's XR001 rule caught the missing `chunks=` at development time, before
the code was ever submitted to the queue. The fix took 10 minutes. Without the
lint check, the team had spent two weeks debugging OOM kills by progressively
reducing the number of members in each run — a solution that masked the root
cause rather than fixing it.

The key insight xray provided was the connection between a seemingly harmless
kwarg omission (`chunks=`) and the full-memory-load behaviour. The error
message and fix hint gave the developer exactly the information needed to
apply the correct fix on the first attempt.
