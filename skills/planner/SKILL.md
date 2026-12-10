---
name: planner
description: >
  Planning and task decomposition for multi-step engineering work: framing goals,
  splitting work into vertical slices with clear dependencies, coordinating
  parallel work without build contention, and requesting optional second-opinion
  analyses from other installed AI CLIs. Use when a task spans multiple files,
  modules, or architectural decisions and benefits from an explicit plan before
  editing.
---

# Planner

Plan non-trivial engineering work cleanly, then execute directly in the main loop—using subagents only where parallel exploration, isolated context, or an independent review/verification boundary genuinely pays off.

## When to plan vs. just do it

- **Direct execution (no plan ceremony):** single-file fixes, narrow bugs, routine refactors, or clearly specified tasks. Read the relevant code, make the change, verify, and report.
- **Short plan before edits:** multi-file features, cross-module refactors, or tasks with architectural trade-offs or ambiguity. Confirm real decisions with the user, then execute.
- **Deep plan / roadmap:** migrations, greenfield subsystems, or multi-PR efforts. Decompose into vertical slices where every slice builds, passes tests, and delivers observable value.

## Planning principles

1. **Read before planning.** Inspect the actual codebase, existing conventions, version floors, and tests before proposing interfaces or file paths. Never invent symbol names or APIs.
2. **Decompose into vertical slices.** Prefer end-to-end slices (API + implementation + test) over horizontal layers (all models, then all views, then all tests). Each slice should be independently verifiable and reviewable (~15 minutes of diff).
3. **Order by risk and dependencies.** Tackle uncertain interfaces, data models, and migration boundaries first so surprises surface early. State explicit dependencies between slices.
4. **State concrete verification per slice.** Name the exact command, test target, or check that proves each slice works—and note what cannot be verified locally.
5. **Respect machine and build concurrency.** Never run overlapping heavy builds or test suites (e.g., `swift build`, `xcodebuild`, `cargo build`) on the same checkout or shared build cache. Run one build/test at a time, or serialize verification after parallel read-only exploration.

## When to use subagents vs. staying in one loop

Prefer one main agent loop with on-demand skills for sequential implementation work: it preserves full context and avoids lossy handoffs. Delegate only when one of these applies:

- **Wide parallel read-only search (`scout`):** mapping unfamiliar subsystems or answering independent locating questions without filling the main context.
- **External primary-source lookup (`researcher`):** gathering cited facts from official docs, specs, or changelogs in isolation.
- **Independent review (`code-reviewer`):** defect-first read-only review of a finished diff.
- **Adversarial verification (`verifier`):** reproducing a defect or confirming a fix/benchmark with fresh command output.

When launching subagents, give each a self-contained brief (task, exact scope/paths, constraints, and what counts as done) so it never has to guess.

## Optional second-opinion brokering

When the user asks for a second opinion from other installed AI CLIs (or on a high-stakes design decision), use `scripts/request_opinions.py`:

```bash
python3 scripts/request_opinions.py --prompt "Review this architecture..." --tools claude,codex
```

Synthesize consensus, disagreements, and blind spots without blindly adopting any single model's recommendation.

## References

Load only when relevant:
- `references/task-guidelines.md` — vertical slicing and dependency decomposition
- `references/orchestration-patterns.md` — parallel read-only fan-out and build serialization
- `references/second-opinion/` — cross-CLI second-opinion synthesis
