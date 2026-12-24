# Audit and plan: memoriant-docforce-skill

## 1. Platform intent and definition of successful completion

A Markdown-only Claude Code plugin (also declares Codex CLI and Gemini CLI support): one skill and one agent that compare code/config with documentation, report every mismatch with severity and location, and append a JSONL evidence record.

- **Outcome:** the documented install loads the plugin; `doc-drift-monitor` and `docforce-agent` are available; a run yields a drift report and an evidence record.
- **Failure semantics:** missing files are reported, not skipped; "no drift" is stated explicitly.
- **Boundaries:** read-only on code and docs; writes only the report and evidence log.
- **Verification:** `claude plugin validate .` and `python3 -m unittest discover -s tests -v`.

## 2. Baseline health

| Check | Result |
|---|---|
| Tests | none existed (0/0/0) |
| `claude plugin validate .` (2.1.207) | failed, 1 error: `agents: Invalid input` |
| `claude --plugin-dir . plugin list` | `Failed to load plugin` |
| Linter / typechecker | none configured; no code to check |

## 3. Findings

| ID | Severity | Status | Category | Location | Gap / failure mode | Proposed fix | Verification |
|---|---|---|---|---|---|---|---|
| F1 | P0 | COMPLETED | Manifest | `.claude-plugin/plugin.json:22` (original) | `"agents": "./agents/"` is rejected, so the whole plugin fails to load | Remove the key; `agents/` is discovered by default | `test_manifest_is_valid`; `plugin details` lists 1 skill, 1 agent |
| F2 | P1 | COMPLETED | Install docs | `README.md:35`, `README.md:41`, `gemini-extension.json:36` (original) | `claude mcp add <name>` errors (missing command; this is not an MCP server). Cloning into `~/.claude/plugins/` installs nothing | Clone into `~/.claude/skills/`, or `--plugin-dir` | `test_documented_mcp_add_commands_run`, `test_documented_clone_destination_loads_plugin` |
| F3 | P2 | OPEN | Contract | `skills/doc-drift-monitor/SKILL.md:213` vs `agents/docforce-agent.md:19`, `AGENTS.md:21` | The skill writes evidence only if `--log` is given; the agent and AGENTS.md say always, defaulting to `evidence.jsonl`. Skill-only runs can leave no record | State the `evidence.jsonl` default in the skill | Run the skill without `--log`, check for the file |
| F4 | P2 | OPEN | Logic | `skills/doc-drift-monitor/SKILL.md:120`, `:125` | Casing differences are `name_mismatch` = high, so overall `low` (casing only) can never occur | Decide which rule wins | Review |
| F5 | P2 | OPEN | Accuracy | `SECURITY.md:19`, `AGENTS.md:78`, `README.md:16` | Describe an optional OpenAI-compatible API, API key and a heuristic extraction mode; the repo has no code for any of them | Reword to say the host model does the extraction | Review |
| F6 | P3 | OPEN | Schema | `agents/docforce-agent.md:60` | `needs_review` severity is not in the skill's report schema | Add it to the schema or drop it | Review |

## 4. Remediation batch, backlog and open decisions

**Batch (executed):** F1, F2. Only two findings are P0/P1.

**Deferred:** F3, F4, F5, F6.

**Open product decisions / unverified:**
- `codex install`, `codex run` (`README.md`, `AGENTS.md`) and `gemini extension install` could not be checked: neither CLI is available here.
- The git clone itself was not run (no network); the test copies the working tree to the documented destination. The fix has to be pushed before a fresh clone loads.
- The author's separate marketplace repository fails `claude plugin validate` in a local checkout, so it is not documented here as an install route.

## 5. Final health

| Check | Baseline | Final |
|---|---|---|
| Tests (pass/fail/error) | 0/0/0 | 3/0/0 (all 3 failed before the fixes) |
| `claude plugin validate` errors | 1 | 0 |
| Plugin loads | no | yes (1 skill, 1 agent) |
