# Agents

Four lean, high-leverage subagents written once as neutral sources in `src/` and rendered by `build.py` for six harnesses: Claude Code (`claude/`), GitHub Copilot (`copilot/`), Codex (`codex/`), Vibe (`vibe/`), OpenCode (`opencode/`), and Antigravity (`agy/`). Ask reads every one of those formats directly.

## Why a lean 4-agent roster

Sequential implementation, testing, debugging, documentation, and commits stay in the **main agent loop** with on-demand skills—avoiding cold-start re-reads and lossy handoffs. Subagents are reserved for the four boundaries where context isolation, parallel fan-out, or read-only independence clearly pays off:

| Agent | Tier | Capabilities | Budget | Job | Preloaded skills |
|---|---|---|---|---|---|
| `scout` | micro | read, search, read-only shell, lsp | 40 turns | Fast parallel codebase reconnaissance without filling main context | — |
| `researcher` | standard | read, search, read-only shell, web, apple-docs | 60 turns | Primary-source docs, specs, and release notes with citations | — |
| `code-reviewer` | reasoning | read, search, read-only shell, lsp, web, apple-docs | — | Independent defect-first read-only review (correctness, security, tests, architecture) | `software-engineering` |
| `verifier` | reasoning | read, search, shell, lsp | 60 turns | Adversarial reproduction and fresh verification of finished claims (never edits repo files) | — |

Every agent also gets the `skills` capability on harnesses that expose it, and Copilot agents carry `reasoning-effort`, `model` fallback lists, `tools` aliases, and preloaded `skills` matching the official VS Code / Copilot CLI / Copilot SDK schema.

## Read-only, per harness

All four subagents leave project files untouched: `scout`, `researcher`, and `code-reviewer` are
strictly read-only, while `verifier` runs builds and tests and writes scratch files only under
`/tmp`. Enforcement differs per harness:

- **Claude Code** enforces it. The tool list leaves out Edit and Write for an agent that does not
  edit. Each agent with a read-only shell runs `claude/hooks/readonly-bash.py` before each
  command. The hook allows only commands that read (`git log`, `git diff`, `rg`, `find`,
  `sed -n`, …), refuses the rest with exit 2, and refuses any command it cannot parse. It guards
  against mistakes; it is not a sandbox against a hostile repository. `verifier` has a full shell,
  to build and run tests, so only its prompt keeps it read-only.
- **Copilot** and **OpenCode** enforce it by the tool and permission list. Neither has a per-agent
  hook, so an agent with a read-only shell gets no shell (`execute` / `bash`) there.
- **Mistral Vibe** blocks edits at the tool layer: `enabled_tools` omits `edit` and `write_file`,
  and the Vibe runtime sets `file_system.write_file` and `file_system.search_replace` to `"deny"`.
  The build also sets `safety = "safe"` on a read-only subagent and prepends a read-only shell rule
  to `instructions`.
- **Google Antigravity (`agy`)** blocks edits at the tool layer: `tools` omits
  `replace_file_content`, `multi_replace_file_content`, and `write_to_file`. When the agent has
  `run_command`, the build prepends the read-only shell rule to the agent instructions.
- **Codex** cannot enforce it per agent. Since Codex 0.149, Codex ignores an agent file's
  `sandbox_mode`, MCP, and approval settings, and runs the agent in its parent's sandbox. The
  generated file still sets `sandbox_mode` for older versions and opens the prompt with the
  read-only rule. When enforcement matters, start the parent with `codex -s read-only`.

## The cost dial — `tiers.json`

`tiers.json` maps each tier to an ordered `models` fallback list and an effort per harness. The
list lets a harness fall back when a preferred model is unavailable on a plan or provider. It is
the only place cost is tuned:

| Tier | Claude Code (`models`) | Codex (`models`) | Copilot (`model: [...]`) | Vibe / OpenCode / AGY | For |
|---|---|---|---|---|---|
| micro | `haiku` → `claude-haiku-5-5` → `sonnet` (low) | `gpt-6-luna` → `gpt-5.6-luna` → `gpt-5.3-codex` (low) | `Claude Haiku 5.5` → `Gemini 3.8 Flash` → `GPT-6 Luna` → `MAI Code 2 Flash` (low) | `devstral-2` / `claude-haiku-5-5` / `gemini-3.8-flash` (low) | fast parallel read-only search (`scout`) |
| economy | `sonnet` → `claude-sonnet-5-5` → `haiku` (low) | `gpt-6.1-sol` → `gpt-6-sol` → `gpt-5.3-codex` (low) | `Claude Sonnet 5.5` → `GPT-6.1 Sol` → `Gemini 4 Neon` → `MAI Code 2` (low) | `devstral-2` / `claude-sonnet-5-5` / `gemini-4-neon` (low) | lightweight verification and focused checks |
| standard | `sonnet` → `claude-sonnet-5-5` → `opus` (medium) | `gpt-6.2-sol` → `gpt-6.1-sol` → `gpt-5.3-codex` (medium) | `Claude Sonnet 5.5` → `GPT-6.2 Sol` → `Gemini 4 Neon` → `MAI Code 2` (medium) | `devstral-2` / `claude-sonnet-5-5` / `gemini-4-neon` (medium) | primary-source research and synthesis (`researcher`) |
| reasoning | `opus` → `claude-opus-5-5` → `sonnet` (high) | `gpt-6.2-astra` → `gpt-6.1-terra` → `gpt-6-astra` → `gpt-5.3-codex` (high) | `Claude Opus 5.5` → `GPT-6.2 Astra` → `Gemini 4 Carbon` → `Claude Sonnet 5.5` (high) | `devstral-2` / `claude-opus-5-5` / `gemini-4-carbon` (high) | deep independent review and verification (`code-reviewer`, `verifier`) |
| frontier | `claude-fable-5-2` → `opus` (max) | `gpt-6.2-astra` → `gpt-6.1-terra` → `gpt-5.3-codex` (xhigh) | `Claude Fable 5.2` → `Claude Opus 5.5` → `GPT-6.2 Astra` (max) | `devstral-2` / `claude-fable-5-2` / `gemini-4-carbon` (high) | on demand only: no agent defaults to it |

An agent's own `effort` replaces its tier's effort on every harness. **Re-audit this map every
three months:** the best-value model in each class changes, and a stale map costs more for the same
work. To change it, edit `tiers.json` and re-run `build.py`; no agent source changes.

Model names follow each harness's schema:
- **Copilot** natively accepts an ordered YAML array (`model: ["Model 1", "Model 2", ...]`) and uses
  the first available model. The names are display names (`Claude Opus 5.5`, `GPT-6.2 Astra`,
  `Gemini 4 Carbon`). Claude Fable 5.2 requires explicit organization/enterprise enablement.
- **Claude Code** (`model: <primary>` + `# fallback_models: ...`) takes an alias (`haiku`, `sonnet`,
  `opus`) or a full id (`claude-opus-5-5`, `claude-fable-5-2`).
- **Codex** (`model = "<primary>"` + `# fallback_models = [...]`) takes a slug; `codex debug models`
  lists the ones the installed client knows.
- **Mistral Vibe (`vibe`)**, **Google Antigravity (`agy`)**, and **OpenCode** subagents inherit the
  session's active model by default and record their tier's ordered `tier_models` fallback list in
  the generated header.

## Cross-harness compatibility

Each harness reads a different format and tunes different fields, so one neutral source renders
six variants:

| | Claude Code | Codex | Mistral Vibe | Antigravity (`agy`) | OpenCode | Copilot |
|---|---|---|---|---|---|---|
| Location | `~/.claude/agents/<name>.md` | `~/.codex/agents/<name>.toml` | `~/.vibe/agents/<name>.toml` | `~/.gemini/config/agents/<name>/agent.md` | `~/.config/opencode/agents/<name>.md` | `~/.copilot/agents/<name>.agent.md` |
| Model and effort | `model`, `effort` | `model`, `model_reasoning_effort` | session model | `inherit` (or caller tier) | session model | `model`, `reasoning-effort` |
| Tools | `tools` allowlist, or `disallowedTools` | the parent's | `enabled_tools` or `disabled_tools` | `tools` allowlist | `permission` map (`allow`/`deny`) | `tools` aliases (or `["*"]`) |
| Delegation | `Agent(name, …)` in `tools` | `spawn_agent`, session-wide | `task` tool | `invoke_subagent` | `task` permission | `agent` alias |
| Limits | `maxTurns`, hooks | none per agent | `safety` (`safe`/`neutral`) | none per agent | `steps` | 30,000-char prompt cap |
| Skills | `skills` loaded at start, and the Skill tool | discovered automatically | `skill` tool | discovered automatically | `skill` permission | top-level `skills: [...]` |

The capability map in `build.py`:

| Capability | Claude Code | Copilot | Mistral Vibe | OpenCode | Antigravity (`agy`) |
|---|---|---|---|---|---|
| `read` | Read | `read` | `read_file` | `read` | `view_file`, `view_file_outline`, `view_code_item` |
| `search` | Grep, Glob | `search` | `grep` | `grep`, `glob` | `grep_search`, `find_by_name` |
| `lsp` | LSP | — | — | `lsp` | — |
| `shell` | Bash | `execute` | `bash` | `bash` | `run_command`, `manage_task` |
| `shell-readonly` | Bash + guard | — | `bash` + prompt rule | — | `run_command`, `manage_task` + prompt rule |
| `edit` | Edit, Write | `edit` | `edit`, `write_file` | `edit` | `replace_file_content`, `multi_replace_file_content`, `write_to_file` |
| `web` | WebFetch, WebSearch | `web` | `web_fetch`, `web_search` | `webfetch`, `websearch` | `read_url_content`, `search_web` |
| `todo` | TodoWrite | `todo` | `todo` | `todowrite` | — |
| `agents` | `Agent(<spawns>)` | `agent` | `task` | `task` | `invoke_subagent`, `manage_subagents`, `define_subagent` |
| `skills` | Skill | top-level `skills` | `skill` | `skill` | — |
| `apple-docs` | `mcp__apple-docs` | `apple-docs/*` | `mcp_apple_docs_*` | `apple-docs_*` | `call_mcp_tool`, `list_resources`, `read_resource` |

`tools: all` with `deny:` gives every tool the session has except the denied ones (`tools: ["*"]`
on Copilot when `deny` is omitted). On macOS, Claude Code leaves Grep and Glob out of a session
that has Bash, so an agent with a shell searches with `grep` and `find`, which the guard allows.

The turn budget is Claude's `maxTurns`, OpenCode's `steps`, and a Budget section in the prompt on
every harness.

## Layout

```
agents/
  src/*.md                neutral sources — EDIT THESE
  tiers.json              tier -> per-harness model and effort (the cost dial)
  build.py                render src/ -> claude/ copilot/ codex/ vibe/ opencode/ agy/; --check verifies they are current
  claude/hooks/           hand-written: the read-only Bash guard
  claude/*.md             generated — do not edit
  copilot/*.agent.md      generated — do not edit
  codex/*.toml            generated — do not edit
  vibe/*.toml             generated — do not edit
  opencode/*.md           generated — do not edit
  agy/*/agent.md          generated — do not edit
  tests/                  tests for build.py and the guard
```

## Workflow

```bash
# edit a source or the tier map, then:
python3 agents/build.py                              # regenerate all six variants
python3 agents/build.py --check                      # exit 1 if a generated file is stale
python3 -m unittest discover -s agents/tests         # build and guard tests

# install.sh links the format-matching subdir into each detected harness:
./install.sh                                         # ~/.claude/agents -> agents/claude, etc.
```

To add an agent, create `src/<name>.md` with `name`, `tier`, `tools` (capabilities,
comma-separated), a `description` that says when to delegate to it, and the prompt body. Add
`max_turns`, `skills`, `spawns`, `effort`, `color`, or `background` as the job needs, then run
`build.py`. The header of `build.py` documents each key. Rules for writing the prompt are in
`docs/AUTHORING.md`, Agents.

## Sources

- Claude Code subagents: https://code.claude.com/docs/en/sub-agents
- Claude Code tools: https://code.claude.com/docs/en/tools-reference
- Claude models: https://platform.claude.com/docs/en/about-claude/models/overview
- Copilot custom agents: https://docs.github.com/en/copilot/reference/custom-agents-configuration
- Copilot CLI: https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference
- Codex subagents: https://learn.chatgpt.com/docs/agent-configuration/subagents
- Codex configuration: https://learn.chatgpt.com/docs/config-file/config-reference
- Mistral Vibe agents and TOML profiles: `~/.vibe/agents/*.toml` (`vibe/core/agents/models.py`)
- Google Antigravity (`agy`) subagents: `~/.gemini/config/agents/<name>/agent.md`
- OpenCode subagents: `~/.config/opencode/agents/<name>.md` (`opencode debug agents`)

