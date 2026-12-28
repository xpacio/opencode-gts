# opencode-gts

Reusable **full DeepSeek / GT orchestration strategy** for OpenCode: one model,
`deepseek/deepseek-flash`, with roles separated by reasoning variant instead of by
provider or model.

Source strategy: [`docs/estrategia-gt.pdf`](docs/estrategia-gt.pdf)  
Clean summary and V2 mapping: [`docs/estrategia-gt.md`](docs/estrategia-gt.md)

## What is included

| Path | Purpose |
|---|---|
| `agents/orchestrator.md` | Primary agent, variant `#none`: routes, does not read code or edit |
| `agents/planner.md` | Subagent, variant `#high`: plans complex work only |
| `agents/worker.md` | Subagent, variant `#low`: precise edits, short `COMPLETADO`/`FALLIDO` report |
| `agents/auditor.md` | Subagent, variant `#max`: audits key change blocks only |
| `config/opencode.example.json` | Global config snippet: model, default agent, compaction |
| `config/dcp.jsonc` | DCP thresholds aligned with the 1M context window (`75%/85%`) |
| `AGENTS.snippet.md` | Global instruction block for the strategy and delegation rules |

## Install in another OpenCode

1. Copy the four agents:

   ```bash
   mkdir -p ~/.config/opencode/agents
   cp agents/{orchestrator,planner,worker,auditor}.md ~/.config/opencode/agents/
   ```

2. Merge the relevant keys from `config/opencode.example.json` into
   `~/.config/opencode/opencode.json`, preserving your existing plugins and settings:

   ```json
   {
     "model": "deepseek/deepseek-flash",
     "default_agent": "orchestrator",
     "compaction": {
       "auto": true,
       "keep": { "tokens": 30000 },
       "buffer": "15%"
     }
   }
   ```

3. If you use `@tarquinen/opencode-dcp@latest`, copy `config/dcp.jsonc` to
   `~/.config/opencode/dcp.jsonc`.

4. Add the block from `AGENTS.snippet.md` to `~/.config/opencode/AGENTS.md`
   and remove any project instruction that forbids these subagents or forces
   reviews on every round.

5. Verify the agents loaded (config changes apply live; no restart needed):

   ```bash
   opencode api get /api/agent
   ```

   Expected models: `orchestrator` = `deepseek-flash#none`, `planner` =
   `deepseek-flash#high`, `worker` = `deepseek-flash#low`, `auditor` =
   `deepseek-flash#max`.

## Important notes

- **Free budget:** `opencode-free-budget` only counts `opencode/*-free` /
  zero-cost models. It does **not** monitor `deepseek/deepseek-flash` (paid
  provider `deepseek`). To stay inside free quota, use
  `opencode/deepseek-v4.1-flash-free` with `#low/#high/#max` (it has no
  `#none` variant) and expect each orchestrator/planner/worker/auditor call to
  count as a request in the plugin.
- **Context targets:** the `<5K` orchestrator and `<3K` worker targets in the
  source strategy refer to working context, excluding the fixed system/AGENTS
  instructions injected into every agent.
- **Project overrides:** project `AGENTS.md` wins over global `AGENTS.md`.
  Remove conflicting delegations or model restrictions in each project.
- **Cache and valley pricing:** keep the prompt prefix stable to hit the cache;
  schedule long coding sessions in valley hours (outside weekdays
  09:00–12:00 and 14:00–18:00 UTC+8; weekends are valley all day).
- **PDF implementation note:** the PDF shows legacy V1-style config
  (`agent`, `options.reasoningEffort`). This repo uses the OpenCode V2 forms:
  Markdown agents under `agents/` and model variants such as
  `deepseek/deepseek-flash#high`.
