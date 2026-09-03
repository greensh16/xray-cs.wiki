# Suppressions

Four ways to silence a rule, from narrowest to broadest. Prefer the narrowest
one that fits: a suppression is a claim that *this* code is fine, and the wider
it reaches the more code it quietly makes that claim about.

| Scope | Mechanism |
|-------|-----------|
| One line | `# xray: disable=RULE` on the line |
| One file | `# xray: disable-file=RULE` anywhere in the file |
| A path glob | `[per_file_ignores]` in `xray.toml` |
| The project | `disable = [...]` in `xray.toml`, or `--disable` |

Rule IDs are **case-insensitive** everywhere: `disable=xr001` and
`disable=XR001` behave identically.

---

## Line-level — `# xray: disable=`

Suppresses the named rules for diagnostics reported **on that line**:

```python
ds = xr.open_dataset("small.nc")  # xray: disable=XR001
```

Several rules at once, comma-separated:

```python
result = ds.sel(time=t).mean().compute()  # xray: disable=DK001,XR005
```

Whitespace around the commas is fine, and the comment does not have to start
the line — a trailing comment after code is the normal form.

### It must be a real comment

Suppressions are collected from the parse tree's **comment nodes**, not by
scanning raw lines. Text inside a string literal or a docstring is not a
suppression:

```python
def helper():
    """
    Example:
        ds = xr.open_dataset("a.nc")  # xray: disable-file=XR001
    """
```

This documents how to suppress XR001. It does not suppress it. (Scanning raw
lines meant a `disable-file=` in a docstring silenced the whole file — which is
why the comment-node rule exists.)

---

## File-level — `# xray: disable-file=`

Suppresses the named rules for the **entire file**, wherever the comment
appears. Conventionally it goes at the top:

```python
# xray: disable-file=NP003
"""Integer-only bookkeeping module; the float64 default is irrelevant here."""
import numpy as np
```

Unlike line-level suppressions, a `disable-file=` that currently matches
nothing is **not** reported by [XR000](#xr000). Covering a
file that happens to be clean today is exactly the defensive use it exists for.

---

## Path-scoped — `[per_file_ignores]`

For whole directories, in `xray.toml`:

```toml
[per_file_ignores]
"**/tests/**"   = ["*"]              # every rule, under tests/
"notebooks/**"  = ["DK004", "NP004"] # exploratory code, specific rules
"legacy/**.py"  = ["XR002"]
```

`"*"` in the list disables every rule for matching paths. Without this the only
lever is the global `disable` list, so one noisy rule in one directory would
cost you coverage across the whole project.

---

## Project-wide — `disable`

```toml
disable = ["NP003", "IO001"]
```

or per run:

```bash
xray --disable NP003,IO001 src/
XRAY_DISABLE=NP003,IO001 xray src/
```

Consider whether you want [`severity_overrides`](Configuration) instead —
demoting a rule to `hint` keeps it visible without failing CI, which is usually
what "this rule is too noisy" actually means.

---

## XR000

**Stale suppressions — a `# xray: disable=` that matched nothing**
Default severity: **Hint**

Suppressions rot. The code under them changes, the rule stops firing, and the
comment stays forever — silencing whatever that line grows into next. Nothing
else reports them, so they accumulate quietly.

XR000 flags a line-level `# xray: disable=` that suppressed nothing:

```python
# the loop was refactored away; the suppression outlived it
total = ds.sum()  # xray: disable=DK001    ← XR000
```

The fix is to delete the comment.

### Scope

- **Line-level only.** `disable-file=` is deliberately exempt, as above.
- An ID xray does not recognise is not reported as stale — that is already
  reported as an unknown rule by config validation, and saying it "suppressed
  nothing" too would be noise.
- XR000 can itself be disabled (`disable = ["XR000"]`) if you would rather keep
  defensive suppressions around.

---

## Rules that cannot be suppressed inline

[JOB004](Job-Rules#job004) is reported against the **job script**, not the
Python, so no comment in a `.py` file can reach it. Use the config:

```toml
disable = ["JOB004"]
```

The other JOB rules report against the Python and suppress normally:

```python
ds = xr.open_mfdataset("era5_*.nc")   # xray: disable=JOB003
```

---

## Order of application

Worth knowing when a suppression does not seem to take effect:

1. Rules run, gated on the file's imports.
2. `[per_file_ignores]` for the path are dropped.
3. Inline `disable=` / `disable-file=` are dropped.
4. Redundant pairs collapse — where two rules report one problem at one
   position, only the more specific survives (PD001 over NP001, PD003 over
   NP005, DK002 over DK001 over XR005).
5. XR000 is emitted for line suppressions that matched nothing in step 3.
6. `[severity_overrides]`, then `--disable`, then `--min-severity`.

Two consequences catch people out:

- **Suppression happens before the redundancy collapse**, so silencing the
  specific rule of a pair *reveals* the general one:

  ```python
  for g in groups:
      for i, row in df.iterrows():  # xray: disable=PD001
          ...                       # → now reports NP001 instead
  ```

  To silence the call entirely, name both: `# xray: disable=PD001,NP001`.
  Neither is then reported as stale, because both matched something.

- `--min-severity` runs last, so it hides diagnostics rather than suppressing
  them — a hidden diagnostic cannot trigger XR000 either way.

---

## Diagnosing a suppression that is not working

`xray doctor` prints every suppression it parsed out of a file, along with the
import context and the config in effect:

```bash
xray doctor analysis.py
```

If a suppression you wrote does not appear in the `SUPPRESSIONS` section, it
was not parsed as one — the usual cause is that it is inside a string.

---

## See also

- [Configuration](Configuration) — `disable`, `severity_overrides`, `[per_file_ignores]`
- [Rule Reference](Rule-Reference) — every rule ID
