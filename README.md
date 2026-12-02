# Erdős Problem 55 in Lean 4: Ramsey-complete sequences (Conlon–Fox–Pham)

A complete Lean 4 / Mathlib formalization of Theorem 1.1 of
D. Conlon, J. Fox and H. T. Pham, *Subset sums, completeness and colorings*
([arXiv:2104.14766](https://arxiv.org/abs/2104.14766)). This theorem resolves the
Burr–Erdős problems on Ramsey-complete sequences
([Erdős Problem 55](https://www.erdosproblems.com/55);
Justin Sun Prize catalog entries JSP-000076 and JSP-000077).

A set `A ⊆ ℕ` is **r-Ramsey complete** if, for every coloring of ℕ with `r` colors,
every sufficiently large integer is a sum of distinct elements of `A` that all have
the same color. The theorem shows the sparsest such sets have counting function of
order `r · (log n)²`.

## Main results

In `Erdos55.lean`:

```lean
def RamseyComplete (r : ℕ) (A : Set ℕ) : Prop :=
  ∀ χ : ℕ → Fin r, ∃ n0, ∀ n ≥ n0, ∃ i : Fin r, ∃ T : Finset ℕ,
    (↑T ⊆ A) ∧ (∀ t ∈ T, χ t = i) ∧ T.sum id = n

theorem cfp_theorem_1_1 :
    (∃ C : ℕ, ∀ r : ℕ, 2 ≤ r → ∃ A : Set ℕ, RamseyComplete r A ∧
      ∀ n, ((Finset.range (n + 1)).filter (fun s => s ∈ A)).card ≤ C * r * (Nat.log 2 n) ^ 2) ∧
    (∃ c : ℝ, 0 < c ∧ ∀ r : ℕ, 2 ≤ r → ∀ A : Set ℕ,
      (∃ n0, ∀ n ≥ n0, (((Finset.Icc 1 n).filter (· ∈ A)).card : ℝ) ≤ c * r * (Nat.log 2 n : ℝ) ^ 2) →
      ¬ RamseyComplete r A)
```

- **Upper bound:** for every `r ≥ 2` there is an r-Ramsey complete set `A` with
  `|A ∩ [0, n]| ≤ C · r · ⌊log₂ n⌋²` for all `n` (the proof uses `C = 24576`).
- **Lower bound:** there is an absolute `c > 0` (the proof uses `c = 2⁻²⁴`) such that
  no set with `|A ∩ [1, n]| ≤ c · r · ⌊log₂ n⌋²` for all large `n` is r-Ramsey complete.

`cfp_theorem_1_1_real` states the same result with the natural logarithm `Real.log`
(with `C = 73728` and `c = 2⁻²⁵`).

## Axioms

```
#print axioms cfp_theorem_1_1
-- 'cfp_theorem_1_1' depends on axioms: [propext, Classical.choice, Quot.sound]
#print axioms cfp_theorem_1_1_real
-- 'cfp_theorem_1_1_real' depends on axioms: [propext, Classical.choice, Quot.sound]
```

These are Lean's three standard axioms. The file contains no `sorry`, `admit`,
`axiom` declarations, `native_decide`, `implemented_by`, `unsafe` or `opaque`.

## Building

You need [elan](https://github.com/leanprover/elan) (the Lean version manager).

```bash
git clone https://github.com/ojrad13o/erdos-55-ramsey-complete-lean.git
cd erdos-55-ramsey-complete-lean
lake exe cache get        # download prebuilt Mathlib
lake build                # check Erdos55.lean
lake env lean Check.lean  # print the axioms of the main theorems
```

Pinned versions: Lean `v4.37.0-rc1` (`lean-toolchain`) and Mathlib commit
`d4b51dd69405cb20aa3911863691c93959225bc7` (`lakefile.toml`, `lake-manifest.json`).
GitHub Actions builds the project and runs the axiom check on every push
(`.github/workflows/lean_action_ci.yml`).

## Verification status

The full file was checked on [live.lean-lang.org](https://live.lean-lang.org)
(Lean v4.37.0-rc1 with Mathlib master) on 2026-12-01 with 0 errors and the axioms
shown. The Mathlib pin above is the commit in that site's project manifest as of
2026-11-27; if the first build fails on a Mathlib API change, bump the pin.
It has not yet been built locally with `lake`; the first GitHub Actions run
provides that check.

## Third-party code

`Erdos55.lean` includes a copy of the stabilizer and Kneser's theorem files from
[YaelDillies/MiscYD](https://github.com/YaelDillies/MiscYD) (commit `f2f1d413`),
© 2023 Mantas Bakšys and Yaël Dillies, Apache 2.0. Their copyright notice is kept
in place. Changes: `module`/`public import` lines removed and `public section` changed to
`section` so it compiles inside one file.

## Prior work

An independent Lean formalization of the same theorem exists in
[plby/lean-proofs](https://github.com/plby/lean-proofs/blob/main/src/latest/ErdosProblems/Erdos55.lean)
(added 2026-08-17). This repository was developed separately and does not use it.

## Authors

- Mathematics: David Conlon, Jacob Fox, Huy Tuan Pham.
- Formalization: Jaden Radcliff and Claude (Anthropic). The Lean proof was generated
  by Claude, an AI model, and checked by the Lean kernel.

## License

Apache 2.0. See `LICENSE`.
