# renovate-presets

Shared [Renovate](https://docs.renovatebot.com/) presets for CarGurus. Reference a preset from any repo's `renovate.json`:

```json
{ "extends": ["local>cargurus/renovate-presets:terraform"] }
```

## Presets

| Preset | Consume as | Purpose |
|--------|-----------|---------|
| `default.json` | `local>cargurus/renovate-presets:default` | Company-wide base (schedule, labels, semantic commits, dependency dashboard). Extend from a domain preset, not directly. |
| `terraform.json` | `local>cargurus/renovate-presets:terraform` | Terraform providers/modules + the `tflint-plugin` manager (detects `tflint-ruleset-cargurus` releases). Extends `default`. |

Consumers may layer local overrides after the `extends` (e.g. `infrastructure-live` sets `rangeStrategy: in-range-only`).

🤖 Analysis assisted by Claude Code
