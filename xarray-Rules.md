# xarray Rules (XR001–XR007)

These rules target misuse of the [xarray](https://docs.xarray.dev/) API in HPC
workflows. xarray's lazy evaluation model means that many operations that look
cheap (e.g. accessing `.values`) silently trigger a full compute over potentially
terabytes of data.

---

## XR001

**`open_mfdataset` without `chunks=`**
Default severity: **Warning**

### What is flagged

```python
import xarray as xr

ds = xr.open_mfdataset("*.nc")           # ← XR001
ds = xr.open_mfdataset(files)            # ← XR001
```

### Why is this slow on HPC?

`open_mfdataset` without `chunks=` loads the entire dataset eagerly into memory
using the NetCDF4 library's built-in threading, ignoring Dask entirely. On a
typical NCI Gadi node with 192 GB RAM, an ensemble of 100 monthly CMIP6 files
(~50 GB each) will immediately trigger an out-of-memory kill.

Passing `chunks="auto"` or a concrete dict like `chunks={"time": 100}` defers
reading to Dask, enabling out-of-core processing.

### Correct pattern

```python
# Chunked — opens lazily with Dask
ds = xr.open_mfdataset("*.nc", chunks="auto")
ds = xr.open_mfdataset(files, chunks={"time": 100, "lat": 180, "lon": 360})
```

### References

- [xarray.open_mfdataset docs](https://docs.xarray.dev/en/stable/generated/xarray.open_mfdataset.html)
- [Dask + xarray tutorial](https://tutorial.xarray.dev/intermediate/xarray_and_dask.html)

---

## XR002

**`.values` on a lazy array forces compute**
Default severity: **Warning**

### What is flagged

```python
arr = ds["temperature"]
data = arr.values          # ← XR002 — bare attribute access
print(arr.values.shape)    # ← XR002
```

Not flagged (method call, different semantics):

```python
keys = my_dict.values()    # fine — dict method, not xarray
```

### Why is this slow on HPC?

Accessing `.values` on an xarray variable backed by a Dask array immediately
triggers `dask.compute()` on the entire variable — even if you only need a
slice. On distributed systems this pulls data from remote workers to the client
process, saturating the interconnect for the rest of the job.

### Correct pattern

```python
# Stay lazy until the last possible moment
data = arr.data             # Dask array — still lazy
result = arr.isel(time=0).values  # OK — sliced to a small array first
```

### References

- [xarray lazy evaluation](https://docs.xarray.dev/en/stable/user-guide/dask.html)

---

## XR003

**`ds.load()` inside a loop**
Default severity: **Warning**

### What is flagged

```python
for f in files:
    ds = xr.open_dataset(f)
    ds.load()               # ← XR003
    results.append(ds["var"].values)
```

### Why is this slow on HPC?

`ds.load()` eagerly reads the entire dataset into memory and cancels lazy
evaluation for the object. Inside a loop this means sequential, synchronous I/O
for each file with no opportunity for Dask to overlap reads. Use
`xr.open_mfdataset` with `chunks=` to let Dask parallelise the reads.

### Correct pattern

```python
ds = xr.open_mfdataset(files, chunks="auto")
result = ds["var"].mean("time").compute()
```

---

## XR004

**Missing `engine=` on `open_dataset`**
Default severity: **Hint**

### What is flagged

```python
ds = xr.open_dataset("data.nc")     # ← XR004 (no engine specified)
```

### Why does this matter?

xarray auto-detects the engine (netcdf4, scipy, h5netcdf, zarr, …) by file
extension. On HPC systems the available backends vary by module environment.
An explicit `engine=` makes the code portable and avoids silent fallback to a
slower engine (e.g. `scipy` instead of `netcdf4`).

### Correct pattern

```python
ds = xr.open_dataset("data.nc", engine="netcdf4")
ds = xr.open_dataset("data.zarr", engine="zarr")
```

---

## XR005

**`xr.open_dataset` without context manager**
Default severity: **Hint**

### What is flagged

```python
ds = xr.open_dataset("data.nc")   # ← XR005 — not in a with-block
result = ds["var"].mean()
# file handle is never explicitly closed
```

### Why does this matter?

Open file handles accumulate on long-running HPC jobs. When the OS limit is
reached (`ulimit -n`, typically 1024–65536), subsequent `open()` calls fail.
A `with` block ensures the file descriptor is released deterministically.

### Correct pattern

```python
with xr.open_dataset("data.nc", engine="netcdf4") as ds:
    result = ds["var"].mean().compute()
```

---

## XR006

**`ds.to_array()` without `dim=`**
Default severity: **Warning**

### What is flagged

```python
arr = ds.to_array()          # ← XR006 — unnamed dimension
```

### Why is this a problem?

When `dim=` is omitted, xarray names the new concatenation dimension
`"variable"`. This name is arbitrary and changes if variables are renamed or
the call site is refactored. Downstream code that hard-codes `dim="variable"`
will break silently — the array is still valid, it just has the wrong semantics.
Explicit `dim=` names are self-documenting and stable.

### Correct pattern

```python
arr = ds.to_array(dim="variable")     # explicit — preferred
arr = ds.to_array(dim="ensemble")     # named for the domain
```

---

## XR007

**`xr.concat` inside a loop**
Default severity: **Warning**

### What is flagged

```python
result = xr.DataArray([])
for f in files:
    ds = xr.open_dataset(f)
    result = xr.concat([result, ds["var"]], dim="time")  # ← XR007
```

### Why is this slow on HPC?

Each `xr.concat` in a loop creates a new array by copying all previous data,
so the loop as a whole is O(n²) in both time and memory. For 1000 files this
means ~500,000 unnecessary copies. Use a list accumulator and a single
`xr.concat` after the loop.

### Correct pattern

```python
arrays = [xr.open_dataset(f)["var"] for f in files]
result = xr.concat(arrays, dim="time")

# Or with open_mfdataset:
ds = xr.open_mfdataset(files, chunks="auto")
```

### References

- [xarray.concat docs](https://docs.xarray.dev/en/stable/generated/xarray.concat.html)

---

## XR008

**`open_mfdataset` without `parallel=True`**
Default severity: **Warning**

### What is flagged

```python
import xarray as xr

ds = xr.open_mfdataset("era5_*.nc", chunks="auto")      # ← XR008
ds = xr.open_mfdataset(files, chunks={"time": 24})      # ← XR008
```

### Why is this slow on HPC?

`open_mfdataset` opens each file serially by default — even when `chunks=` is
supplied, the file-open phase itself is single-threaded. On large ensembles
(hundreds of CMIP6 files, hourly ERA5 data, etc.) this can take 5–10 minutes.
Passing `parallel=True` uses `dask.delayed` to open files concurrently,
typically reducing the file-open phase to seconds.

### Correct pattern

```python
ds = xr.open_mfdataset("era5_*.nc", parallel=True, chunks="auto")
```

### References

- [xarray.open_mfdataset docs](https://docs.xarray.dev/en/stable/generated/xarray.open_mfdataset.html)

---

## XR009

**`apply_ufunc` with `dask="allowed"`**
Default severity: **Warning**

### What is flagged

```python
result = xr.apply_ufunc(my_func, ds["u10"], dask="allowed")   # ← XR009
```

### Why is this a problem?

`dask="allowed"` silently falls back to calling the function directly on the
underlying NumPy array when the input is dask-backed. This collapses the lazy
graph, forces an immediate full compute, and runs the function in serial NumPy
mode — defeating the purpose of using Dask. The `dask="parallelized"` mode
keeps the function in the dask task graph and executes it chunked in parallel.

### Correct pattern

```python
result = xr.apply_ufunc(
    my_func, ds["u10"],
    dask="parallelized",
    output_dtypes=[ds["u10"].dtype],
)
```

### References

- [xarray.apply_ufunc docs](https://docs.xarray.dev/en/stable/generated/xarray.apply_ufunc.html)

---

## XR010

**`xr.merge` inside a for loop**
Default severity: **Warning**

### What is flagged

```python
merged = xr.Dataset()
for f in files:
    merged = xr.merge([merged, xr.open_dataset(f)])   # ← XR010
```

### Why is this slow on HPC?

Each call to `xr.merge` must align coordinates across all datasets seen so
far, including broadcasting shared dimensions and checking for conflicts. In a
loop this work is done O(n) times for an ever-growing accumulator — O(n²)
overall. Collecting all datasets first and merging once avoids the repeated
alignment cost.

### Correct pattern

```python
datasets = [xr.open_dataset(f) for f in files]
merged = xr.merge(datasets)
```

### References

- [xarray.merge docs](https://docs.xarray.dev/en/stable/generated/xarray.merge.html)

---

## XR011

**`to_netcdf()` without `encoding=`**
Default severity: **Hint**

### What is flagged

```python
ds.to_netcdf("output.nc")                           # ← XR011
ds.to_netcdf("output.nc", mode="w")                 # ← XR011
```

### Why does this matter?

Without `encoding=`, variables are written at their in-memory dtype (usually
`float64`) with no compression. For a typical atmospheric variable over a
global 0.25° grid:

| Encoding | File size |
|----------|-----------|
| float64, no compression | ~8 GB |
| float32, no compression | ~4 GB |
| float32, zlib=True, complevel=4 | ~0.8–1.5 GB |
| int16 + scale/offset, zlib | ~0.4–0.8 GB |

### Correct pattern

```python
encoding = {
    "u10": {"dtype": "float32", "zlib": True, "complevel": 4},
    "v10": {"dtype": "float32", "zlib": True, "complevel": 4},
}
ds.to_netcdf("output.nc", encoding=encoding)
```

### References

- [xarray I/O — writing encoded data](https://docs.xarray.dev/en/stable/user-guide/io.html#writing-encoded-data)

---

## XR012

**A literal chunk length of 1 in `chunks=` or `.chunk()`**
Default severity: **Warning** · *Added in v1.2*

### What is flagged

```python
ds = xr.open_dataset("era5.nc", chunks={"time": 1})   # ← XR012
ds = ds.chunk(time=1)                                 # ← XR012 (method form)
ds = ds.chunk({"time": 1})                            # ← XR012 (dict form)
ds = xr.open_dataset("era5.nc", chunks=(2, 4, 4))     # ← XR012 (32 elements)
```

### Why is this slow on HPC?

Array *shapes* need a runtime, so xray says nothing about whether a chunking is
well proportioned. Chunk *arguments* are a different matter: they are literals
sitting in the source, and a chunk length of 1 is recognisable from the literal
alone as a mistake.

A chunk of 1 along a dimension means **one dask task per index along that
axis**. On a 40-year hourly dataset that is ~350,000 tasks, each carrying
roughly a millisecond of scheduler overhead — so five minutes of pure
bookkeeping before any arithmetic happens.

On a parallel filesystem it is worse than that. Each task issues its own read,
so each one is a separate metadata round-trip to the Lustre MDS. The MDS is a
shared, single-point resource: a job doing this does not only run slowly
itself, it slows down `ls` for everyone else on the filesystem. This is the
single most common way a well-meaning dask job becomes a site incident.

### What is *not* flagged

```python
ds = ds.chunk({"time": 24})        # a partial dict — other dims stay whole
ds = xr.open_dataset(p, chunks="auto")
ds = ds.chunk({"time": -1})        # -1 means "one chunk here" — deliberate
ds = ds.chunk({"time": step})      # not a literal; xray cannot read it
```

The trivially-small check — a product under 64 elements — applies only to
**positional** specs, a tuple or list, which must cover every dimension. A dict
names the dimensions it constrains and leaves the rest at full extent, so
`chunks={"time": 24}` is a chunk of 24 × 181 × 360 elements, not 24, and
reading its product would be meaningless.

`-1` is xarray and dask's "one chunk along this axis". It parses as a unary
operator rather than an integer literal, and it is a deliberate instruction
rather than an accidental singleton, so it is never reported.

### Correct pattern

```python
ds = xr.open_dataset("era5.nc", chunks={"time": 24 * 30})   # ~1 chunk/month
ds = xr.open_dataset("era5.nc", chunks="auto")              # let dask size it
```

Dask's guidance is at least ~100 MB per chunk — around 13 million float64
elements. Match the chunking to the **file's** on-disk layout where you can: a
chunk that spans exactly one NetCDF/Zarr chunk avoids read amplification
entirely.

### When a chunk of 1 is right

Some `map_blocks` and per-timestep workflows genuinely want one task per step.
Say so on the line:

```python
ds = ds.chunk({"time": 1})   # xray: disable=XR012 — per-timestep map_blocks
```

### References

- [xarray — chunking and performance](https://docs.xarray.dev/en/stable/user-guide/dask.html#chunking-and-performance)
- [dask — choosing good chunk sizes](https://blog.dask.org/2021/11/02/choosing-dask-chunk-sizes)
- [DK010](Dask-Rules#dk010) — the same analysis applied to `.rechunk()`
