# Configuration Guide

xray is configured via a `xray.toml` file, environment variables, and CLI flags.
Settings are resolved in the following priority order (highest first):

1. CLI flags
2. Environment variables
3. `xray.toml` (discovered by walking up from the working directory)
4. Built-in defaults

---

## xray.toml

Run `xray init` to generate an annotated template in your project root.

### Full schema

```toml
# xray.toml

# ── Global rule controls ──────────────────────────────────────────────────────

# Rules to disable entirely. Takes a list of rule IDs.
# Can also be set per-line:  # xray: disable=XR001
# Or per-file:               # xray: disable-file=XR001
disable = []

# Minimum severity to report. One of: "hint", "warning", "error".
min_severity = "hint"

# ── Per-rule severity overrides ───────────────────────────────────────────────
# Override any rule's default severity.
# Valid values: "hint", "warning", "error"

[severity_overrides]
# IO001 = "error"    # promote NetCDF mode check to error
# NP003 = "hint"     # demote dtype hint further

# ── File paths ────────────────────────────────────────────────────────────────

[paths]
# Glob patterns to include. Default: all Python files recursively.
include = ["**/*.py"]

# Glob patterns to exclude.
exclude = [
    "tests/fixtures/**",
    "**/vendor/**",
    "docs/**",
]

# ── xarray rules ─────────────────────────────────────────────────────────────

[xarray]
# Report XR002 (.values on a DataArray) as an error rather than a warning.
# Default: false.
values_access_is_error = false

# ── Dask rules ────────────────────────────────────────────────────────────────

[dask]
# Number of .compute() calls in one file above which DK003 fires.
# Default: 3.
compute_call_threshold = 3

# ── NumPy / pandas rules ──────────────────────────────────────────────────────

[numpy]
# Flag DataFrame.iterrows() (NP001). Disable if your project deliberately
# uses iterrows on small frames.
# Default: true.
flag_iterrows = true

# ── I/O rules ─────────────────────────────────────────────────────────────────

[io]
# Flag uncompressed / unchunked storage: np.save (IO001) and direct
# netCDF4.Dataset opens (IO002).
# Default: true.
flag_missing_compression = true

# ── HPC job scripts ───────────────────────────────────────────────────────────

[job]
# Submission script to cross-check the Python against, as a path or a glob.
# Enables the JOB rules without needing --job on every run. The first match
# in sorted order is used. Unset by default — that is what makes the whole
# domain opt-in.
# script = "submit.sh"
```

> **Every section rejects unknown keys**, so a typo is reported rather than
> silently ignored. Note that four keys documented here before v1.2
> (`min_files_threshold`, `max_computes_per_loop`, `loadtxt_size_threshold`,
> `scipy_size_threshold_mb`) never existed in the code — copying them produced
> a hard parse failure. The schema above is the real one.

---

## HPC job scripts — `[job]`

The [JOB rules](Job-Rules) compare the Python against the submission script
that launches it: allocated cores versus the dask cluster actually built, a
memory request versus an unchunked read, a GPU nothing imports a library for.

They are **opt-in**. Either pass the script per run:

```bash
xray --job run.sh analysis.py
```

or name it once, so CI picks it up without the flag:

```toml
[job]
script = "submit.sh"       # a path, or a glob like "jobs/*.sh"
```

`--job` overrides `[job].script`; `XRAY_JOB` works too. When a glob matches
several scripts the first in sorted order is used.

Parsing is purely syntactic: `#SBATCH` / `#PBS` directives are read as text,
the shell is never executed, and no variable is expanded. A directive xray
cannot read — `--cpus-per-task=$NCPUS` — produces no finding rather than a
guess.

---

## .xrayignore

xray supports a `.xrayignore` file in your project root (or any parent
directory) for excluding files from linting. The syntax follows gitignore:

```gitignore
# Ignore generated files
build/
dist/
*.egg-info/

# Ignore third-party code
vendor/
extern/
**/third_party/**

# Ignore specific files
notebooks/exploratory/scratch.py
```

**Pattern expansion rules:**

- Bare names (no `/`) expand to `**/name` — match anywhere in the tree.
- Patterns ending in `/` expand to `pattern/**` — match the whole subtree.
- Standard glob wildcards `*`, `**`, `?`, `[...]` are supported.
- Lines starting with `#` are comments.

---

## Environment Variables

| Variable | Equivalent CLI flag | Example |
|----------|---------------------|---------|
| `XRAY_CONFIG` | `--config` | `XRAY_CONFIG=/etc/xray.toml` |
| `XRAY_FORMAT` | `--format` | `XRAY_FORMAT=json` |
| `XRAY_MIN_SEVERITY` | `--min-severity` | `XRAY_MIN_SEVERITY=warning` |
| `XRAY_DISABLE` | `--disable` | `XRAY_DISABLE=NP003,XR004` |
| `XRAY_FAIL_ON` | `--fail-on` | `XRAY_FAIL_ON=warning` |
| `XRAY_JOB` | `--job` | `XRAY_JOB=submit.sh` |

Environment variables are useful in PBS/Slurm job scripts where you can't
modify the project's `xray.toml`:

```bash
# In your PBS job script
export XRAY_MIN_SEVERITY=warning
export XRAY_DISABLE=IO001,XR005
xray src/
```

---

## CLI Reference

```
Usage: xray [OPTIONS] [PATHS]... [COMMAND]

Arguments:
  [PATHS]...  Files or directories to lint (default: [paths].include from config)

Options:
  --format <FORMAT>          Output format [text|json|sarif|gitlab-codequality]
  --min-severity <SEVERITY>  Minimum severity to report [hint|warning|error]
  --disable <RULES>          Comma-separated rule IDs to disable
  --config <FILE>            Path to xray.toml
  --diff <REF>               Lint only files changed since git ref
  --job <SCRIPT>             Cross-check against an HPC submission script
                             (#SBATCH / #PBS), enabling the JOB rules
  --fail-on <SEVERITY>       Lowest severity that exits non-zero
                             [hint|warning|error|never]  (default: error)
  --fix                      Apply available auto-fixes in place
  --dry-run                  With --fix, show the diff without writing
  --watch                    Re-lint on file changes (Ctrl-C to stop)
  --stats                    Print per-rule and per-file summary after linting
  --list-rules               Print all available rule IDs and exit
  -h, --help                 Print help
  -V, --version              Print version

Commands:
  explain <RULE_ID>          Show rationale and examples for a rule
  init                       Write an annotated xray.toml to the current directory
  fix [PATHS]                Rewrite files in place, applying every auto-fix
  rules                      List rules as a table or as JSON
  doctor <FILE>              Explain why xray did or did not fire on a file
  lsp                        Start the Language Server Protocol server
  completions <SHELL>        Generate shell completions [bash|zsh|fish]
```

---

## Inline Suppression

> Full detail, including XR000 (stale suppressions) and the order in which
> suppressions are applied, is on the [Suppressions](Suppressions) page.


Suppress a specific rule on one line:

```python
result = arr.values   # xray: disable=XR002
```

Suppress a specific rule for the entire file (place at the top):

```python
# xray: disable-file=XR002
import xarray as xr
```

Multiple rules can be suppressed at once:

```python
data = np.loadtxt(f)  # xray: disable=NP001,NP003
```

---

## Config Discovery

xray walks up from the directory of the first file being linted until it finds
a `xray.toml`. If no file is found, defaults are used. You can override
discovery with `--config /path/to/xray.toml` or `XRAY_CONFIG`.

For monorepos with different settings per subdirectory, place a `xray.toml` in
each subdirectory — the closest one wins.
