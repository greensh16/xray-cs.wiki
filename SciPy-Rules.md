# SciPy Rules (SP001–SP002)

*Added in v1.2.*

Gated on `import scipy`.

Both rules resolve the callee back to scipy through the file's import table
rather than trusting the method name. `quad` and `inv` are short, generic names
that any project might bind to something of its own, and a linter that flagged
every `inv(...)` in a codebase with its own `inv` would be worse than useless.

Every import spelling resolves:

```python
import scipy                              # scipy.integrate.quad(...)
import scipy.integrate as integrate       # integrate.quad(...)
from scipy import integrate               # integrate.quad(...)
from scipy.integrate import quad          # quad(...)
from scipy.integrate import quad as q     # q(...)
```

---

## SP001

**`scipy.integrate.quad()` inside a loop**
Default severity: **Warning**

### What is flagged

```python
results = []
for k in wavenumbers:
    val, err = quad(lambda x: f(x, k), 0, np.inf)   # ← SP001
    results.append(val)
```

### Why is this slow on HPC?

`quad` is a scalar routine: one function, one interval, one number out.

Calling it per element re-enters the Fortran QUADPACK driver on every
iteration, re-allocating its workspace and re-running its adaptive error
control from scratch. The Python callback is then invoked once per evaluation
point — typically 21 to several hundred times per call — so interpreter
overhead is paid on top, per iteration, for the same integrand shape you have
already explored *k* times.

`quad_vec` integrates a vector-valued function in a single adaptive pass,
sharing one subdivision of the interval across all components. When the
components have similar structure — the usual case for a parameter sweep — this
is not a constant-factor win but an **asymptotic** one, because the expensive
part (discovering where the integrand is difficult) happens once instead of
*n* times.

### Correct pattern

```python
from scipy.integrate import quad_vec
import numpy as np

# One adaptive pass; the subdivision is shared across every k.
results, err = quad_vec(lambda x: f(x, wavenumbers), 0, np.inf)
```

The integrand must return an array over the parameter, not a scalar — that is
usually a matter of letting NumPy broadcast rather than rewriting anything:

```python
# before: f(x, k) -> float, called once per k
# after:  f(x, ks) -> ndarray of shape ks.shape
def f(x, ks):
    return np.exp(-x * ks)
```

### When the loop is right anyway

If the integrands genuinely have nothing in common — wildly different
singularity structure per parameter — a shared subdivision buys nothing and the
loop is honest. Suppress the line and move on:

```python
val, err = quad(f, a, b)   # xray: disable=SP001
```

---

## SP002

**`scipy.linalg.inv()` — explicit matrix inversion**
Default severity: **Warning**

### What is flagged

```python
x = scipy.linalg.inv(A) @ b        # ← SP002
```

### Why does this matter?

Two reasons, and the second is the serious one.

**Speed.** `inv(A)` is an LU factorisation followed by *n* triangular solves —
roughly 2n³/3 + 2n³ flops. `solve(A, b)` is the same factorisation and a
*single* solve, so about half the work, and the matrix-vector product you then
skip is another n².

**Accuracy.** This is the part that bites. Forming the inverse and multiplying
applies the condition number of `A` to the result **twice**. On an
ill-conditioned system `inv(A) @ b` loses roughly twice as many significant
digits as `solve(A, b)` — and ill-conditioned systems are exactly the ones
where you notice, because they are the ones where you have digits to spare.

For a κ(A) of 10⁸ in float64, that is the difference between a usable answer
and noise.

### Correct pattern

```python
x = scipy.linalg.solve(A, b)
```

Same `A`, many right-hand sides? Factor once — still never the inverse:

```python
lu, piv = scipy.linalg.lu_factor(A)
xs = [scipy.linalg.lu_solve((lu, piv), b) for b in rhs]
```

If `A` is symmetric positive definite, Cholesky is roughly twice as fast again:

```python
c, low = scipy.linalg.cho_factor(A)
x = scipy.linalg.cho_solve((c, low), b)
```

And if `A` is sparse, `scipy.sparse.linalg.spsolve` — the inverse of a sparse
matrix is dense, so `inv` on a large sparse system is not merely slow but an
out-of-memory error waiting to happen.

### Scope

Only scipy's `inv` is flagged, not `np.linalg.inv` — the rule ID is SP and the
domain is scipy. The argument against `np.linalg.inv` is identical, but adding
it here would mean a rule that fires on a library the domain is not gated on.

Genuine uses for an explicit inverse do exist: a covariance matrix you have to
report, or a small fixed matrix you invert once and apply a million times.
They are rare enough to name individually:

```python
cov = scipy.linalg.inv(hessian)   # xray: disable=SP002 — reported, not solved
```

---

## See also

- [Rule Reference](Rule-Reference) — every rule, with severities
- [NumPy / Pandas Rules](NumPy-Pandas-Rules) — NP003 and NP004, the numeric-precision rules
- [Suppressions](Suppressions) — silencing a rule for a line, a file, or a path
