# Formal Verification & Algorithm Checking

Use this reference when a claim about an algorithm must hold for every input, not only the inputs a test tried: a
selection that must not lose a case (test selection, cache invalidation, slicing, pruning), a closure or fixpoint, a
protocol or state machine with interleavings, or a decision procedure whose verdict is relied on. The methods are
prover-agnostic; the examples use Lean 4 (proofs) and TLA+/TLC (model checking), which cover most needs.

## 1. Decide what needs a proof

- **Prove the rule a decision rests on, not the program.** Model the part whose wrongness is silent: a test left out,
  an entry kept stale, a state reached that should not be. Leave out what tests, types, or the compiler already catch.
- **Pick the method by the question.**

| Question | Method |
|---|---|
| Every input, an inductive argument (closure, selection, ordering, verdict) | Proof assistant (Lean 4, Rocq) |
| Every interleaving of a bounded system (protocol, retry, lock, reentrancy) | Model checker (TLA+/TLC, Alloy) |
| Code against a proved model, on many inputs | Differential random testing |
| Properties of code with no model | Property-based testing |

- **Write the issue first.** State, in one sentence each, the fault the proof rules out and the outcome it guarantees
  ("narrowing never loses a kill the full run makes"). A proof that does not state the fault it prevents is not
  reviewable.

## 2. Write statements a reviewer can check

- **Executable model, readable statement.** Write the algorithm as a definition the prover can run (`def close …`),
  mirroring the code's structure round for round, and state the theorem about that definition. A reviewer reads the
  statement; the kernel checks the proof.
- **Name every hypothesis and say what in the system provides it.** For each assumption (`Inert`, `Isolated`, "the
  graph has every edge"), write which code, configuration, or environment makes it true, and what happens when it is
  false. A hypothesis no code provides is a gap: close it in code (a control run, a check) or report it.
- **Separate soundness from exactness.** Prove what holds unconditionally (no lost case) apart from what needs an extra
  hypothesis (the narrowed result equals the full one). Ship the sound behavior; document the exact one.
- **Over-approximate unknowns, and prove monotonicity.** Where the input is incomplete (unparsed config, dynamic
  dispatch), add edges or cases rather than drop them, and prove that more input never shrinks the result. Where even
  that cannot be done, detect it and fall back to the unnarrowed behavior with a reported reason.
- **Rule out vacuity.** For every theorem with hypotheses, add a concrete example where all hypotheses hold and the
  conclusion is non-trivial (a kill exists, a node is reached). For a model checker, keep a `buggy` configuration that
  reproduces the fault and must fail: a model that cannot fail proves nothing.

## 3. Keep the trusted base small

- **No admitted steps.** Zero `sorry`/`admit`/`Admitted`/`axiom` declarations. Build with warnings as errors.
- **Audit axioms.** Pin `#print axioms` (Lean) or `Print Assumptions` (Rocq) for every headline theorem in a checked
  file, so a new axiom or an admitted lemma changes the output and fails the build. Lean's standard set is `propext`,
  `Classical.choice`, `Quot.sound`.
- **Replay the kernel.** Re-check compiled proofs independently of the elaborator (`lake env leanchecker <Module>` with
  Lean ≥ 4.28).
- **Pin the toolchain** (`lean-toolchain`, TLA+ tools version) and prefer the core library: every library is trusted
  code.

## 4. Tie the proof to the code

A proof about a model says nothing about code that drifts from it. Use all three links:

1. **Citations both ways, checked.** Each theorem names the code that realizes it; that code's documentation cites the
   theorem by its qualified name. Keep the mapping in one machine-readable file and check in CI that every name and
   every symbol exists and that each side cites the other.
2. **Differential testing against the proved model.** Compile the proved definition to an executable, generate inputs
   deterministically (seeded), commit the vectors, and test the production function against them. CI regenerates the
   vectors from the proofs and fails on a difference.
3. **Model-shaped code.** Keep the production function close to the model (same rounds, same fallbacks), so a reviewer
   can match them line by line; comment the correspondence where it is not obvious.

A change to a cited function or to a theorem's statement requires re-reading the other side.

## 5. Gate it in CI

Order: build proofs (`--wfail`) → kernel replay → axiom audit → vectors current → citations checked → production tests
(differential). Run the proof job on changes to the proofs, the cited code, the vectors, and the lockfile.

## 6. Report it honestly

- Document what is proved, what is assumed, and what is out of scope (dynamic loading, the compiler, the OS), in a
  page next to the code (`docs/proofs.md`), with a table: theorem · statement · code.
- Never say "verified" for code: say what was proved about which model, and how the code is tied to it.

## Sources

- Disselkoen et al., *How We Built Cedar: A Verification-Guided Approach*, FSE 2024 (arXiv:2407.01688): executable Lean
  models, proofs, differential random testing of production code.
- Ringer et al., *QED at Large: A Survey of Engineering of Formally Verified Software* (arXiv:2003.06458).
- Lean `leanchecker` (formerly lean4checker); Lean's `#print axioms`; Lamport, *Specifying Systems* (TLA+/TLC).
