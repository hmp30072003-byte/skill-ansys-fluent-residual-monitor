---
name: ansys-fluent-residual-monitor
description: "PyFluent Residual Convergence & Mass-Imbalance Monitor. Use when the user asks to automate pyfluent residual convergence & mass-imbalance monitor, run ansys cae workflows (ansys.fluent.core, solver.monitors), or generate validated engineering outputs (cfd_convergence_report.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: ansys_cae
  author: hmp30072003-byte
  version: "1.0.0"
---

# PyFluent Residual Convergence & Mass-Imbalance Monitor

## Purpose
CFD runs often stall in limit-cycle oscillations or diverge silently while engineers check transcript logs manually.

## Engineering Context
Parses Fluent residual histories, evaluates slope stability over rolling windows, checks mass-flux imbalance, and classifies convergence status.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `monitor_fluent_residuals.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/monitor_fluent_residuals.py`

| Flag | Description |
| --- | --- |
| `--transcript` | CLI parameter for `monitor_fluent_residuals.py` |
| `--target-res` | CLI parameter for `monitor_fluent_residuals.py` |
| `--window` | CLI parameter for `monitor_fluent_residuals.py` |
| `--dry-run` | CLI parameter for `monitor_fluent_residuals.py` |
| `--output` | CLI parameter for `monitor_fluent_residuals.py` |

Example invocation:
```bash
python .agents/skills/ansys-fluent-residual-monitor/scripts/monitor_fluent_residuals.py --input .agents/skills/ansys-fluent-residual-monitor/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `cfd_convergence_report.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
