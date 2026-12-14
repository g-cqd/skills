# Agent Harness

A vendor-neutral set of **Agent Skills**, **4 lean subagents**, and one concise **working-agreements file (`AGENTS.md`)** for AI coding harnesses: Claude Code, GitHub Copilot (VS Code, CLI, SDK, Cloud Agent), OpenAI Codex, Mistral Vibe, Google Antigravity (`agy`), OpenCode, Pi, and Ask. One source, linked into each harness installed on the machine.

- **Skills** load domain depth on demand when a task matches them (progressive disclosure): Swift/Apple APIs load `apple-docs`, end-to-end engineering loads `software-engineering`, Xcode workflows load `xcode`.
- **Subagents** handle the four boundaries where context isolation, parallel fan-out, or read-only independence pays off (`scout`, `researcher`, `code-reviewer`, `verifier`), each on a cost-matched model tier; sequential coding stays in the main agent loop.
- **`AGENTS.md`** is a short (~30-line) set of cross-repo working agreements: truth and verification, scope and restraint, security and repository hygiene, and progressive disclosure.

## Requirements

- macOS or Linux, with `bash` and Python 3.9 or later. The install script and build script use only the Python standard library. `agents/tests` needs Python 3.11+ (`tomllib`), and `skills/skill-creator/scripts/quick_validate.py` needs `pyyaml`.
- At least one supported harness. `install.sh` links into each one whose home directory exists on disk (or those named in `--harnesses`).
- `git`, to fetch submodule skills (`third_party/SKILLS`). A download without git skips them and says so.
- For the Xcode skill pack: a Mac with Xcode 27.1 or later. Elsewhere `install.sh` skips the pack and says so.

## Quick start

```bash
git clone https://github.com/g-cqd/skills.git && cd skills
./install.sh --dry-run          # show what would be fetched, exported, and linked; change nothing
./install.sh --profile minimal  # recommended: 6 high-signal core skills from profiles/minimal.txt
./install.sh                    # full catalog: all 22 skills + submodules + Xcode pack
./install.sh --uninstall        # remove only the symlinks created by this script
```

`--skip-submodules`, `--skip-xcode`, `--skip-third-party`, and `--skip-private` omit submodule skills, the Xcode pack, both, or an optional gitignored `private/` overlay. Use `--extra-skills DIR` (repeatable) or `AGENT_HARNESS_EXTRA_SKILLS=dir1:dir2` to link private or organization-specific skills without modifying this public repository. Use `--harnesses claude,copilot,codex,vibe,agy,opencode,pi` to target specific harnesses.

Re-run `./install.sh` after `git pull`.

## What's in here

| Piece | What it is |
|---|---|
| `AGENTS.md` | Short, vendor-neutral working agreements loaded across harnesses (`CLAUDE.md` is a symlink to it). Repository-level `AGENTS.md` and task-specific skills take precedence. |
| `instructions/` | Harness-specific additions appended to `AGENTS.md` only for that harness (`codex.md`: current GA Codex model preference). |
| `skills/` | 22 Agent Skills (including the unified `software-engineering` skill). Full catalog below. |
| `profiles/` | Named install subsets (`profiles/minimal.txt` — 6 substantial, non-overlapping core skills via `--profile minimal`). |
| `agents/` | 4 lean subagents (`scout`, `researcher`, `code-reviewer`, `verifier`) built from neutral sources in `agents/src/` into six harness formats. |
| `third_party/` | Git submodule (`morluto/rea` for `reverse-engineer-anything`). `third_party/SKILLS` lists sparse-checked-out skill directories. |
| `install.sh` | Fetches submodule skills, exports the Xcode skill pack (as reference material), runs `agents/build.py`, and links everything into detected harnesses. |
| `docs/` | `AUTHORING.md` (how to write a skill or an agent). |

## Skills

**Recommended minimal profile (`./install.sh --profile minimal`):** installs the 6 non-overlapping skills in `profiles/minimal.txt` (`software-engineering`, `apple-docs`, `project-conventions`, `xcode`, `work-docs`, `skill-creator`) to maximize trigger accuracy and keep skill listings within context budgets.

Full catalog (22 skills):

| Group | Skills |
|---|---|
| Unified A-to-Z | `software-engineering` (end-to-end engineering standard: framing, design, Swift/Apple, testing, debugging, review, simplification, performance/memory/energy, security hardening, CI/CD, releases) |
| Plan and deliver | `planner` (vertical slicing, dependency ordering, build concurrency, optional second-opinion brokering), `engineering-practices`, `project-conventions`, `simplification`, `work-docs` |
| Review and verify | `code-review`, `debugging`, `testing`, `performance-engineering`, `algorithms` |
| Security and memory | `secure-coding` (reviews and structured audits with coverage ledger + validator), `memory-safety`, `pentest` |
| Swift and Apple platforms | `swift`, `swiftui`, `apple-platforms`, `apple-docs` (MCP + CLI + SDK interfaces), `xcode` |
| Systems and graphics | `system-architect`, `graphics` |
| Authoring | `skill-creator` (cross-harness Agent Skills authoring and `quick_validate.py`) |

Two external sets arrive at install time and are not stored in this repository:

| Set | Skills | Source |
|---|---|---|
| Reverse engineering | `reverse-engineer-anything`: evidence-first analysis of shipped apps and binaries with REA | [morluto/rea](https://github.com/morluto/rea), git submodule |
| Xcode skill pack (reference material, not linked as separate skills) | `swiftui-specialist`, `swiftui-whats-new-27`, `building-document-based-swiftui-applications`, `app-intents-specialist`, `app-intents-whats-new-27`, `app-resizability`, `adopt-c-bounds-safety`, `audit-xcode-security-settings`, `device-interaction`, `modernize-tests` | Apple, exported from Xcode 27.1+ into `~/.agent-harness/xcode-skills/` |

Owning skills (`swiftui`, `apple-platforms`, `memory-safety`, `testing`, `xcode`) read the exported Xcode pack by path so pack skills never compete with their owners. See `THIRD-PARTY-NOTICES.md` for licenses.

## Subagents and cost

Sequential coding, testing, debugging, documentation, and commits stay in the **main agent loop** with on-demand skills—avoiding cold-start re-reads and lossy handoffs. Subagents are reserved for the four roles where context isolation, parallel fan-out, or read-only independence clearly pays off:

| Agent | Tier | Budget | Job |
|---|---|---|---|
| `scout` | micro | 40 turns | Fast parallel read-only codebase reconnaissance without filling main context |
| `researcher` | standard | 60 turns | Cited primary-source lookups across docs, specs, and release notes |
| `code-reviewer` | reasoning | — | Independent defect-first read-only review (correctness, security, tests, architecture) |
| `verifier` | reasoning | 60 turns | Adversarial reproduction and fresh verification of finished claims (never edits repo files) |

**`agents/tiers.json`** maps the five tiers to each harness's ordered `models` fallback list and reasoning effort (Claude Code / Copilot / Codex shown):

```
micro      haiku -> claude-haiku-5-5 -> sonnet (low)         / Claude Haiku 5.5, Gemini 3.8 Flash, GPT-6 Luna, MAI Code 2 Flash (low)   / gpt-6-luna -> gpt-5.6-luna -> gpt-5.3-codex (low)
economy    sonnet -> claude-sonnet-5-5 -> haiku (low)        / Claude Sonnet 5.5, GPT-6.1 Sol, Gemini 4 Neon, MAI Code 2 (low)          / gpt-6.1-sol -> gpt-6-sol -> gpt-5.3-codex (low)
standard   sonnet -> claude-sonnet-5-5 -> opus (medium)      / Claude Sonnet 5.5, GPT-6.2 Sol, Gemini 4 Neon, MAI Code 2 (medium)       / gpt-6.2-sol -> gpt-6.1-sol -> gpt-5.3-codex (medium)
reasoning  opus -> claude-opus-5-5 -> sonnet (high)          / Claude Opus 5.5, GPT-6.2 Astra, Gemini 4 Carbon, Claude Sonnet 5.5 (high) / gpt-6.2-astra -> gpt-6.1-terra -> gpt-6-astra -> gpt-5.3-codex (high)
frontier   claude-fable-5-2 -> opus (max)                    / Claude Fable 5.2, Claude Opus 5.5, GPT-6.2 Astra (max)                   / gpt-6.2-astra -> gpt-6.1-terra -> gpt-5.3-codex (xhigh)  [on-demand only]
```

Re-audit `agents/tiers.json` quarterly: edit the IDs and run `python3 agents/build.py`. See `agents/README.md` for full tool, permission, and model mappings across all six formats.

## Cross-harness compatibility

One neutral agent source (`agents/src/<name>.md`) renders six harness-native formats, and `install.sh` links skills, agents, and `AGENTS.md` into every detected harness:

| Harness | Skills | Agents | Instruction file |
|---|---|---|---|
| Claude Code | `~/.claude/skills/` | `~/.claude/agents/<name>.md` | `~/.claude/CLAUDE.md` |
| GitHub Copilot (VS Code / CLI / SDK) | `~/.copilot/skills/` | `~/.copilot/agents/<name>.agent.md` | `~/.copilot/AGENTS.md` |
| OpenAI Codex | `~/.codex/skills/` | `~/.codex/agents/<name>.toml` | `~/.codex/AGENTS.md` |
| Mistral Vibe | `~/.vibe/skills/` | `~/.vibe/agents/<name>.toml` | `~/.vibe/AGENTS.md` |
| Google Antigravity (`agy`) | `~/.gemini/config/skills/` | `~/.gemini/config/agents/<name>/agent.md` | `~/.gemini/AGENTS.md` |
| OpenCode | `~/.config/opencode/skills/` | `~/.config/opencode/agents/<name>.md` | `~/.config/opencode/AGENTS.md` |
| Pi | `~/.pi/agent/skills/` | — | `~/.pi/agent/AGENTS.md` |
| Shared Agent Skills / Ask | `~/.agents/skills/` | Reads all 6 formats above natively | `~/.agents/AGENTS.md` |

`agents/build.py` emits each harness's native schema: Claude Code (`tools`, `disallowedTools`, `effort`, `skills`, `maxTurns`, read-only Bash hook), Copilot (`model` fallback array, `reasoning-effort`, `tools` aliases or `["*"]`, top-level `skills`, 30,000-char prompt guard), Codex (`model`, `model_reasoning_effort`, `sandbox_mode`, `developer_instructions`), Vibe (`safety`, `enabled_tools`/`disabled_tools`, `instructions`), OpenCode (`mode: subagent`, `steps`, `permission` map), and Antigravity (`subagent: true`, `tools`, `inheritMcp`).

## How the install works

`install.sh` builds a canonical root (`~/.agent-harness/`; override with `AGENT_HARNESS_ROOT`) holding `AGENTS.md`, `CLAUDE.md`, `skills/`, `agents/<fmt>/`, and `xcode-skills/`:

1. **Skills & profile selection.** Links every skill in `skills/` (or only those in `profiles/<name>.txt` when `--profile` is passed, pruning repo-owned links outside the profile).
2. **Submodule skills.** Sparse-checks out each entry in `third_party/SKILLS` shallow (`--depth 1`).
3. **Xcode skill pack.** Runs `xcrun mcpbridge run-agent skills export` into `~/.agent-harness/xcode-skills/` (120 s timeout; keeps the previous export on failure) without linking pack skills into `skills/`.
4. **Harness linking.** Links into every harness whose home directory exists on disk (or those listed in `--harnesses`), plus `~/.agents/` when present. Existing real files are backed up (`<name>.bak` or `~/.agent-harness/backups/`); user-owned skills are untouched; running twice is idempotent.

## Structure

```
AGENTS.md            working agreements (CLAUDE.md -> AGENTS.md)
instructions/        per-harness additions to AGENTS.md (codex.md)
install.sh           idempotent linker with --profile and --harnesses
profiles/            named skill profiles (minimal.txt)
skills/<skill>/      Agent Skills (SKILL.md, references/, evals/, scripts/)
third_party/         submodule skills (morluto/rea) and SKILLS manifest
agents/
  src/<name>.md      neutral agent sources (edit these)
  tiers.json         tier -> per-harness model fallbacks and effort
  build.py           renders src/ -> 6 harness formats; --check verifies them
  claude/hooks/      hand-written read-only Bash guard
  claude/  copilot/  codex/  vibe/  opencode/  agy/    generated outputs
  tests/             tests for build.py and the guard
tests/               tests for install.sh
docs/                AUTHORING.md
```

## Portability

Every skill in this repository is project-agnostic: no project identifiers, ticket keys, in-house macros, or private names. Where a convention belongs to a repository, `project-conventions` detects it from the repo itself and repository-level `AGENTS.md` / `CLAUDE.md` takes precedence.

## Tests

Run from the repository root (CI runs the same commands in `.github/workflows/ci.yml`):

```bash
python3 agents/build.py --check
python3 -m unittest discover -s tests
python3 -m unittest discover -s agents/tests
python3 -m unittest discover -s skills/simplification/scripts/tests
python3 -m unittest discover -s skills/secure-coding/scripts/tests
for skill in skills/*; do python3 skills/skill-creator/scripts/quick_validate.py "$skill" || exit 1; done
```

## Contributing

Read `CONTRIBUTING.md` first, then `docs/AUTHORING.md`. To add a skill, create `skills/<name>/SKILL.md`; to add or edit an agent, edit `agents/src/<name>.md` and run `python3 agents/build.py`.

## License

MIT — see `LICENSE` and `THIRD-PARTY-NOTICES.md`. To report a security issue, see `SECURITY.md`.
