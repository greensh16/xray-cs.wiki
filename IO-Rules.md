# Scientific I/O Rules (IO001–IO006)

These rules target common mistakes when reading and writing scientific data
formats: NetCDF4, HDF5, Zarr, and related formats. On HPC file systems (Lustre,
GPFS) the stakes are higher than on workstations: incorrect access patterns can
exhaust file-system metadata servers and cause cluster-wide slowdowns.

---

## IO001

**NetCDF4 opened without `mode='r'`**
Default severity: **Hint**

### What is flagged

```python
from netCDF4 import Dataset

nc = Dataset("data.nc")              # ← IO001 — default mode is 'r' but implicit
nc = Dataset("data.nc", "r+")        # ← IO001 — write access on a read workflow
```

### Why does this matter?

Opening a NetCDF4 file without an explicit `mode=` relies on the default
(`'r'`), which is correct but fragile — a refactor that passes the path as a
keyword argument can accidentally default to write mode. Explicitly specifying
`mode='r'` documents intent and prevents accidental modifications to shared
input data on a Lustre file system where write-back caching can corrupt files
under concurrent access.

### Correct pattern

```python
with Dataset("data.nc", mode="r") as nc:
    data = nc.variables["temperature"][:]
```

---

## IO002

**`xr.open_dataset` inside a loop**
Default severity: **Warning**

### What is flagged

```python
for f in files:
    ds = xr.open_dataset(f)          # ← IO002
    result = ds["var"].mean()
    results.append(result)
```

### Why is this slow on HPC?

Every `open_dataset` call acquires an OS file handle and reads the file's
metadata (coordinate variables, attribute dictionaries). On a Lustre file
system this involves a metadata server lookup, which is expensive and
serialised. For 1000 files this means 1000 sequential metadata operations on
the head node.

`xr.open_mfdataset` handles the same pattern with one metadata pass and can
parallelise the reads via Dask.

### Correct pattern

```python
ds = xr.open_mfdataset(files, chunks="auto", combine="by_coords")
result = ds["var"].mean("time").compute()
```

---

## IO003

**Zarr store opened without explicit `consolidated=`**
Default severity: **Hint**

### What is flagged

```python
import zarr

store = zarr.open("data.zarr")                       # ← IO003
ds = xr.open_dataset("data.zarr", engine="zarr")    # ← IO003
```

### Why does this matter?

A Zarr store on a parallel file system (Lustre, GPFS, S3) contains one
metadata file per chunk. Without `consolidated=True`, every array access
reads the metadata for each chunk individually — potentially thousands of
small metadata operations. Consolidated metadata stores all chunk metadata in
a single `.zmetadata` file, reducing startup from O(chunks) to O(1) metadata
reads.

### Correct pattern

```python
# Write — consolidate metadata at creation time
zarr.consolidate_metadata("data.zarr")

# Read — tell Zarr to use the consolidated metadata
store = zarr.open_consolidated("data.zarr")
ds = xr.open_dataset("data.zarr", engine="zarr", consolidated=True)
```

---

## IO004

**`h5py` dataset sliced without specifying `chunks`**
Default severity: **Warning**

### What is flagged

```python
import h5py

with h5py.File("data.h5", "r") as f:
    data = f["dataset"][:]           # ← IO004 — full read, no chunk info
    slice_ = f["dataset"][0:100]     # ← IO004
```

### Why is this slow on HPC?

HDF5 files written without explicit chunking use contiguous storage. Slicing
a contiguous dataset requires reading from the start of the file to the end
of the requested slice, even if only a small subset is needed. Specifying
chunk sizes at write time (and reading chunk-aligned slices) converts random
access from O(file_size) to O(chunk_size).

At read time, the issue is accessing the dataset without knowing the chunk
shape — `f["dataset"].chunks` returns the chunk shape and guides efficient
slicing.

### Correct pattern

```python
with h5py.File("data.h5", "r") as f:
    ds = f["dataset"]
    chunks = ds.chunks                 # inspect chunk shape
    if chunks:
        # Read chunk-aligned slices
        data = ds[0:chunks[0], 0:chunks[1]]
    else:
        # Contiguous — read in one shot or rechunk when writing
        data = ds[:]
```

### References

- [h5py chunked storage](https://docs.h5py.org/en/stable/high/dataset.html#chunked-storage)

---

## IO005

**`h5py.File` opened without `swmr=True` in a parallel context**
Default severity: **Warning**

### What is flagged

```python
import h5py

# Inside a parallel section (multiprocessing, MPI, Dask worker)
f = h5py.File("data.h5", "r")      # ← IO005 — no swmr=True
```

### Why is this a problem?

HDF5's standard (SWMR-off) mode does not support concurrent reads from
multiple processes to the same file opened in write mode, and some HDF5
library builds enforce a single-writer/single-reader lock even for read-only
access. On clusters, multiple Dask workers or MPI ranks reading the same HDF5
file without SWMR mode can produce corrupted reads or deadlocks.

SWMR (Single-Writer Multiple-Reader) mode removes this restriction for
read-only access.

### Correct pattern

```python
with h5py.File("data.h5", "r", swmr=True) as f:
    data = f["dataset"][:]
```

### References

- [h5py SWMR docs](https://docs.h5py.org/en/stable/swmr.html)

---

## IO006

**`xr.open_dataset(engine="scipy")` on large files**
Default severity: **Warning**

### What is flagged

```python
ds = xr.open_dataset("data.nc", engine="scipy")   # ← IO006
```

Flagged when the file's extension suggests it may be large (`.nc`, `.nc4`,
`.cdf`), or when the configurable `io.scipy_size_threshold_mb` threshold is
exceeded.

### Why is this slow on HPC?

The `scipy` NetCDF engine reads the entire file into memory as a memory-mapped
array. For multi-GB NetCDF4 files this consumes all available memory and
falls back to slow page-fault-based I/O. The `netcdf4` engine (via the
NetCDF4-C library) uses the HDF5 chunking and compression features of NetCDF4,
enabling out-of-core and parallel access.

### Correct pattern

```python
ds = xr.open_dataset("data.nc", engine="netcdf4", chunks="auto")
```

### Configuration

```toml
[io]
# Flag scipy engine usage on files above this size (MB). Default: 100.
scipy_size_threshold_mb = 100
```
