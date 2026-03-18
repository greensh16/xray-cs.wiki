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
# Minimum file count for open_mfdataset to trigger XR001.
# Default: 1 (any call without chunks= is flagged).
min_files_threshold = 1

# ── Dask rules ────────────────────────────────────────────────────────────────

[dask]
# Maximum number of .compute() calls per function before DK001 triggers.
# Default: 1.
max_computes_per_loop = 1

# ── NumPy / pandas rules ──────────────────────────────────────────────────────

[numpy]
# Minimum array size (elements) for NP001 to trigger.
# Default: 0 (always flag np.loadtxt).
loadtxt_size_threshold = 0

# ── I/O rules ─────────────────────────────────────────────────────────────────

[io]
# Minimum file size (MB) for IO006 (scipy engine on large files).
# Default: 100 MB.
scipy_size_threshold_mb = 100
```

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
  --watch                    Re-lint on file changes (Ctrl-C to stop)
  --stats                    Print per-rule and per-file summary after linting
  --list-rules               Print all available rule IDs and exit
  -h, --help                 Print help
  -V, --version              Print version

Commands:
  explain <RULE_ID>          Show rationale and examples for a rule
  init                       Write an annotated xray.toml to the current directory
  lsp                        Start the Language Server Protocol server
  completions <SHELL>        Generate shell completions [bash|zsh|fish]
```

---

## Inline Suppression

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
