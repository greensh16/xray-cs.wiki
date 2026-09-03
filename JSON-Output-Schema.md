# JSON Output Schema

**Schema version: 1** (stable from xray 0.9.0 onward)

The `--format json` output uses a versioned envelope object. The shape of this
object is stable: fields will only be added (never removed or renamed) until a
major version bump.

---

## Envelope

```json
{
  "schema_version": "1",
  "diagnostics": [ ... ],
  "summary": {
    "total": 5,
    "errors": 1,
    "warnings": 3,
    "hints": 1
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `schema_version` | `string` | Schema version. Currently `"1"`. Increment signals a breaking change. |
| `diagnostics` | `Diagnostic[]` | Array of diagnostic objects, one per lint finding. May be empty. |
| `summary` | `Summary` | Aggregate counts derived from `diagnostics`. |

---

## Diagnostic Object

```json
{
  "rule_id": "XR001",
  "severity": "warning",
  "file": "src/analysis.py",
  "line": 12,
  "column": 5,
  "message": "open_mfdataset called without chunks= ...",
  "suggestion": "Pass chunks='auto' or a concrete dict ...",
  "fix_hint": "add chunks=\"auto\" to open_mfdataset call",
  "url": "https://github.com/greensh16/xray-cs/wiki/xarray-Rules#xr001"
}
```

| Field | Type | Always present? | Description |
|-------|------|----------------|-------------|
| `rule_id` | `string` | ✅ | Rule identifier, e.g. `"XR001"`. |
| `severity` | `"hint" \| "warning" \| "error"` | ✅ | Effective severity after any overrides. |
| `file` | `string` | ✅ | Path to the source file as passed to the linter. |
| `line` | `integer` | ✅ | 1-based line number of the finding. |
| `column` | `integer` | ✅ | 1-based column number of the finding. |
| `message` | `string` | ✅ | Human-readable description of the issue. |
| `suggestion` | `string \| null` | ✅ | Extended explanation or alternative, may be `null`. |
| `fix_hint` | `string` | ❌ | Copy-paste fix hint. Omitted entirely when not applicable. |
| `url` | `string \| null` | ✅ | URL to the rule's documentation page, may be `null`. |

---

## Summary Object

| Field | Type | Description |
|-------|------|-------------|
| `total` | `integer` | Total number of diagnostics in the `diagnostics` array. |
| `errors` | `integer` | Count of diagnostics with `severity == "error"`. |
| `warnings` | `integer` | Count of diagnostics with `severity == "warning"`. |
| `hints` | `integer` | Count of diagnostics with `severity == "hint"`. |

`errors + warnings + hints == total` is always true.

---

## Example: No Issues

```json
{
  "schema_version": "1",
  "diagnostics": [],
  "summary": {
    "total": 0,
    "errors": 0,
    "warnings": 0,
    "hints": 0
  }
}
```

---

## Example: Multiple Diagnostics

```json
{
  "schema_version": "1",
  "diagnostics": [
    {
      "rule_id": "XR001",
      "severity": "warning",
      "file": "src/load_era5.py",
      "line": 8,
      "column": 5,
      "message": "open_mfdataset called without chunks= — data will be loaded eagerly into memory",
      "suggestion": "Pass chunks='auto' or a concrete dict like chunks={'time': 100} to enable lazy Dask loading",
      "fix_hint": "add chunks=\"auto\" to open_mfdataset call",
      "url": "https://github.com/greensh16/xray-cs/wiki/xarray-Rules#xr001"
    },
    {
      "rule_id": "XR002",
      "severity": "warning",
      "file": "src/load_era5.py",
      "line": 11,
      "column": 12,
      "message": ".values on a lazy xarray variable forces immediate compute of the entire array",
      "suggestion": "Access .data to get the underlying Dask array without triggering compute, or slice first",
      "url": "https://github.com/greensh16/xray-cs/wiki/xarray-Rules#xr002"
    }
  ],
  "summary": {
    "total": 2,
    "errors": 0,
    "warnings": 2,
    "hints": 0
  }
}
```

---

## Consuming the JSON Output

### Python (quick analysis)

```python
import json, subprocess, sys

result = subprocess.run(
    ["xray", "--format", "json", "src/"],
    capture_output=True, text=True,
)
report = json.loads(result.stdout)

if report["summary"]["errors"] > 0:
    print(f"Found {report['summary']['errors']} error(s):")
    for d in report["diagnostics"]:
        if d["severity"] == "error":
            print(f"  {d['file']}:{d['line']} [{d['rule_id']}] {d['message']}")
    sys.exit(1)
```

### jq (shell scripting)

```bash
# Count errors
xray --format json src/ | jq '.summary.errors'

# List all rule IDs that fired
xray --format json src/ | jq '[.diagnostics[].rule_id] | unique | sort'

# Filter to a specific file
xray --format json src/ | jq '[.diagnostics[] | select(.file == "src/analysis.py")]'

# All fixable diagnostics (those with a fix_hint)
xray --format json src/ | jq '[.diagnostics[] | select(.fix_hint != null)]'
```

---

## Schema Stability Policy

From xray 0.9.0 onward:

- **`schema_version: "1"` is stable.** The fields documented above will not be
  removed or renamed while `schema_version` remains `"1"`.
- **New optional fields may be added** to `Diagnostic` or `Summary` in any
  patch or minor release. Consumers must tolerate unknown fields.
- **`schema_version` will be incremented** if any existing field is renamed,
  removed, or has its type changed in a backwards-incompatible way. A new
  `schema_version` is always introduced in a major release.
- **`fix_hint` is the only optional field** that is omitted entirely (rather
  than set to `null`) when not applicable. All other fields are always present.
