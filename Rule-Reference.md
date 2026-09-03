# Rule Reference

xray has 47 rules across six library domains plus the HPC job-script domain,
and one cross-domain check. Each rule has a stable ID, a default severity, and
a link to a detailed explanation page.

The **Fix** column marks rules `xray fix` can rewrite mechanically.

Rules can be disabled globally (`--disable XR001`), per-line
(`# xray: disable=XR001`), per-file (`# xray: disable-file=XR001`) or per-path
(`[per_file_ignores]`) — see [Suppressions](Suppressions).

This table is generated from `xray rules --format json`, which is the source of
truth. If your installed version disagrees, trust the binary:

```bash
xray rules              # the same table, for your version
xray explain XR012      # rationale, examples and docs for one rule
```

---

## xarray Rules

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [XR001](xarray-Rules#xr001) | `open_dataset` / `open_mfdataset` without `chunks=` | Warning | ✓ | [→](xarray-Rules#xr001) |
| [XR002](xarray-Rules#xr002) | `.values` on a DataArray materialises the full array | Warning |  | [→](xarray-Rules#xr002) |
| [XR003](xarray-Rules#xr003) | `for` loop iterating over a dimension attribute | Hint |  | [→](xarray-Rules#xr003) |
| [XR004](xarray-Rules#xr004) | `.sel()` called with a float literal | Warning |  | [→](xarray-Rules#xr004) |
| [XR005](xarray-Rules#xr005) | `.compute()` called inside a `for` loop | Error |  | [→](xarray-Rules#xr005) |
| [XR006](xarray-Rules#xr006) | `.to_array()` / `.to_dataarray()` without `dim=` | Warning |  | [→](xarray-Rules#xr006) |
| [XR007](xarray-Rules#xr007) | `xr.concat` inside a `for` loop | Error |  | [→](xarray-Rules#xr007) |
| [XR008](xarray-Rules#xr008) | `open_mfdataset` without `parallel=True` | Warning | ✓ | [→](xarray-Rules#xr008) |
| [XR009](xarray-Rules#xr009) | `apply_ufunc` with `dask="allowed"` | Warning | ✓ | [→](xarray-Rules#xr009) |
| [XR010](xarray-Rules#xr010) | `xr.merge` inside a `for` loop | Warning |  | [→](xarray-Rules#xr010) |
| [XR011](xarray-Rules#xr011) | `to_netcdf()` without `encoding=` | Hint |  | [→](xarray-Rules#xr011) |
| [XR012](xarray-Rules#xr012) | Literal chunk size of 1 in `chunks=` / `.chunk()` | Warning |  | [→](xarray-Rules#xr012) |

## Dask Rules

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [DK001](Dask-Rules#dk001) | `.compute()` inside a `for` loop | Error |  | [→](Dask-Rules#dk001) |
| [DK002](Dask-Rules#dk002) | `dask.compute()` inside a `for` loop | Error |  | [→](Dask-Rules#dk002) |
| [DK003](Dask-Rules#dk003) | Excessive `.compute()` calls — consider `.persist()` | Warning |  | [→](Dask-Rules#dk003) |
| [DK004](Dask-Rules#dk004) | Immediate `.compute()` on a just-constructed dask object | Hint |  | [→](Dask-Rules#dk004) |
| [DK005](Dask-Rules#dk005) | `.persist()` result not assigned | Warning |  | [→](Dask-Rules#dk005) |
| [DK006](Dask-Rules#dk006) | `.persist().compute()` chain | Warning |  | [→](Dask-Rules#dk006) |
| [DK007](Dask-Rules#dk007) | `da.from_array()` without `chunks=` | Warning | ✓ | [→](Dask-Rules#dk007) |
| [DK008](Dask-Rules#dk008) | `.rechunk()` inside a `for` loop | Warning |  | [→](Dask-Rules#dk008) |
| [DK009](Dask-Rules#dk009) | `da.concatenate()` inside a `for` loop | Error |  | [→](Dask-Rules#dk009) |
| [DK010](Dask-Rules#dk010) | `.rechunk()` to a chunk of 1 or a trivially small chunk | Warning |  | [→](Dask-Rules#dk010) |

## NumPy / Pandas Rules

NP001, NP005 and NP007 are pandas rules carrying numpy IDs, for historical
reasons — they predate the [PD domain](Pandas-Rules) and renaming them would
break every existing suppression comment.

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [NP001](NumPy-Pandas-Rules#np001) | `DataFrame.iterrows()` — row-by-row Python iteration | Warning |  | [→](NumPy-Pandas-Rules#np001) |
| [NP002](NumPy-Pandas-Rules#np002) | `pd.concat` / `np.concatenate` inside a loop | Error |  | [→](NumPy-Pandas-Rules#np002) |
| [NP003](NumPy-Pandas-Rules#np003) | `np.zeros` / `ones` / `empty` / `full` without `dtype=` | Hint |  | [→](NumPy-Pandas-Rules#np003) |
| [NP004](NumPy-Pandas-Rules#np004) | `math.*` scalar function on array data | Warning | ✓ | [→](NumPy-Pandas-Rules#np004) |
| [NP005](NumPy-Pandas-Rules#np005) | Chained indexing `df[col][row]` returns a copy | Warning |  | [→](NumPy-Pandas-Rules#np005) |
| [NP006](NumPy-Pandas-Rules#np006) | `np.matrix` usage (deprecated since NumPy 1.16) | Warning | ✓ | [→](NumPy-Pandas-Rules#np006) |
| [NP007](NumPy-Pandas-Rules#np007) | `.applymap()` deprecated, or `.apply(lambda)` in a loop | Warning | ✓ | [→](NumPy-Pandas-Rules#np007) |

## Pandas Rules

*Added in v1.2.* Gated on `import pandas`. PD001 and PD003 deliberately
re-cover NP001 and NP005 on a narrower, worse case; when both match one
position, only the specific finding is reported.

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [PD001](Pandas-Rules#pd001) | `iterrows()` inside an enclosing loop | Error |  | [→](Pandas-Rules#pd001) |
| [PD002](Pandas-Rules#pd002) | `DataFrame.append()` — removed in pandas 2.0 | Error |  | [→](Pandas-Rules#pd002) |
| [PD003](Pandas-Rules#pd003) | Chained assignment `df[...][...] = ...` | Error |  | [→](Pandas-Rules#pd003) |
| [PD004](Pandas-Rules#pd004) | `read_csv()` without `dtype=` | Hint |  | [→](Pandas-Rules#pd004) |
| [PD005](Pandas-Rules#pd005) | `.to_csv()` without `index=False` | Hint |  | [→](Pandas-Rules#pd005) |

## SciPy Rules

*Added in v1.2.* Gated on `import scipy`.

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [SP001](SciPy-Rules#sp001) | `scipy.integrate.quad()` inside a loop | Warning |  | [→](SciPy-Rules#sp001) |
| [SP002](SciPy-Rules#sp002) | `scipy.linalg.inv()` — explicit matrix inversion | Warning |  | [→](SciPy-Rules#sp002) |

## Scientific I/O Rules

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [IO001](IO-Rules#io001) | `np.save()` — uncompressed and unchunked | Hint |  | [→](IO-Rules#io001) |
| [IO002](IO-Rules#io002) | `netCDF4.Dataset` opened directly instead of via xarray | Hint |  | [→](IO-Rules#io002) |
| [IO003](IO-Rules#io003) | `zarr.open` without `chunks=` | Warning |  | [→](IO-Rules#io003) |
| [IO004](IO-Rules#io004) | netCDF4 variable subscripted inside a loop | Warning |  | [→](IO-Rules#io004) |
| [IO005](IO-Rules#io005) | `h5py.File` opened without `swmr=True` | Hint |  | [→](IO-Rules#io005) |
| [IO006](IO-Rules#io006) | `xr.open_dataset(engine="scipy")` loads eagerly | Warning |  | [→](IO-Rules#io006) |

## HPC Job Script Rules

*Added in v1.2.* **Opt-in** — these run only when a submission script is
supplied with `--job <script>` or `[job].script` in `xray.toml`. They compare
the requested allocation against what the Python actually does. See
[Job Rules](Job-Rules) for what is read out of `#SBATCH` / `#PBS` directives,
and what deliberately is not.

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [JOB001](Job-Rules#job001) | Allocated cores do not match the cluster built | Warning |  | [→](Job-Rules#job001) |
| [JOB002](Job-Rules#job002) | Multi-core request with no thread-count control | Warning |  | [→](Job-Rules#job002) |
| [JOB003](Job-Rules#job003) | Memory request paired with an unchunked read | Error |  | [→](Job-Rules#job003) |
| [JOB004](Job-Rules#job004) | GPU requested but no GPU library imported | Warning |  | [→](Job-Rules#job004) |
| [JOB005](Job-Rules#job005) | `n_jobs=-1` / unbounded pool on a partial node | Warning |  | [→](Job-Rules#job005) |

## Cross-domain

| ID | Title | Severity | Fix | Details |
|----|-------|----------|-----|---------|
| [XR000](Suppressions#xr000) | A `# xray: disable=` comment that suppressed nothing | Hint |  | [→](Suppressions#xr000) |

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

Severity controls reporting, not exit status. `--fail-on` decides what makes
xray exit non-zero, and defaults to `error` — so a run with only warnings
exits 0 unless you ask otherwise.

---

## Rule Domains and Import Gating

A domain only runs if the file imports its library, detected from **top-level**
`import` statements:

| Domain | Runs when the file imports |
|--------|----------------------------|
| XR | `xarray` |
| DK | `dask` |
| NP | `numpy` or `pandas` |
| PD | `pandas` |
| SP | `scipy` |
| IO | `netCDF4`, `zarr`, `numpy`, `h5py` or `xarray` |
| JOB | *(not import-gated — requires `--job` or `[job].script)`* |

An `import xarray` inside a function body is invisible to the gate, which is
the most common reason a file reports nothing unexpectedly. `xray doctor <file>`
prints the resolved import context and which domains it gates.
