# Complete Resolution of RTA Open Problem #57 (`FORM-21223`)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--21223-informational.svg)](https://github.com/Okidoki9903/unsolved-science)
[![PR #5042](https://img.shields.io/badge/PR-%235042-brightgreen.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5042)

**Problem Statement (Franz Baader, 1993 — RTA List of Open Problems #57):**
> *Does there exist a semigroup theory (without constants in the equations) for which there is a reduced canonical term-rewriting system (with the right-hand side and subterms of the left in normal form) that is not length decreasing?*

**Answer:** **No.**

## Summary of Formalized Theorems (`RTA57.lean`)

All results are formalized from first principles in standalone pure Lean 4 (`leanprover/lean4:v4.36.0`, `Init`-only, zero external imports, zero custom axioms):

1. **Theorem A (`RTA57.assoc_trs_strictly_length_decreasing`):**
   For any terminating associative (modulo-$`A`$) word-rewriting system $`R`$ over non-empty variable words $`X^+`$ (finite or infinite, without constants), every rule $`l \to r \in R`$ is strictly length-decreasing: $`|l| > |r|`$.
2. **Theorem B (`RTA57.rta57_plain_trs_reduced` & `RTA57.rta57_plain_trs_structural`):**
   For any reduced canonical plain term-rewriting system $`R`$ over the semigroup signature $`\{\cdot\}`$ (finite or infinite, without constants) whose conversion relation satisfies associativity $`(x \cdot y) \cdot z \leftrightarrow^*_R x \cdot (y \cdot z)`$:
   - Every rule $`(l \to r) \in R`$ is length-non-increasing ($`|l| \ge |r|`$ and $`\mathrm{size}(l) \ge \mathrm{size}(r)`$).
   - Every rule $`(l \to r) \in R`$ other than an associativity rule ($`(x \cdot y) \cdot z \to x \cdot (y \cdot z)`$ or $`x \cdot (y \cdot z) \to (x \cdot y) \cdot z`$) is strictly length-decreasing ($`|l| > |r|`$ and $`\mathrm{size}(l) > \mathrm{size}(r)`$).
   - $`R`$ belongs to one of exactly four structural regimes: projection ($`|l|=2, |r|=1`$), bounded-length collapse ($`|l| > |r|, |r| \le 2`$), right-associated (containing $`(x \cdot y) \cdot z \to x \cdot (y \cdot z)`$), or left-associated (containing $`x \cdot (y \cdot z) \to (x \cdot y) \cdot z`$).
3. **Theorem C (`RTA57.rta57_plain_trs_right_reduced`):**
   Even if left-reducedness is dropped and only right-reducedness is assumed alongside canonicity and associativity, every rule $`(l \to r) \in R`$ still satisfies $`|l| \ge |r|`$.
4. **Theorem D (`RTA57.with_constants_length_increasing_witness` & `RTA57.non_assoc_length_increasing_witness`):**
   Both hypotheses ("without constants" and "semigroup theory / associativity") are strictly necessary:
   - With constants ($`a, b`$), $`ba \to abb`$ is terminating, right-reduced, and strictly length-increasing ($`2 < 3`$).
   - Without associativity, $`(x \cdot x) \cdot x \to x \cdot (x \cdot (x \cdot x))`$ over $`\{\cdot\}`$ (no constants) is reduced, canonical, and strictly length-increasing ($`3 < 4`$).

## Verification

Run the standalone verification script:

```bash
python verify_all.py
```

This compiles `RTA57.lean` with Lean 4 `v4.36.0`, checks `#print axioms` (only standard axioms `propext`, `Classical.choice`, `Quot.sound`), performs hygiene checks, and runs independent Python verification of the tightness witnesses.
