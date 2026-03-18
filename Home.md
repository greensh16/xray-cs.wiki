# xray — HPC Scientific Python Linter

xray is a fast, self-contained Rust linter for scientific Python workflows on
HPC systems. It targets **xarray**, **dask**, **NumPy**, **pandas**, and
**scientific I/O** patterns that general-purpose linters (ruff, pylint) don't cover.

**Zero Python runtime required** — runs as a single binary on Gadi, Setonix,
or any HPC cluster.

---

## Quick Start

```bash
# Install (replace with your platform binary)
curl -L https://github.com/greensh16/xray/releases/latest/download/xray-linux-x86_64 \
  -o ~/.local/bin/xray && chmod +x ~/.local/bin/xray

# Lint a single file
xray analysis.py

# Lint all Python files in a project
xray

# Watch mode — re-lint on save
xray --watch
```

---

## Documentation

| Section | Description |
|---------|-------------|
| [Rule Reference](Rule-Reference) | All 32 rules with rationale, examples, and config options |
| [Configuration Guide](Configuration) | `xray.toml` schema, environment variables, ignore patterns |
| [JSON Output Schema](JSON-Output-Schema) | Stable `--format json` envelope schema (v1), field reference, jq examples |
| [HPC Deployment Cookbook](HPC-Deployment-Cookbook) | Installing and integrating xray on Gadi, Setonix, and PBS/Slurm clusters |
| [Case Studies](Case-Studies) | Real-world examples of xray catching performance regressions |

---

## At a Glance

| | |
|-|-|
| **Rules** | 32 across xarray, dask, NumPy/pandas, scientific I/O |
| **Parser** | tree-sitter (Rust, no Python runtime) |
| **Formats** | text, JSON, SARIF 2.1.0, GitLab Code Quality |
| **Editors** | VS Code (extension), Neovim, Emacs (via LSP) |
| **CI** | GitHub Actions action, pre-commit hook |
| **Config** | `xray.toml`, `.xrayignore`, environment variables |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | No diagnostics at or above `--min-severity` |
| `1` | One or more diagnostics found |
| `2` | Fatal error (parse failure, config error, I/O problem) |
