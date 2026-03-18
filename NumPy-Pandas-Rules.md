# NumPy / Pandas Rules (NP001–NP007)

These rules target vectorisation anti-patterns, deprecated APIs, and numerical
correctness issues in NumPy and pandas code. The common thread is that Python
loops and Python callables applied element-by-element are 10–1000× slower than
equivalent vectorised NumPy/pandas operations on large arrays.

---

## NP001

**`np.loadtxt` on large files**
Default severity: **Warning**

### What is flagged

```python
import numpy as np

data = np.loadtxt("large_file.csv")        # ← NP001
data = np.loadtxt("observations.txt")     # ← NP001
```

### Why is this slow on HPC?

`np.loadtxt` reads the file line-by-line in Python, parses each line as a
Python list, then converts to a NumPy array at the end. For files larger than
a few MB this is dramatically slower than `np.fromfile` (binary) or
`pandas.read_csv` (C parser). On a 1 GB CSV file, `loadtxt` can take minutes
while `read_csv` takes seconds.

### Correct pattern

```python
import pandas as pd
import numpy as np

# For CSV files: pandas C parser is ~100x faster
data = pd.read_csv("large_file.csv").to_numpy()

# For binary data: numpy fromfile or load
data = np.fromfile("data.bin", dtype=np.float32)
data = np.load("data.npy")
```

---

## NP002

**`np.append` inside a loop**
Default severity: **Warning**

### What is flagged

```python
result = np.array([])
for item in items:
    result = np.append(result, compute(item))   # ← NP002
```

### Why is this slow on HPC?

`np.append` always creates a brand-new array by copying the entire existing
array plus the new element(s). A loop with N iterations is O(N²) in both time
and memory. For 10,000 elements this means ~50 million unnecessary element
copies.

### Correct pattern

```python
# Accumulate in a Python list (O(1) append), convert once
results = [compute(item) for item in items]
result = np.array(results)

# Or pre-allocate if size is known
result = np.empty(len(items))
for i, item in enumerate(items):
    result[i] = compute(item)
```

---

## NP003

**`np.array` without `dtype=`**
Default severity: **Hint**

### What is flagged

```python
arr = np.array([1.0, 2.0, 3.0])         # ← NP003 — dtype inferred
arr = np.array(data_list)               # ← NP003
```

### Why does this matter?

Without an explicit `dtype=`, NumPy infers the dtype from the input, which
can silently produce `float64` when you need `float32`, doubling memory usage.
On HPC systems processing climate or simulation data, the difference between
`float32` and `float64` arrays can be the difference between fitting in a
node's memory or not.

### Correct pattern

```python
arr = np.array([1.0, 2.0, 3.0], dtype=np.float32)
arr = np.array(data_list, dtype=np.float64)
```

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

**`np.where` with Python callable**
Default severity: **Warning**

### What is flagged

```python
result = np.where(condition, func(a), func(b))  # ← NP005
```

### Why is this slow on HPC?

`np.where(condition, x, y)` expects arrays for `x` and `y`. When you pass a
Python function call, Python evaluates *both* branches eagerly for every
element before `np.where` selects between them — there is no short-circuit
evaluation. This is rarely what the developer intends and can produce incorrect
results when the "false" branch raises an error or has side effects.

### Correct pattern

```python
# Pre-compute both arrays (often fine if both are cheap)
x = compute_x(a)
y = compute_y(b)
result = np.where(condition, x, y)

# Or use np.select for multiple conditions
result = np.select([cond1, cond2], [val1, val2], default=val_default)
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
