# Prompt Walkthrough: PyFluent Residual Convergence & Mass-Imbalance Monitor

## Example User Prompt
> "Use `ansys-fluent-residual-monitor` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `ansys-fluent-residual-monitor` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/ansys-fluent-residual-monitor/scripts/monitor_fluent_residuals.py --input .agents/skills/ansys-fluent-residual-monitor/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
