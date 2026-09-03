# Pandas Rules (PD001–PD005)

*Added in v1.2.*

Gated on `import pandas`. These are separate from the pandas rules that live in
the [NP domain](NumPy-Pandas-Rules) for historical reasons — NP001, NP005 and
NP007 are pandas rules with numpy IDs, and changing their IDs would break every
existing suppression comment.

Two rules here deliberately re-cover an NP rule on a narrower, worse case:
**PD001 over NP001**, and **PD003 over NP005**. When both match the same
position xray drops the general one and reports only the specific finding, so
you never see one call flagged twice.

---

## PD001

**`iterrows()` inside an enclosing loop**
Default severity: **Error**

### What is flagged

```python
for group in groups:
    for i, row in df.iterrows():        # ← PD001
        totals[group] += row["value"]
```

### What is *not* flagged

```python
for i, row in df.iterrows():            # NP001's finding, not PD001's
    ...
```

The call sits in the loop **header**, so it is evaluated once. PD001 requires
an *enclosing* loop, which is exactly what makes it the more serious finding —
and what stops it from being a duplicate of [NP001](NumPy-Pandas-Rules#np001).

### Why is this slow on HPC?

`iterrows()` constructs a Series per row, boxing every column value into a
Python object and discarding the frame's columnar layout. That is slow enough
once — typically 10–100× a vectorised equivalent.

Inside another loop the entire pass repeats per outer iteration. A 10,000-row
frame in a 100-iteration loop is a million Series constructions, and the cost
is pure overhead: the same rows, re-boxed, every time.

### Correct pattern

Collapse the two levels into one vectorised pass:

```python
totals = df.groupby("group")["value"].sum()
```

If the outer loop is genuinely irreducible, at least hoist the frame work out
of it — build the masks or the grouped object once, before the loop starts.

---

## PD002

**`DataFrame.append()` — removed in pandas 2.0**
Default severity: **Error**

### What is flagged

```python
out = pd.DataFrame()
for f in files:
    out = out.append(pd.read_csv(f))    # ← PD002
```

### Why does this matter?

This is not a deprecation you can live with for a release or two.
`DataFrame.append` was deprecated in pandas 1.4 and **removed** in 2.0, so the
call raises `AttributeError` on any current pandas.

On HPC that lands at the worst possible moment: not at submission, not at
import, but at the line itself — typically hours into a job, after the queue
wait and after the expensive read that preceded it.

It was also always a performance trap. Each `append` allocated a whole new
frame and copied both operands, making an append loop O(n²) in time and memory
even when it worked.

### Receiver tracking

`list.append` is the most common method call in Python. So this rule fires
**only** when the receiver is a *known* pandas object — one xray watched being
assigned from `pd.read_csv`, `pd.DataFrame`, and so on.

That inverts xray's usual convention, where an unknown receiver keeps the
rule's previous behaviour (see [Receiver tracking](#receiver-tracking-and-why-pd002-inverts-it)
below). It is deliberate: for a rule added in v1.2 the "previous behaviour" is
silence, and an unknown `.append` is overwhelmingly a list.

```python
parts = []
parts.append(x)             # never flagged

def f(items):
    items.append(1)         # never flagged — a parameter's type is unknowable
```

### Correct pattern

```python
frames = [pd.read_csv(f) for f in files]
out = pd.concat(frames, ignore_index=True)   # one allocation, one copy
```

---

## PD003

**Chained assignment `df[...][...] = ...`**
Default severity: **Error**

### What is flagged

```python
df["temp"][df["temp"] < 0] = 0     # ← PD003
```

### Why does this matter?

`df[a][b] = value` is two operations. The first, `df[a]`, may return a view or
a copy — **pandas does not promise which** — and the assignment then lands on
whatever that turned out to be.

When it is a copy, the write goes into a temporary that is discarded on the
next line, and the original frame is unchanged. Your data is silently not
modified.

pandas signals this with `SettingWithCopyWarning`, which is easy to filter out
and easier to lose in a job log with thousands of lines. Under **copy-on-write**,
the default from pandas 3.0, it stops warning and simply never writes.

[NP005](NumPy-Pandas-Rules#np005) flags the *read* form of the same chain. This
rule is the form that loses data, which is why it is an error.

### What is *not* flagged

```python
grid[1][2] = 0     # a list of lists — ordinary nested indexing, works fine
```

The rule requires evidence the receiver is a DataFrame: either a string column
key (`df["col"][...]`), or a binding xray traced back to pandas
(`df = pd.read_csv(...)`, then `df[mask]["col"] = ...`).

### Correct pattern

One indexer, which always writes through:

```python
df.loc[df["temp"] < 0, "temp"] = 0
```

Use `.iloc` for positional selection, and `.at` / `.iat` for a single cell.

---

## PD004

**`read_csv()` without `dtype=`**
Default severity: **Hint**

### What is flagged

```python
df = pd.read_csv("observations.csv")   # ← PD004
```

### Why is this slow on HPC?

Without `dtype=`, pandas infers each column's type by scanning the file, then
usually settles on `float64` for numbers and `object` — a Python `str` per cell
— for anything else.

Two costs follow. The **inference pass** itself, which on a multi-GB CSV can
dominate the read; and a frame two to ten times larger in memory than the data
warrants, which on a memory-capped job is the difference between finishing and
being killed (see [JOB003](Job-Rules#job003)).

An `object` column is the worst outcome: it defeats every vectorised operation
downstream, so the cost keeps being paid long after the read.

### Correct pattern

```python
df = pd.read_csv(
    "observations.csv",
    usecols=["station", "temp"],                       # skip columns entirely
    dtype={"station": "category", "temp": "float32"},  # skip inference
)
```

`usecols=` is usually the bigger win of the two. `category` for a repeated
string column often cuts memory by an order of magnitude.

### Scope

Does not fire for dask's or pyarrow's `read_csv` — their dtype handling is a
different story — and stays quiet when the call forwards `**kwargs`, since
`dtype` may well be in there. A definite miss cannot be claimed from a splat.

---

## PD005

**`.to_csv()` without `index=False`**
Default severity: **Hint**

### What is flagged

```python
df.to_csv("results.csv")     # ← PD005
```

### Why does this matter?

`to_csv()` writes the index by default, as a leading column with **no header**.
Whatever reads the file next sees a nameless first column, and pandas names it
`Unnamed: 0`:

```python
df.to_csv("results.csv")            # writes 0,1,2,... as column one
df2 = pd.read_csv("results.csv")    # df2 now has an `Unnamed: 0` column
df2.to_csv("results2.csv")          # ...and now two spurious columns
```

A round-trip through CSV silently grows a column each time. For a default
`RangeIndex` the column is pure noise; it also breaks naive column-position
consumers downstream, which on HPC is often a Fortran or shell tool that does
not read headers at all.

### Correct pattern

```python
df.to_csv("results.csv", index=False)

# Or, when the index is real data you mean to keep:
df.to_csv("results.csv", index=True)
```

An explicit `index=True` is treated as a decision and left alone — the rule
only fires on the default. If the index is meaningful, consider
`df.reset_index()` so it becomes a properly named column.

---

## Receiver tracking, and why PD002 inverts it

xray is purely syntactic: it has no types. It does track what each name was
**assigned from** within a function scope, which is enough to tell `df.values`
from `ds.values`.

That tracking has one invariant every other rule preserves:

> An unknown receiver keeps the rule's previous behaviour, so tracking only
> ever *removes* false positives — it never adds silence.

PD002 is the single exception. Requiring a known-pandas receiver means a
`.append` on a function parameter is not flagged, which does hide some real
bugs. The alternative — flagging every `.append` in every file that imports
pandas — would bury the rule in `list.append` noise on its first run, so it
would be disabled and never heard from again.

Everything else in the domain follows the usual invariant. PD005, for
instance, fires on a `.to_csv` whose receiver is unknown, and only stays quiet
when the receiver is known *not* to be a frame.

---

## See also

- [NumPy / Pandas Rules](NumPy-Pandas-Rules) — NP001, NP005 and NP007, the pandas rules with numpy IDs
- [Rule Reference](Rule-Reference) — every rule, with severities
- [Suppressions](Suppressions) — silencing a rule for a line, a file, or a path
