# HPC Deployment Cookbook

This cookbook covers installing and integrating xray on NCI Gadi, Pawsey
Setonix, and generic PBS/Slurm clusters. xray is a single statically-linked
binary — no Python environment, no modules, no `pip install`.

---

## Contents

1. [Installation](#installation)
2. [Gadi (NCI)](#gadi-nci)
3. [Setonix (Pawsey)](#setonix-pawsey)
4. [Generic PBS Cluster](#generic-pbs-cluster)
5. [Generic Slurm Cluster](#generic-slurm-cluster)
6. [Pre-commit Integration](#pre-commit-integration)
7. [CI/CD Integration](#cicd-integration)
8. [VS Code over SSH](#vs-code-over-ssh)
9. [Linting a Large Existing Codebase](#linting-a-large-existing-codebase)

---

## Installation

Download the binary for your platform from the
[GitHub releases page](https://github.com/greensh16/xray-cs/releases/latest):

```bash
# Linux x86-64 (Gadi, Setonix, most clusters)
curl -L https://github.com/greensh16/xray-cs/releases/latest/download/xray-linux-x86_64 \
  -o ~/.local/bin/xray && chmod +x ~/.local/bin/xray

# Linux aarch64 (ARM nodes, some cloud HPC)
curl -L https://github.com/greensh16/xray-cs/releases/latest/download/xray-linux-aarch64 \
  -o ~/.local/bin/xray && chmod +x ~/.local/bin/xray

# macOS arm64 (Apple Silicon, local development)
curl -L https://github.com/greensh16/xray-cs/releases/latest/download/xray-macos-arm64 \
  -o ~/.local/bin/xray && chmod +x ~/.local/bin/xray

# Verify
xray --version
```

If `~/.local/bin` is not on your `$PATH`, add this to your `~/.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

---

## Gadi (NCI)

NCI Gadi uses PBS Pro. Gadi home directories are on NFS (limited storage);
most data lives on `/scratch` and `/g/data`. The login nodes are shared.

### Installing on a login node

```bash
# Install once to your home directory — binary is ~5 MB
mkdir -p ~/.local/bin
curl -L https://github.com/greensh16/xray-cs/releases/latest/download/xray-linux-x86_64 \
  -o ~/.local/bin/xray && chmod +x ~/.local/bin/xray

# Test
xray --version
```

### Using xray in a PBS job script

xray is fast enough to run as a pre-flight check at the start of a job:

```bash
#!/bin/bash
#PBS -q normal
#PBS -l ncpus=48
#PBS -l mem=192GB
#PBS -l walltime=04:00:00
#PBS -l storage=scratch/ab12+gdata/xy34

# Pre-flight: lint all Python scripts this job will execute.
# Exit immediately if xray finds any errors.
xray --min-severity error src/
if [ $? -ne 0 ]; then
    echo "xray found errors — aborting job" >&2
    exit 1
fi

# --- rest of your job ---
module load python3/3.11.7
python src/run_analysis.py
```

### Per-project configuration on Gadi

Place a `xray.toml` in your project's root on `/scratch` or `/g/data`:

```toml
# /scratch/ab12/user/my_project/xray.toml

[paths]
include = ["src/**/*.py", "scripts/*.py"]
exclude = ["src/legacy/**"]

[severity_overrides]
# Treat missing chunks= as an error on Gadi — OOM kills are expensive
XR001 = "error"
IO006 = "error"
```

---

## Setonix (Pawsey)

Setonix uses Slurm and has a Lustre file system. Home directories have strict
quotas; scratch is on Lustre with POSIX semantics.

### Installing on a login node

```bash
mkdir -p ~/.local/bin
curl -L https://github.com/greensh16/xray-cs/releases/latest/download/xray-linux-x86_64 \
  -o ~/.local/bin/xray && chmod +x ~/.local/bin/xray
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Using xray in a Slurm job script

```bash
#!/bin/bash
#SBATCH --account=pawsey0001
#SBATCH --partition=work
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=128
#SBATCH --mem=230G
#SBATCH --time=04:00:00

# Lint before running
xray --min-severity warning --format json src/ > xray-report.json
STATUS=$?
if [ $STATUS -ne 0 ]; then
    echo "xray found issues — see xray-report.json" >&2
    # Optionally: exit 1  # to fail the job on warnings
fi

# Continue with analysis
module load python/3.11.6
python src/run_ensemble.py
```

### Zarr on Setonix

Setonix researchers frequently use Zarr for large-scale data. xray's IO003
rule will prompt you to consolidate metadata, which is especially important on
Lustre:

```python
# Write with consolidated metadata (do this once after dataset creation)
import zarr
zarr.consolidate_metadata("/scratch/pawsey0001/user/data.zarr")

# Read with consolidated metadata
ds = xr.open_dataset(
    "/scratch/pawsey0001/user/data.zarr",
    engine="zarr",
    consolidated=True,
    chunks="auto",
)
```

---

## Generic PBS Cluster

For clusters not covered above:

```bash
# In your ~/.bashrc or module setup
export PATH="$HOME/.local/bin:$PATH"
export XRAY_MIN_SEVERITY=warning      # project-wide default
export XRAY_FORMAT=text               # human-readable for interactive use

# In job scripts
xray --format json --min-severity error src/ > $PBS_O_WORKDIR/xray.json
```

---

## Generic Slurm Cluster

```bash
# In job scripts
module purge                           # xray needs no modules
xray --stats src/ 2>&1 | tee xray-output.txt
```

---

## Pre-commit Integration

Add xray to `.pre-commit-config.yaml` to lint before every commit:

```yaml
repos:
  - repo: https://github.com/greensh16/xray-cs
    rev: v0.8.0
    hooks:
      - id: xray
        # Default: fails on warnings and errors.

      # Alternatively, warn-only (never blocks the commit):
      # - id: xray-warn-only
```

The hook installs xray from the GitHub release automatically.
To use a locally built binary instead:

```yaml
repos:
  - repo: local
    hooks:
      - id: xray
        name: xray HPC linter
        language: system
        entry: xray
        types: [python]
        pass_filenames: true
```

---

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/lint.yml
name: xray

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: greensh16/xray-cs-action@v1
        with:
          paths: src/
          min-severity: warning
          fail-on: error
```

For PR-aware linting (only changed files):

```yaml
- uses: greensh16/xray-cs-action@v1
  with:
    diff: ${{ github.event.pull_request.base.sha }}
    min-severity: warning
```

### GitLab CI

```yaml
# .gitlab-ci.yml
xray:
  image: alpine:latest
  script:
    - curl -L https://github.com/greensh16/xray-cs/releases/latest/download/xray-linux-x86_64
        -o /usr/local/bin/xray && chmod +x /usr/local/bin/xray
    - xray --format gitlab-codequality src/ > gl-code-quality-report.json
  artifacts:
    reports:
      codequality: gl-code-quality-report.json
```

### SARIF upload (GitHub Code Scanning)

```yaml
- name: Run xray
  run: xray --format sarif src/ > xray.sarif

- name: Upload SARIF
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: xray.sarif
```

---

## VS Code over SSH

VS Code Remote SSH + the xray extension gives you live diagnostics while
editing code on the cluster.

1. Install the xray binary on the cluster login node (see above).
2. Install the xray VS Code extension locally (or search "xray HPC" in the
   marketplace).
3. Open a Remote SSH connection to your cluster login node.
4. Open your project folder.

The extension will start `xray lsp` on the remote machine and stream
diagnostics back to VS Code. No port forwarding or tunnel configuration is
needed — VS Code Remote SSH handles all communication.

If the `xray` binary is not on the remote `$PATH`, set the path explicitly
in VS Code settings:

```json
{
    "xray.serverPath": "/home/user/.local/bin/xray"
}
```

---

## Linting a Large Existing Codebase

When adopting xray on an established project you may want to introduce rules
gradually rather than fixing everything at once.

### Step 1: Audit

```bash
# Get a JSON report of all issues
xray --format json src/ > xray-baseline.json

# Print a summary
xray --stats src/
```

### Step 2: Suppress existing violations as a baseline

```bash
# Generate suppression comments for all current violations
# (manual step — use the JSON output to guide you)
```

### Step 3: Enable rules incrementally

Start with Error-level rules only, then add Warnings:

```toml
# xray.toml — initial strict config
[severity_overrides]
# Treat all warnings as hints initially to reduce noise
XR001 = "hint"
XR002 = "hint"
XR003 = "hint"
DK001 = "hint"
```

Remove the overrides as you fix each category.

### Step 4: Enforce in CI

Once the codebase is clean for a severity level, add the CI check and treat
regressions as blocking.
