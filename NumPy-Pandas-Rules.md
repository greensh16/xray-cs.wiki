# NumPy / Pandas Rules (NP001–NP007)

These rules target vectorisation anti-patterns, deprecated APIs, and numerical
correctness issues in NumPy and pandas code. The common thread is that Python
loops and Python callables applied element-by-element are 10–1000× slower than
equivalent vectorised NumPy/pandas operations on large arrays.

The domain runs when a file imports **either** numpy or pandas. NP001, NP005
and NP007 are pandas rules carrying numpy IDs: they predate the
[PD domain](Pandas-Rules) added in v1.2, and renaming them would break every
suppression comment already written against them.

---

## NP001

**`DataFrame.iterrows()`**
Default severity: **Warning**

### What is flagged

```python
for i, row in df.iterrows():          # ← NP001
    total += row["value"]
```

### Why is this slow on HPC?

`iterrows()` constructs a Series for every row, boxing each column value into a
Python object and throwing away the frame's columnar layout. It is typically
10–100× slower than the vectorised equivalent, and the gap widens with the
number of columns.

It also loses dtypes: a row Series has a single dtype, so an int column read
through `iterrows()` comes back as `float64` or `object` if any other column
forces it.

### Correct pattern

```python
total = df["value"].sum()                     # a whole-column reduction
df["scaled"] = df["value"] * 2                # a whole-column transform
out = df.apply(compute, axis=1)               # still row-wise, but ~5x faster
```

### Related

[PD001](Pandas-Rules#pd001) covers the worse case — an `iterrows()` reached
from inside an *enclosing* loop, where the whole pass repeats per outer
iteration. When both apply, only PD001 is reported.

### Configuration

```toml
[numpy]
flag_iterrows = false   # if your project deliberately uses iterrows on small frames
```

---

## NP002

**`pd.concat` / `np.concatenate` inside a loop**
Default severity: **Error**

### What is flagged

```python
out = pd.DataFrame()
for f in files:
    out = pd.concat([out, pd.read_csv(f)])       # ← NP002

acc = np.array([])
for item in items:
    acc = np.concatenate([acc, compute(item)])   # ← NP002
```

### Why is this slow on HPC?

Both functions allocate a brand-new array or frame and copy **everything** that
came before, every time. A loop of N iterations is O(N²) in time and in peak
memory — for 10,000 elements, roughly 50 million redundant element copies.

The memory profile is the part that kills HPC jobs: at the final iteration you
hold both the old and the new copy simultaneously, so peak usage is twice the
result even though the result itself fits.

### Correct pattern

Collect first, concatenate once:

```python
frames = [pd.read_csv(f) for f in files]
out = pd.concat(frames, ignore_index=True)

parts = [compute(item) for item in items]
acc = np.concatenate(parts)
```

Or pre-allocate, when the size is known:

```python
acc = np.empty(len(items), dtype=np.float32)
for i, item in enumerate(items):
    acc[i] = compute(item)
```

### Scope

Only numpy's and pandas' functions are flagged, resolved through the file's
import aliases. `xr.concat` in a loop is [XR007](xarray-Rules#xr007) and
`da.concatenate` is [DK009](Dask-Rules#dk009); a `concat` method on an
unrelated object is not flagged at all.

---

## NP003

**`np.zeros` / `np.ones` / `np.empty` / `np.full` without `dtype=`**
Default severity: **Hint**

### What is flagged

```python
grid = np.zeros((1024, 1024))        # ← NP003 — float64 by default
mask = np.ones((512, 512))           # ← NP003
buf  = np.empty(n)                   # ← NP003
fill = np.full((4, 4), 0)            # ← NP003 — int64, inferred from the 0
```

### Why does this matter?

`zeros`, `ones` and `empty` default to `float64`. When your data is a mask, an
index array, or single-precision model output, that is **double the memory for
no benefit** — and on a memory-capped job (see [JOB003](Job-Rules#job003)) it
is the difference between finishing and being killed.

`np.full` is a different trap and gets its own message: it infers the dtype
from the *fill value*, so `np.full(shape, 0)` is `int64` and
`np.full(shape, 0.0)` is `float64`. Writing floats into the first one silently
truncates them.

### Correct pattern

```python
grid = np.zeros((1024, 1024), dtype=np.float32)
mask = np.ones((512, 512), dtype=bool)
idx  = np.zeros(n, dtype=np.int32)
fill = np.full((4, 4), 0, dtype=np.float32)
```

### Scope

Only numpy's allocators are flagged, resolved through import aliases — `da.ones(...)`
is dask's and is not this rule's business. The rule also stays quiet when the
call forwards `**kwargs`, since `dtype` may well be in there.

---

## NP004

**`math.*` scalar function on array data**
Default severity: **Warning** (inside loop), **Hint** (outside loop)

### What is flagged

```python
import math

# Inside a loop — Warning
for x in array:
    result = math.sqrt(x)    # ← NP004 (Warning)

# Outside a loop — Hint
y = math.log(value)          # ← NP004 (Hint)
```

### Why is this slow on HPC?

The `math` module provides scalar functions that operate on a single Python
float at a time. `np.sqrt`, `np.log`, etc. use SIMD-vectorised C code and
process entire arrays in a single call, typically 10–50× faster for large
arrays.

### Correct pattern

```python
import numpy as np

# Vectorised — operates on the whole array at once
result = np.sqrt(array)
result = np.log(array)

# Also correct: scipy equivalents
from scipy.special import gammaln
result = gammaln(array)
```

---

## NP005

**Chained indexing `df[col][row]`**
Default severity: **Warning**

### What is flagged

```python
value = df["temp"][0]        # ← NP005
```

### Why does this matter?

`df[col][row]` is two separate indexing operations. The first returns a Series
that may be a **view or a copy** — pandas does not promise which — and the
second indexes into whatever that was.

For a read this is mostly a performance and clarity problem: two index
operations where one would do. For a *write* it silently loses data, which is
why the assignment form is a separate, more serious rule:
[PD003](Pandas-Rules#pd003). When both apply, only PD003 is reported.

### What is *not* flagged

```python
value = grid[1][2]           # a list of lists, or a 2-D ndarray — fine
```

The rule requires the inner subscript to select by **string key**, which is
what distinguishes pandas column-then-row indexing from ordinary nested
indexing. Flagging `grid[0][1]` was this rule's most common false positive.

### Correct pattern

```python
value = df.loc[0, "temp"]      # label-based, one operation
value = df.iloc[0, 3]          # positional
value = df.at[0, "temp"]       # single scalar, fastest
```

---

## NP006

**`np.matrix` usage (deprecated)**
Default severity: **Warning**

### What is flagged

```python
import numpy as np

m = np.matrix([[1, 2], [3, 4]])      # ← NP006
m = np.mat("1 2; 3 4")               # ← NP006
```

### Why does this matter?

`np.matrix` was deprecated in NumPy 1.15 and is scheduled for removal. It
overrides `*` to mean matrix multiplication, which conflicts with the standard
`@` operator introduced in Python 3.5 and NumPy 1.10. Code mixing `np.matrix`
and `np.ndarray` objects is a common source of subtle shape errors.

### Correct pattern

```python
m = np.array([[1, 2], [3, 4]])       # ndarray — use @ for matmul
result = m @ other                   # matrix multiplication
result = np.matmul(m, other)         # equivalent
```

---

## NP007

**`DataFrame.applymap` / `Series.apply` with lambda inside a loop**
Default severity: **Warning**

### What is flagged

```python
for col in df.columns:
    df[col] = df[col].apply(lambda x: x * 2)   # ← NP007
```

### Why is this slow on HPC?

`Series.apply` with a Python lambda iterates over every row in Python — the
same O(N) overhead as a Python for loop but with additional function-call
overhead. Combined with an outer loop over columns, this is O(rows × cols)
Python calls. Vectorised operations compile down to a few BLAS/LAPACK calls.

### Correct pattern

```python
# Vectorised multiplication — operates on entire DataFrame at once
df = df * 2

# For more complex element-wise transformations:
df = df.apply(np.vectorize(my_func))

# For column-wise operations:
for col in df.columns:
    df[col] = df[col].values * 2     # NumPy vectorised
```
