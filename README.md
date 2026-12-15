# PyFluent Residual Convergence & Mass-Imbalance Monitor

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**ANSYS CAE** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
CFD runs often stall in limit-cycle oscillations or diverge silently while engineers check transcript logs manually.

## Engineering Context
Parses Fluent residual histories, evaluates slope stability over rolling windows, checks mass-flux imbalance, and classifies convergence status.

Key integrated APIs and concepts:
- `ansys.fluent.core`
- `solver.monitors`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/ansys-fluent-residual-monitor/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/monitor_fluent_residuals.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (ansys.fluent.core, solver.monitors)"]
    M --> O["Structured Artifacts (cfd_convergence_report.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/ansys-fluent-residual-monitor` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/ansys-fluent-residual-monitor ~/.gemini/antigravity/skills/ansys-fluent-residual-monitor
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/ansys-fluent-residual-monitor .claude/skills/ansys-fluent-residual-monitor
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/ansys-fluent-residual-monitor ~/.codex/skills/ansys-fluent-residual-monitor
```

## Usage Example

```bash
python .agents/skills/ansys-fluent-residual-monitor/scripts/monitor_fluent_residuals.py --input .agents/skills/ansys-fluent-residual-monitor/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/ansys-fluent-residual-monitor/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/ansys-fluent-residual-monitor/scripts/monitor_fluent_residuals.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/ansys-fluent-residual-monitor/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/ansys-fluent-residual-monitor/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
