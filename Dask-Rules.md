# Dask Rules (DK001–DK006)

These rules target misuse of [Dask](https://docs.dask.org/) in HPC workflows.
Dask's task-graph model means that calling `.compute()` at the wrong point
serialises work that could be parallelised, or triggers duplicate computation.

---

## DK001

**`.compute()` inside a loop**
Default severity: **Warning**

### What is flagged

```python
for chunk in chunks:
    result = dask_array[chunk].compute()   # ← DK001
    process(result)
```

### Why is this slow on HPC?

Each `.compute()` inside a loop submits an independent task graph to the
scheduler, paying the scheduler round-trip overhead on every iteration.
On a distributed cluster this can mean hundreds of milliseconds per iteration.
Collect all the lazy results first, then compute them together so the scheduler
can optimise across the whole batch.

### Correct pattern

```python
lazy_results = [dask_array[chunk] for chunk in chunks]
results = dask.compute(*lazy_results)

# Or with a single concatenated compute:
combined = da.stack([dask_array[c] for c in chunks])
result = combined.compute()
```

---

## DK002

**Calling `len()` on a Dask array**
Default severity: **Warning**

### What is flagged

```python
import dask.array as da

arr = da.from_array(data, chunks=100)
n = len(arr)                # ← DK002 — triggers compute
```

### Why is this slow on HPC?

`len()` on a Dask array calls `__len__`, which forces the array to be computed
in order to determine its length. For most Dask arrays the length is already
known from the chunk metadata — access `arr.shape[0]` instead, which reads the
precomputed shape without any I/O.

### Correct pattern

```python
n = arr.shape[0]       # free — reads from chunk metadata
n = arr.npartitions    # for Dask DataFrames
```

### References

- [Dask array best practices](https://docs.dask.org/en/stable/array-best-practices.html)

---

## DK003

**`if dask_array:` boolean coercion**
Default severity: **Error**

### What is flagged

```python
arr = da.from_array(data, chunks=10)
if arr:                   # ← DK003 — raises ValueError at runtime
    process(arr)

while not arr:            # ← DK003
    pass
```

### Why is this an error?

Converting a Dask array to a Python bool requires knowing whether all elements
are truthy, which requires computing the entire array. Dask deliberately raises
`ValueError: The truth value of a Dask array is ambiguous` rather than silently
triggering a compute. This is the only rule at Error severity because the
runtime exception is guaranteed, not merely likely.

### Correct pattern

```python
# Check size without computing
if arr.size > 0:
    process(arr)

# Check all-true without computing
if (arr > 0).all().compute():
    process(arr)
```

---

## DK004

**`dask.compute()` called with a single argument**
Default severity: **Hint**

### What is flagged

```python
result = dask.compute(my_array)    # ← DK004 — single arg
```

### Why does this matter?

`dask.compute(*args)` is most powerful when called with multiple graphs at
once — the scheduler can share intermediates across all of them. Calling it
with a single argument is equivalent to `.compute()` on the object directly,
but with more overhead. This is a hint (not a warning) because it is not
always wrong — sometimes clarity outweighs micro-optimisation.

### Correct pattern

```python
# Better — one scheduler call for all three
a, b, c = dask.compute(lazy_a, lazy_b, lazy_c)

# Equivalent to DK004 pattern but more idiomatic
result = my_array.compute()
```

---

## DK005

**`.persist()` result is never reused**
Default severity: **Warning**

### What is flagged

```python
arr.persist()              # ← DK005 — return value discarded
```

### Why is this a problem?

`persist()` submits the task graph to the cluster and returns a new Dask
collection backed by futures that are already running. If you discard the
return value, the in-memory data can be garbage-collected before you use it,
and any subsequent access on the original `arr` will recompute the graph from
scratch — paying the cost twice.

### Correct pattern

```python
arr_in_memory = arr.persist()    # keep the reference
process(arr_in_memory)           # uses the persisted data
del arr_in_memory                # explicitly release when done
```

---

## DK006

**`.compute()` and `.persist()` mixed on the same graph**
Default severity: **Warning**

### What is flagged

```python
arr_p = arr.persist()      # graph is now running on the cluster
arr_p.compute()            # ← DK006 — computes the same graph again
```

### Why is this a problem?

After `.persist()`, the graph is already executing. Calling `.compute()` on
the same graph submits a second, independent execution. The data is computed
twice: once by `persist()` (kept in distributed memory) and once by
`compute()` (pulled to the client). This doubles resource usage for no benefit.

### Correct pattern

```python
# Persist once, use the result
arr_in_memory = arr.persist()
result = arr_in_memory.compute()   # transfers the already-computed result

# Or just compute without persisting if you only need it once
result = arr.compute()
```

---

## DK007

**`da.from_array()` without `chunks=`**
Default severity: **Warning**

### What is flagged

```python
import dask.array as da

arr = da.from_array(np.random.rand(50_000, 50_000))   # ← DK007
```

### Why is this a problem?

Without `chunks=`, Dask places the entire array into a single partition. A
single-chunk array has a task graph with no parallelism — every downstream
operation runs in one thread, and the array must fit entirely in one worker's
memory. The purpose of using Dask is defeated.

### Correct pattern

```python
arr = da.from_array(np.random.rand(50_000, 50_000), chunks=(5_000, 5_000))
# — or —
arr = da.from_array(data, chunks="auto")
```

### References

- [Dask array creation](https://docs.dask.org/en/stable/array-creation.html)

---

## DK008

**`.rechunk()` inside a for loop**
Default severity: **Warning**

### What is flagged

```python
for step in range(100):
    data = data.rechunk({0: 200})   # ← DK008
    data = process(data)
```

### Why is this slow on HPC?

`.rechunk()` rebuilds the task graph to rearrange data across partitions. Each
call in a loop pays this full re-partition cost on the accumulated data — O(n)
rechunks for n iterations, each operating on a progressively larger array.
Determine the target chunk layout once before the loop.

### Correct pattern

```python
data = data.rechunk({0: 200})   # rechunk once
for step in range(100):
    data = process(data)
```

### References

- [Dask array best practices — rechunking](https://docs.dask.org/en/stable/array-best-practices.html#rechunking)

---

## DK009

**`da.concatenate()` inside a for loop**
Default severity: **Error**

### What is flagged

```python
acc = da.zeros((0,), chunks=100)
for i in range(100):
    acc = da.concatenate([acc, chunk[i]])   # ← DK009
```

### Why is this slow on HPC?

Identical to the `xr.concat` / `np.concatenate` anti-pattern (XR007, NP002):
each concatenation copies all previously accumulated data, making the loop
O(n²) in both time and memory. For 100 chunks of 1 MB each the loop produces
~5 GB of intermediate data; collecting and concatenating once produces ~100 MB.

### Correct pattern

```python
chunks = [chunk[i] for i in range(100)]
acc = da.concatenate(chunks)   # single O(n) pass
```

### References

- [dask.array.concatenate docs](https://docs.dask.org/en/stable/array-api.html#dask.array.concatenate)

---

## DK010

**`.rechunk()` to a chunk of 1, or a trivially small chunk**
Default severity: **Warning** · *Added in v1.2*

### What is flagged

```python
arr = arr.rechunk((1, 1000))    # ← DK010
arr = arr.rechunk(1)            # ← DK010 — every dimension
arr = arr.rechunk(chunks=1)     # ← DK010 — keyword form
arr = arr.rechunk((2, 4))       # ← DK010 — 8 elements per chunk
```

### Why is this slow on HPC?

The same literal-only analysis as [XR012](xarray-Rules#xr012), applied to the
one dask call whose entire purpose is choosing a chunk shape.

`rechunk()` is not free: it is a **full shuffle**, moving every block across
the graph, and on a distributed cluster that means every block across the
network. Paying that to arrive at chunks of one element is the worst of both
worlds — the shuffle cost up front, and a task-per-element graph to execute
afterwards.

### What is *not* flagged

```python
arr = arr.rechunk("auto")
arr = arr.rechunk((-1, 500))    # -1 means "one chunk on this axis"
arr = arr.rechunk(target)       # not a literal
arr = arr.rechunk((1000, 1000))
```

### Relationship to DK008

[DK008](#dk008) is about *where* the rechunk happens — inside a loop. DK010 is
about *what* it asks for. They are separate mistakes with separate fixes, so
both are reported when both are true:

```python
for p in parts:
    arr.rechunk(1)      # DK008 (in a loop) and DK010 (chunk of 1)
```

### Correct pattern

```python
arr = arr.rechunk((1000, 1000))   # ~8 MB chunks for float64
arr = arr.rechunk("auto")
```

Better still, avoid the rechunk: set the chunking at read time with
[XR001](xarray-Rules#xr001)'s `chunks=` or [DK007](#dk007)'s `chunks=`, and the
shuffle never has to happen.

### References

- [dask.array.rechunk docs](https://docs.dask.org/en/stable/generated/dask.array.rechunk.html)
- [XR012](xarray-Rules#xr012) — the same analysis at read time
