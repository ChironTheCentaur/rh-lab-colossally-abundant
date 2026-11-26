# Infinitely many colossally abundant numbers, in Lean 4 (formal-conjectures' statement)

Author: Sky ([@ChironTheCentaur](https://github.com/ChironTheCentaur)). Standalone package, 2026-11-26.

> **AI disclosure.** The Lean proofs and this package were written with AI assistance (Claude, by Anthropic), under
> the author's direction. The result is listed only because the Lean kernel checks it here and `#print axioms`
> shows nothing beyond Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## The theorem

Alaoglu and Erdős (1944, Trans. AMS 56, 448–469): there are infinitely many colossally abundant numbers.

```lean
def CAInfiniteFC.IsColossallyAbundant (n : ℕ) : Prop :=
  1 < n ∧ ∃ ε : ℝ, 0 < ε ∧
    ∀ k : ℕ, 1 < k →
      (σ 1 k : ℝ) / (k : ℝ) ^ (1 + ε) ≤ (σ 1 n : ℝ) / (n : ℝ) ^ (1 + ε)

theorem CAInfiniteFC.infinite_colossallyAbundant :
    {n : ℕ | IsColossallyAbundant n}.Infinite
```

The definition and the statement are, token for token, those of `ColossallyAbundantNumber.IsColossallyAbundant` and
`ColossallyAbundantNumber.infinite_colossallyAbundant` in google-deepmind/formal-conjectures
(`FormalConjectures/Wikipedia/ColossallyAbundantNumber.lean`, commit `ea8e3e19`, where the proof is `sorry`).
formal-conjectures is on another Lean toolchain, so the definition is copied (Apache-2.0, see `NOTICE`).
No hypothesis: no RH, no GRH.

Proof (`CAInfiniteFC/Main.lean`), with `f ε k = σ(k) / k^(1+ε)`:

1. `σ(k)/k ≤ 1 + log k`.
2. `f ε k ≤ (1 + 2/ε) / k^(ε/2)`, so `f ε k` is eventually below `f ε 2 > 0`, and `f ε` attains its maximum over
   `k > 1` (`exists_maximizer`).
3. Given `N`, `σ(k)/k ≤ A = 1 + log max(N,1)` for `1 ≤ k ≤ N`. Since `σ(n)/n` is unbounded
   (`LeanClassics.AbundancyUnbounded`), some `m` has `σ(m)/m = rA` with `r > 1`; at `ε = log r / (2 log m)`,
   `f ε m > A ≥ f ε k` for all `1 < k ≤ N`. So a maximizer at that `ε` exceeds `N`, and it is colossally abundant.

The mathematics is Alaoglu and Erdős's; the formal proof is ours.

## Other Lean proofs we know of (searched 2026-11-26)

| where | what it has |
|---|---|
| google-deepmind/formal-conjectures `ColossallyAbundantNumber.lean` | the statement, proof `sorry`, no `formal_proof` link |
| kimihiro64/Robin1984 `Robin1984/ColossallyAbundant/CAProfile.lean` | a colossally abundant number exists for each ε > 0 (own definition); no infinitude theorem |
| this package | formal-conjectures' exact statement, proved |

Searched by GitHub code search (default branches only) and formal-conjectures' PR list. "None found" is a search
result with those limits, not proof that nothing exists.

## What is in the package

The import closure of the result, 3 modules (328 lines of Lean) under their original module names.
Only Mathlib (pinned at `56a005855ea17e0b0958f73ec801ae140b0a1679`) is fetched at build time. Source commit: `06c5aaff08191a9f944c8e75ff7dcee2bdbb43fa`.

## Verify it

```
python3 check.py
```

It runs `lake exe cache get` and `lake build` (every module), then:

* `AxiomAudit.lean`: 10 `#print axioms` lines. PASS needs every one to report only standard axioms, and the
  set of reported names to equal the set listed.
* `PlantedSorry.lean`: a planted `sorry` that the audit must report as `sorryAx`, so the audit is shown able to fail.
* `controls/CAInfiniteFCPlant.lean`: two false statements (only finitely many; a minimizer for a maximizer) that must
  fail at exactly lines 6 and 10, beside the true statement and formal-conjectures' own `2 is CA` / `3 is not CA`
  examples, which must compile (so the copied definition is neither empty nor everything).
* `MANIFEST.sha256`: every checked file hashes to the shipped bytes.

It writes `CHECK_RESULT.json` and exits 0 only on PASS.

On Windows, clone with `git clone -c core.autocrlf=false ...` when checking a pinned older commit; `main` carries a .gitattributes that keeps exact bytes.

Statement fidelity against formal-conjectures itself (needs a clone of it):

```
git clone https://github.com/google-deepmind/formal-conjectures FC
git -C FC checkout ea8e3e198ded6fc73efb7f5653b74b28ac4ae1a8
python3 -I controls/ca_infinite_fc_fidelity.py FC --self-test
```
