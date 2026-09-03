# xray — HPC Scientific Python Linter

xray is a fast, self-contained Rust linter for scientific Python workflows on
HPC systems. It targets **xarray**, **dask**, **NumPy**, **pandas**, **SciPy**
and **scientific I/O** patterns that general-purpose linters (ruff, pylint)
don't cover.

Since v1.2 it also reads your **submission script**, cross-checking the
resource request against what the Python actually does — the one place HPC jobs
go wrong that no Python linter can see.

**Zero Python runtime required** — runs as a single binary on Gadi, Setonix,
or any HPC cluster.

> **On the name.** The crate is published to crates.io as **`xray-cs`**
> ("xray, climate science") because `xray` was already taken by an unrelated
> 2018 crate. Only the registry name differs: the command is still `xray`, the
> config file is still `xray.toml`, and suppression comments are still
> `# xray: disable=`.

---

## Quick Start

```bash
# Install from crates.io
cargo install xray-cs

# ...or grab a pre-built binary (no Rust toolchain needed)
curl -L https://github.com/greensh16/xray-cs/releases/latest/download/xray-linux-x86_64 \
  -o ~/.local/bin/xray && chmod +x ~/.local/bin/xray

# Lint a single file
xray analysis.py

# Lint all Python files in a project
xray

# Cross-check against the job script that launches it
xray --job run.sh analysis.py

# Apply the mechanical fixes
xray --fix src/

# Watch mode — re-lint on save
xray --watch
```

---

## Documentation

| Section | Description |
|---------|-------------|
| [Rule Reference](Rule-Reference) | All 47 rules with rationale, examples, and config options |
| [HPC Job Script Rules](Job-Rules) | `--job` — cross-checking `#SBATCH` / `#PBS` against your Python |
| [Configuration Guide](Configuration) | `xray.toml` schema, environment variables, ignore patterns |
| [Suppressions](Suppressions) | Silencing a rule for a line, a file, a path, or the project |
| [JSON Output Schema](JSON-Output-Schema) | Stable `--format json` envelope schema (v1), field reference, jq examples |
| [HPC Deployment Cookbook](HPC-Deployment-Cookbook) | Installing and integrating xray on Gadi, Setonix, and PBS/Slurm clusters |
| [Case Studies](Case-Studies) | Real-world examples of xray catching performance regressions |

---

## At a Glance

| | |
|-|-|
| **Rules** | 47 across xarray, dask, NumPy/pandas, SciPy, scientific I/O, HPC job scripts |
| **Parser** | tree-sitter (Rust, no Python runtime) |
| **Formats** | text, JSON, SARIF 2.1.0, GitLab Code Quality |
| **Editors** | VS Code (extension), Neovim, Emacs (via LSP) |
| **CI** | GitHub Actions action, pre-commit hook |
| **Config** | `xray.toml`, `.xrayignore`, environment variables |
| **Auto-fix** | `xray fix` rewrites 7 rules mechanically |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Nothing found at or above `--fail-on` |
| `1` | One or more diagnostics at or above `--fail-on` |
| `2` | Fatal error (parse failure, config error, unknown rule) |

`--fail-on` defaults to `error`, so a run reporting only warnings and hints
exits `0`. Use `--fail-on warning` to gate CI more tightly, or `--fail-on never`
to report without ever failing.
