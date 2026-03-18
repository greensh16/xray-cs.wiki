# Rule Reference

xray has 32 rules across four domains. Each rule has a unique ID, a default
severity, and a link to a detailed explanation page.

Rules can be disabled globally (`--disable XR001`) or per-line
(`# xray: disable=XR001`) or per-file (`# xray: disable-file=XR001`).

---

## xarray Rules

| ID | Title | Severity | Details |
|----|-------|----------|---------|
| [XR001](xarray-Rules#xr001) | `open_dataset` / `open_mfdataset` without `chunks=` | Warning | [→](xarray-Rules#xr001) |
| [XR002](xarray-Rules#xr002) | `.values` on a DataArray materialises the full array | Warning | [→](xarray-Rules#xr002) |
| [XR003](xarray-Rules#xr003) | `for` loop iterating over a dimension attribute | Hint | [→](xarray-Rules#xr003) |
| [XR004](xarray-Rules#xr004) | `.sel()` called with a float literal | Warning | [→](xarray-Rules#xr004) |
| [XR005](xarray-Rules#xr005) | `.compute()` called inside a `for` loop | Error | [→](xarray-Rules#xr005) |
| [XR006](xarray-Rules#xr006) | `.to_array()` / `.to_dataarray()` without `dim=` | Warning | [→](xarray-Rules#xr006) |
| [XR007](xarray-Rules#xr007) | `xr.concat` inside a `for` loop | Error | [→](xarray-Rules#xr007) |
| [XR008](xarray-Rules#xr008) | `open_mfdataset` without `parallel=True` | Warning | [→](xarray-Rules#xr008) |
| [XR009](xarray-Rules#xr009) | `apply_ufunc` with `dask="allowed"` | Warning | [→](xarray-Rules#xr009) |
| [XR010](xarray-Rules#xr010) | `xr.merge` inside a `for` loop | Warning | [→](xarray-Rules#xr010) |
| [XR011](xarray-Rules#xr011) | `to_netcdf()` without `encoding=` | Hint | [→](xarray-Rules#xr011) |

## Dask Rules

| ID | Title | Severity | Details |
|----|-------|----------|---------|
| [DK001](Dask-Rules#dk001) | `.compute()` inside a `for` loop | Error | [→](Dask-Rules#dk001) |
| [DK002](Dask-Rules#dk002) | `dask.compute()` inside a `for` loop | Error | [→](Dask-Rules#dk002) |
| [DK003](Dask-Rules#dk003) | Excessive `.compute()` calls — consider `.persist()` | Warning | [→](Dask-Rules#dk003) |
| [DK004](Dask-Rules#dk004) | Immediate `.compute()` on a just-constructed dask object | Hint | [→](Dask-Rules#dk004) |
| [DK005](Dask-Rules#dk005) | `.persist()` result not assigned | Warning | [→](Dask-Rules#dk005) |
| [DK006](Dask-Rules#dk006) | `.persist().compute()` chain | Warning | [→](Dask-Rules#dk006) |
| [DK007](Dask-Rules#dk007) | `da.from_array()` without `chunks=` | Warning | [→](Dask-Rules#dk007) |
| [DK008](Dask-Rules#dk008) | `.rechunk()` inside a `for` loop | Warning | [→](Dask-Rules#dk008) |
| [DK009](Dask-Rules#dk009) | `da.concatenate()` inside a `for` loop | Error | [→](Dask-Rules#dk009) |

## NumPy / Pandas Rules

| ID | Title | Severity | Details |
|----|-------|----------|---------|
| [NP001](NumPy-Pandas-Rules#np001) | `np.loadtxt` on large files | Warning | [→](NumPy-Pandas-Rules#np001) |
| [NP002](NumPy-Pandas-Rules#np002) | `np.append` inside a loop | Warning | [→](NumPy-Pandas-Rules#np002) |
| [NP003](NumPy-Pandas-Rules#np003) | `np.array` without `dtype=` | Hint | [→](NumPy-Pandas-Rules#np003) |
| [NP004](NumPy-Pandas-Rules#np004) | `math.*` scalar function on array data | Warning | [→](NumPy-Pandas-Rules#np004) |
| [NP005](NumPy-Pandas-Rules#np005) | `np.where` with Python callable | Warning | [→](NumPy-Pandas-Rules#np005) |
| [NP006](NumPy-Pandas-Rules#np006) | `np.matrix` usage (deprecated) | Warning | [→](NumPy-Pandas-Rules#np006) |
| [NP007](NumPy-Pandas-Rules#np007) | `DataFrame.applymap` / `Series.apply` with lambda in loop | Warning | [→](NumPy-Pandas-Rules#np007) |

## Scientific I/O Rules

| ID | Title | Severity | Details |
|----|-------|----------|---------|
| [IO001](IO-Rules#io001) | NetCDF4 opened without `mode='r'` | Hint | [→](IO-Rules#io001) |
| [IO002](IO-Rules#io002) | `xr.open_dataset` inside a loop | Warning | [→](IO-Rules#io002) |
| [IO003](IO-Rules#io003) | Zarr store opened without explicit `consolidated=` | Hint | [→](IO-Rules#io003) |
| [IO004](IO-Rules#io004) | `h5py` dataset sliced without specifying `chunks` | Warning | [→](IO-Rules#io004) |
| [IO005](IO-Rules#io005) | `h5py.File` opened without `swmr=True` in parallel context | Warning | [→](IO-Rules#io005) |
| [IO006](IO-Rules#io006) | `xr.open_dataset(engine="scipy")` on large files | Warning | [→](IO-Rules#io006) |

---

## Severity Levels

| Level | LSP Code | Meaning |
|-------|----------|---------|
| Error | 1 | Always incorrect; will likely cause a crash, wrong result, or deadlock |
| Warning | 2 | Usually wrong on HPC; the developer should review |
| Hint | 4 | Performance suggestion or style; valid in some contexts |

Severity can be overridden globally in `xray.toml`:

```toml
[severity_overrides]
IO001 = "error"   # promote to error
NP003 = "hint"    # demote to hint
```
