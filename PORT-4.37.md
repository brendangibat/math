# Port to Lean 4.37.0-rc1 and Mathlib 31ce06ea

This branch (`lean-4.37`) ports the Extended Riemann Hypothesis development of upstream
`openai/math` at revision `0a7d702ba75db81ba09de7600adeefcd637588c1` (Lean `v4.34.1`, Mathlib
`d13f23b7`) to **Lean `v4.37.0-rc1`** and **Mathlib `31ce06eaadf4a200c0e1407c5f10953cf606b8f8`**.
It is a fork for compatibility only; it is not endorsed by the upstream authors.
The LICENSE is unchanged (Apache-2.0).

## Scope

The port covers the import closure of two modules, which together expose the repository's
Extended Riemann Hypothesis results:

- `OAI.NumberTheory.ExtendedRiemannHypothesis.Main`
- `OAI.NumberTheory.ExtendedRiemannHypothesis.FormalConjectures`

That closure contains 1,081 modules under `lean/OAI`. The rest of the repository (other `OAI.*`
areas, `ComparatorChallenges`, and the many third-party packages that the upstream lakefile
pins for Lean 4.34.1) is **not** ported and is not built by this branch.

## Changes made (Apache-2.0 section 4(b): modified files carry notice)

Eighty-two commits on top of the upstream revision:

1. A build commit. `lean/lean-toolchain` is set to `leanprover/lean4:v4.37.0-rc1`. The upstream
   multi-package `lean/lakefile.lean` and `lean/lake-manifest.json` are replaced by a reduced
   `lean/lakefile.toml` and a new manifest that depend only on public Mathlib at
   `31ce06eaadf4a200c0e1407c5f10953cf606b8f8`
   (<https://github.com/leanprover-community/mathlib4>). The default target is the new
   `lean/ErhImport.lean`, which imports the two modules above.
2. Eighty-one patch commits, one per patch, named after the patch (`0001` to `1609`). Each
   changes exactly one module under `lean/OAI` with proof and API adaptations to the newer
   Lean and Mathlib: renamed or re-signed Mathlib lemmas, explicit function and measure
   arguments that elaboration now needs, wrapped absolute-value completions, and similar.

No theorem statement, definition or hypothesis was changed, weakened or removed, and no
`sorry`, `admit` or axiom was added. No heartbeat limit was raised.

## Verification

- All 1,081 modules in the closure build on Lean 4.37.0-rc1 with Mathlib 31ce06ea, and both
  roots and the `ErhImport` umbrella build.
- A transitive-axiom audit of all 37,826 declarations in those 1,081 modules finds only
  `propext`, `Classical.choice` and `Quot.sound` (no `sorryAx`, no custom axioms).
- The branch was also built from public sources only: `lake update mathlib` then `lake build`
  in `lean/` completed successfully (20,456 jobs, Mathlib from the public cache).
- The 1,081 `.lean` files under `lean/OAI` on this branch are byte-identical to the tree that
  was built and audited.

## Not done

- No comparison of elaborated statement types between Lean 4.34.1 and Lean 4.37 was run.
  Statement preservation rests on the proof-only nature of the diff and on successful
  elaboration of the unchanged statements.
- Modules outside the closure above are untouched and unverified.

## Reproduce

```sh
cd lean
lake exe cache get
lake build
```
