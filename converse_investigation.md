# CPP Proof Investigation

## Status: RESOLVED — Condition A alone proves CPP

**Date:** 2026-03-01

---

## The Key Insight

**Condition A alone is sufficient to prove CPP.** Conditions (i) and (ii) are
not needed for this implication.

### Proof (complete, elementary)

**Claim:** If F: 2^V → R satisfies Condition A, then F satisfies CPP.

**Condition A states:** For every S ⊆ V,
  F(S) ≤ Σ_ℓ F(B_ℓ)
where B_1,...,B_m are the maximal consecutive blocks of S in the priority ordering.

**Proof of CPP:**

Let {S_1,...,S_k} be any partition of V.

For each j, let {B_{j,1},...,B_{j,m_j}} be the maximal consecutive blocks of S_j.
By Condition A:
  F(S_j) ≤ Σ_ℓ F(B_{j,ℓ})

Summing over all j:
  Σ_j F(S_j) ≤ Σ_{j,ℓ} F(B_{j,ℓ})

Now, the collection B := {B_{j,ℓ} : all j, ℓ} is a consecutive partition of V:

1. Covers V: Each B_{j,ℓ} covers part of S_j; blocks partition S_j;
   parts S_j partition V. So B covers V.
2. Pairwise disjoint: Blocks within S_j are disjoint by construction;
   blocks from distinct parts are disjoint since parts are disjoint.
3. Each block is consecutive: By definition of maximal consecutive block.

Therefore:
  Σ_{j,ℓ} F(B_{j,ℓ}) = score(B) ≤ max_{consecutive P'} score(P')

Combining: Σ_j F(S_j) ≤ max_{consecutive P'} score(P'). QED.

---

## What Was Tried Before (and Why It Was Unnecessary)

- Exchange/decrossing argument: The idea was to show F(S_a') + F(S_b') ≥
  F(S_a) + F(S_b) for a decrossing move, reducing to CPP by finite steps.
  This would work but is more complex. The Condition A argument is simpler.

- Sub-boundary route (★): Had a counterexample. Proved too much.

---

## Implications

- CPP is proven directly from Condition A alone.
- Conditions (i) and (ii) are NOT needed for CPP itself.
- They may be needed to establish Condition A in application contexts,
  or for other structural properties in Theorem 2.
- LaTeX proof added to main paper just before \bibliographystyle.
