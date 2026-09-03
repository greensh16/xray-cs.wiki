# Scientific I/O Rules (IO001–IO006)

These rules target common mistakes when reading and writing scientific data
formats: NetCDF4, HDF5, Zarr, and related formats. On HPC file systems (Lustre,
GPFS) the stakes are higher than on workstations: incorrect access patterns can
exhaust file-system metadata servers and cause cluster-wide slowdowns.

The domain runs when a file imports any of `netCDF4`, `zarr`, `numpy`, `h5py`
or `xarray` — xarray is in the list because IO006 inspects
`xr.open_dataset(engine=...)`.

---

## IO001

**`np.save()` — uncompressed and unchunked**
Default severity: **Hint**

### What is flagged

```python
np.save("output.npy", big_array)        # ← IO001
np.savez("bundle.npz", a=x, b=y)        # ← IO001
```

### Why does this matter?

`.npy` is a raw memory dump with a small header. That makes it fast and
dependency-free, and unsuitable for the arrays HPC jobs actually produce:

- **No compression.** Model output is usually highly compressible; 5–10× is
  routine with zlib or blosc. On a shared filesystem quota, that is the whole
  story.
- **No chunking.** Reading one time slice means reading the whole file, or
  memory-mapping it and hoping the access pattern is kind.
- **No metadata.** No units, no coordinates, no provenance — the array arrives
  as a bare block of numbers.

### Correct pattern

For arrays you will read back in slices, or share:

```python
# Zarr — chunked, compressed, parallel-write friendly
import zarr
from numcodecs import Blosc
z = zarr.open("output.zarr", mode="w", shape=arr.shape,
              chunks=(24, 181, 360), dtype="f4",
              compressor=Blosc(cname="lz4", clevel=5))
z[:] = arr

# Or via xarray, keeping coordinates and units
ds.to_netcdf("output.nc", encoding={"temp": {"dtype": "float32", "zlib": True}})
```

`np.save` remains reasonable for small intermediates inside one job — suppress
the line if that is what it is.

### Configuration

```toml
[io]
flag_missing_compression = true   # covers IO001 and IO002
```

---

## IO002

**`netCDF4.Dataset` opened directly instead of via xarray**
Default severity: **Hint**

### What is flagged

```python
import netCDF4
nc = netCDF4.Dataset("era5.nc", "r")      # ← IO002
```

### Why does this matter?

The raw netCDF4 API hands you variables as bare arrays. Everything xarray does
for you is then your problem:

- **Coordinate alignment.** Combining two files means matching their axes by
  hand, and an off-by-one in a time index produces plausible, wrong numbers.
- **Scale/offset decoding.** Packed variables carry `scale_factor` and
  `add_offset`; netCDF4 applies them only if you remember to ask.
- **Lazy access.** There is no dask integration, so a slice is a read and a
  large read is an OOM.
- **Missing values.** `_FillValue` is not converted to NaN automatically.

### Correct pattern

```python
import xarray as xr
ds = xr.open_dataset("era5.nc", chunks={"time": 24})
```

Direct netCDF4 access is legitimate for writing, for compound types xarray
does not model, and for reading a file's structure without loading it. Suppress
the line when that is what you are doing:

```python
nc = netCDF4.Dataset("out.nc", "w")   # xray: disable=IO002 — writing
```

---

## IO003

**`zarr.open` without `chunks=`**
Default severity: **Warning**

### What is flagged

```python
import zarr
z = zarr.open("output.zarr", mode="w", shape=(8760, 721, 1440), dtype="f4")
# ← IO003
```

### Why does this matter?

Chunking is the entire point of Zarr. Without an explicit `chunks=`, zarr picks
a shape from a heuristic that knows nothing about your access pattern, and on a
large array it may fall back to a single chunk — at which point the store has
neither parallel reads nor useful compression, and every read pulls the whole
array.

Chunk shape also determines the number of objects on disk. On Lustre, a chunk
shape that produces millions of tiny files is its own incident — see
[XR012](xarray-Rules#xr012) for the same failure at the xarray level.

### Correct pattern

```python
from numcodecs import Blosc

z = zarr.open(
    "output.zarr",
    mode="w",
    shape=(8760, 721, 1440),
    chunks=(24, 181, 360),                       # one day × a lat/lon tile
    dtype="f4",
    compressor=Blosc(cname="lz4", clevel=5),
)
```

Aim for chunks of at least a few MB, aligned to how the data will be read: if
consumers take time series at a point, make the time dimension long in the
chunk; if they take maps, make the spatial dimensions whole.

---

## IO004

**netCDF4 variable subscripted inside a loop**
Default severity: **Warning**

### What is flagged

```python
nc = netCDF4.Dataset("barra2.nc", "r")
for i in range(12):
    monthly.append(nc.variables["temp"][i].mean())   # ← IO004
```

### Why is this slow on HPC?

Each subscript on a netCDF4 `Variable` is a **read**. It is not cached, and it
does not become lazy: twelve subscripts are twelve trips through the HDF5
layer, and on a parallel filesystem twelve separate I/O operations with their
own latency.

When the loop is over a dimension of a file that lives on Lustre, this is also
twelve metadata operations against a shared server — the same pattern that
makes [XR012](xarray-Rules#xr012) a site-wide problem, at smaller scale.

### Correct pattern

Read once, outside the loop:

```python
temp = nc.variables["temp"][:]              # one read
monthly = [temp[i].mean() for i in range(12)]
```

If the array does not fit in memory, that is the signal to use xarray with
dask rather than to read it a slice at a time:

```python
ds = xr.open_dataset("barra2.nc", chunks={"time": 1})
monthly = ds["temp"].groupby("time.month").mean().compute()
```

### References

- [netCDF4-python variable indexing](https://unidata.github.io/netcdf4-python/#indexing)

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
