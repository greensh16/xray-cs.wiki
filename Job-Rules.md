# HPC Job Script Rules (JOB001–JOB005)

*Added in v1.2.*

Every other Python linter stops at the file boundary. On HPC the resource
request is where jobs are most often wrong, and it lives in a shell script no
Python tool ever reads.

A job asking for 48 cores and building a 4-worker cluster is clean on both
sides in isolation. It is only wrong as a pair — and nothing in either file
complains, at submission or at runtime. The job runs, produces correct output,
and quietly bills you for 44 idle cores.

**These rules are opt-in.** They run only when you supply a submission script.

---

## Enabling the checks

Per run:

```bash
xray --job run.sh analysis.py
```

Or name it once, so CI picks it up without the flag:

```toml
# xray.toml
[job]
script = "submit.sh"        # a path, or a glob like "jobs/*.sh"
```

`--job` overrides `[job].script`. `XRAY_JOB=submit.sh` works too.

When the glob matches several scripts, the first in **sorted** order is used —
a glob's iteration order is unspecified, and a lint run that picked a different
script on each machine would be worse than picking none.

---

## What is parsed

`#SBATCH` and `#PBS` directives, read as text:

| Read | Slurm | PBS |
|------|-------|-----|
| Cores | `--cpus-per-task=N`, `-c N` | `-l ncpus=N` |
| Memory | `--mem=190GB`, `--mem-per-cpu=4G` | `-l mem=190GB` |
| GPU | `--gres=gpu:...`, `--gpus=N`, `-p gpu*` | `-l ngpus=N`, `-q gpu*` |
| Whole node | `--exclusive` | — |

Both option spellings work (`--mem=190GB` and `--mem 190GB`). Memory suffixes
`K`/`M`/`G`/`T` and their `KB`/`MB`/`GB`/`TB` forms are understood; a bare
number is megabytes, matching Slurm's documented default. `--mem-per-cpu` is
multiplied out once the core count is known.

Also read: `OMP_NUM_THREADS`, `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS`,
`NUMEXPR_NUM_THREADS`, `VECLIB_MAXIMUM_THREADS` and `BLIS_NUM_THREADS`, in the
`export VAR=n`, bare `VAR=n` and `setenv VAR n` spellings. A commented-out
export sets nothing.

## What is *not* parsed

The shell is **never executed**. No variable is expanded, no `source` is
followed, no heredoc is entered. This keeps job-script reading inside xray's
purely-syntactic remit — scheduler directives are line-oriented comments with a
fixed option grammar, which is all these rules need.

The consequence is the domain's central invariant:

> **A directive xray cannot read produces no finding.**

`#SBATCH --cpus-per-task=$NCPUS` yields no core count, so JOB001 stays silent
rather than guessing. Being wrong about somebody's allocation is far more
expensive than saying nothing. The same applies on the Python side: a computed
`n_workers=int(os.environ["N"])` is not a literal, so it is not checked.

A script with no `#SBATCH` or `#PBS` line at all carries no resource request;
xray warns that it found none and the JOB rules stay quiet.

---

## JOB001

**Allocated cores do not match the cluster the script builds**
Default severity: **Warning**

### What is flagged

```bash
#SBATCH --cpus-per-task=48
```
```python
cluster = LocalCluster(n_workers=4)     # ← JOB001: 44 of 48 cores idle
```

### Why does this matter?

The scheduler gives the job the cores its directives asked for. Dask uses the
cores the Python asked for. Nothing checks that these are the same number.

The failure is invisible: the job completes, the results are correct, and the
only symptom is a wall time several times longer than it should be — on an
allocation billed in full for the whole duration.

xray compares `n_workers × threads_per_worker` against the requested core
count, treating an unset `threads_per_worker` as dask's default of 1. It
reports both directions — an under-subscribed allocation and an
over-subscribed one.

Recognised cluster constructors: `LocalCluster`, `Client`,
`LocalCUDACluster`, `SLURMCluster`, `PBSCluster`.

### Correct pattern

Read the allocation rather than hard-coding a number that will drift from the
directive the first time either file is edited:

```python
import os
n = int(os.environ["SLURM_CPUS_PER_TASK"])       # PBS: os.environ["NCPUS"]
cluster = LocalCluster(n_workers=n, threads_per_worker=1)
```

---

## JOB002

**A multi-core request with no thread-count control**
Default severity: **Warning**

### What is flagged

```bash
#SBATCH --cpus-per-task=48
# nothing pins the BLAS pool
```
```python
cluster = LocalCluster(n_workers=48)    # ← JOB002
```

### Why does this matter?

NumPy's BLAS backend (OpenBLAS, MKL) defaults to one thread per core it can
see — and on a shared node it sees **the whole node**, not your allocation.
Every dask worker then starts its own BLAS pool, so 48 workers on a 48-core
node can each request 48 threads.

The result is thousands of runnable threads thrashing the kernel scheduler,
and the classic HPC surprise: **the parallel job runs slower than the serial
one**, sometimes by an order of magnitude. Nothing crashes and nothing warns.

Either lever silences the rule, because either one fixes it — a thread cap
exported in the job script, or `threads_per_worker=` in the Python. xray does
not audit the number, only that a decision was made.

### Correct pattern

```bash
#SBATCH --cpus-per-task=48
export OMP_NUM_THREADS=1
export MKL_NUM_THREADS=1
```
```python
cluster = LocalCluster(n_workers=48, threads_per_worker=1)
```

Pinning BLAS to one thread and letting dask own the parallelism is the usual
right answer for array workloads. If your hot path is a large dense `matmul`,
invert it: few workers, several BLAS threads each.

---

## JOB003

**A memory request paired with an unchunked read**
Default severity: **Error**

### What is flagged

```bash
#SBATCH --mem=190GB
```
```python
ds = xr.open_mfdataset("era5_*.nc")     # ← JOB003
```

### Why does this matter?

[XR001](xarray-Rules#xr001) already says an unchunked `open_dataset` loads
eagerly. This says something sharper: the job has a **hard memory ceiling**,
written down two files away, and an eager read either fits under it or the
scheduler kills the job.

There is no graceful degradation — no swapping, no slow-but-correct path. And
the failure arrives *after* the queue wait, which on a busy machine is the
expensive part.

Reported as an **error** because it is the one JOB rule whose outcome is a dead
job rather than a wasted allocation.

### Correct pattern

```python
ds = xr.open_mfdataset("era5_*.nc", chunks={"time": 24})
```

Chunk sizes worth a second look — see [XR012](xarray-Rules#xr012) for the
chunk shapes that are worse than no chunking at all.

---

## JOB004

**A GPU requested by a run that imports no GPU library**
Default severity: **Warning**

### What is flagged

```bash
#SBATCH --gres=gpu:v100:2     # ← JOB004 is reported here
```
```python
import numpy as np            # nothing that can reach the device
```

### Why does this matter?

A GPU node costs several times a CPU node per hour and is usually the scarcest
queue on the machine. A job that requests one and never imports a library able
to use it burns that budget and holds the device away from whoever needed it.

Neither half of the job is wrong on its own, so neither half complains. The
directive is valid; the Python is valid. Only the pair is a mistake — usually
a copy-pasted submission template that outlived the code it was written for.

### Two things make this rule unusual

**It is evaluated across the whole run, not per file.** The question is whether
*anything* the job launches touches the GPU, which no single file can answer —
a package where `model.py` imports torch and `utils.py` does not is using its
GPU perfectly well. xray reports at most one JOB004 per run.

**It is reported against the job script, not the Python.** There is no line of
Python to point at, and the actionable edit is the directive.

### Scope

The GPU-library list is deliberately generous: `cupy`, `cupyx`, `torch`,
`tensorflow`, `jax`, `cudf`, `cuml`, `cugraph`, `cusignal`, `cuspatial`,
`pycuda`, `cuda`, `pyopencl`, `dask_cuda`, `rmm`. torch and tensorflow have
CPU-only builds, but a script importing one and requesting a GPU is not the
mistake this rule is looking for.

`numba` is deliberately **absent**: the overwhelming majority of numba use is
`@njit` on the CPU, so counting it as GPU intent would silence the rule on
exactly the jobs it exists to catch.

### Correct pattern

Drop the request and submit to a CPU queue:

```bash
#SBATCH --cpus-per-task=12
```

…or port the hot path, if the GPU was the point:

```python
import cupy as cp
```

---

## JOB005

**`n_jobs=-1` or an unbounded pool under a partial-node allocation**
Default severity: **Warning**

### What is flagged

```bash
#SBATCH --cpus-per-task=4
```
```python
Parallel(n_jobs=-1)(delayed(work)(x) for x in items)   # ← JOB005
p = Pool()                                             # ← JOB005
```

### Why does this matter?

`n_jobs=-1` means "every core", and `Pool()` with no argument means the same.
Both read the **machine's** core count, not the job's allocation: cgroups
constrain the CPU *time* those processes receive but do not change what
`os.cpu_count()` reports.

On a shared node a 4-core job therefore spawns 48 workers. That oversubscribes
your own allocation — 48 processes time-slicing 4 cores' worth of quota, with
12× the memory footprint you budgeted — and degrades every other job on the
node.

Recognised: `n_jobs=-1` and `max_workers=-1` (joblib, scikit-learn), and
`Pool()` / `ProcessPoolExecutor()` / `ThreadPoolExecutor()` called with no
arguments at all.

### What is *not* flagged

With `--exclusive` the job owns the machine, and taking every core on it is
exactly right — the rule stays quiet.

A chosen worker count is a decision, and xray does not audit the number:

```python
Parallel(n_jobs=4)(...)     # fine
p = Pool(4)                 # fine
```

### Correct pattern

```python
import os
n = int(os.environ.get("SLURM_CPUS_PER_TASK", 1))   # PBS: "NCPUS"
Parallel(n_jobs=n)(delayed(work)(x) for x in items)
```

---

## Worked example

A submission script and the Python it launches, with every JOB rule firing:

```bash
#!/bin/bash
#SBATCH --job-name=era5
#SBATCH --cpus-per-task=48        # JOB001, JOB002, JOB005 measure against this
#SBATCH --mem=190GB               # JOB003 measures against this
#SBATCH --gres=gpu:v100:2         # JOB004 reports here
#SBATCH --time=04:00:00

module load python3/3.11
python3 analysis.py
```

```python
import xarray as xr
from dask.distributed import LocalCluster
from joblib import Parallel, delayed

cluster = LocalCluster(n_workers=4)          # JOB001 + JOB002
ds = xr.open_mfdataset("era5_*.nc")          # JOB003
Parallel(n_jobs=-1)(delayed(f)(i) for i in r)  # JOB005
```

```console
$ xray --job run.sh analysis.py
[JOB001] Warning: `LocalCluster` builds 4 workers × 1 thread while run.sh asks
         for 48 cores — leaves 44 of 48 allocated cores idle for the job's
         full wall time
[JOB002] Warning: run.sh asks for 48 cores and nothing caps the BLAS thread
         pool — neither `OMP_NUM_THREADS` in the job script nor
         `threads_per_worker=` here …
[JOB003] Error:   `open_mfdataset()` without `chunks=` loads eagerly, and
         run.sh caps this job at 190 GB — the read either fits or the job is
         killed, with nothing in between
[JOB005] Warning: `n_jobs=-1` sizes itself from the machine's core count, not
         the job's — run.sh allocates 48 cores on a shared node …
[JOB004] Warning: `#SBATCH --gres=gpu:v100:2` requests a GPU, but the Python
         it launches imports no GPU library …
```

---

## Suppressing

The JOB rules follow the usual mechanisms — see [Suppressions](Suppressions):

```python
ds = xr.open_mfdataset("era5_*.nc")   # xray: disable=JOB003
```

```toml
disable = ["JOB004"]                  # e.g. a queue that always bundles a GPU
```

JOB004 is reported against the job script rather than the Python, so an inline
comment in the `.py` cannot silence it — use the config `disable` list.

---

## See also

- [Rule Reference](Rule-Reference) — every rule, with severities
- [Configuration](Configuration) — the `[job]` section
- [HPC Deployment Cookbook](HPC-Deployment-Cookbook) — wiring xray into PBS/Slurm workflows
- [xarray Rules](xarray-Rules) — XR001 and XR012, which JOB003 builds on
