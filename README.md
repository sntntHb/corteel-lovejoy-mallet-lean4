# Exact Formal Power Series Resolution of Kanade–Kurşungöz–Russell (2017) Open Problems in Lean 4

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234849-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4849)
[![Verify Lean 4](https://github.com/sntntHb/corteel-lovejoy-mallet-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/corteel-lovejoy-mallet-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076047.svg)](https://doi.org/10.5281/zenodo.25076047)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) complete resolution of **Open Problem 1** (Section 2, p. 11) and **Open Problem 2** (Section 3, p. 20) from Shashank Kanade, Kağan Kurşungöz, and Matthew Russell, *An open problem of Corteel, Lovejoy, and Mallet* (Springer Proc. Math. Stat. 221, 2017, pp. 343–370; `FORM-21946`).

## Main Theorems

Over exact formal power series $\mathbb Z[[q, y]][[x]]$:

1. **Open Problem 1 (`CorteelLovejoyMallet.H_k0d_s_lead_coeff`, `H_k0d_s_eq_zero_iff`):** For all $k \ge d \ge 1$ and $1 \le s < d$, the exact leading $x$-coefficient satisfies

$$
(1 - q^d) \cdot [x^{k+1-d}] H_{k,0,d}^s(y; xq; q) = (1 + y)\big(q^{2k+2-2d+s} - q^{2k+2-d-s}\big),
$$

   and hence $H_{k,0,d}^s(y; xq; q) = 0 \iff 2s \equiv 0 \pmod d$ for all $k \ge d \ge 1$ and $0 \le s < d$.

2. **Open Problem 2 — Term-by-Term & Full-Series Necessity (`Delta_n_all_zero_iff`, `Q1_minus_Qks_lead_coeff`, `Q1_eq_Qk_s0_iff`, `Q1_eq_Qks_all_iff`):**
   - For all $d \ge 1$ and $0 \le s < d$, $(\forall n \ge 0,\; \Delta_n(d, s) = 0) \iff (d = 1 \lor d = 2)$ (with $\Delta_1(d, s) \ne 0$ for every $d \ge 3$ and every $0 \le s < d$).
   - For all $k \ge d \ge 1$ and $s + 1 < d$,

$$
(1 - q^d) \cdot [x^{k+1-d}]\big(Q_1^s(x) - Q_{k-s}^0(xq)\big) = (1 + y)\big(q^{2k+3-2d+s} - q^{2k+1-d-s}\big),
$$

   yielding $Q_1^0(x) = Q_k^0(xq) \iff (\forall s < d,\; Q_1^s(x) = Q_{k-s}^0(xq)) \iff (d = 1 \lor d = 2)$.

3. **Necessity for Theorem 2.1 & Corollary 2.1 (`theorem21_necessity`, `corollary21_necessity`):** Coincidence with the paper's functional equations (2.1)–(2.2) or (3.6) forces $d \in \{1, 2\}$, proving sufficiency is also necessary.

## Files

- [`CorteelLovejoyMallet.lean`](CorteelLovejoyMallet.lean) — 1,410-line standalone pure Lean 4 (`Init`-only) formalization (all 7 main theorems audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier checking 55 triples for Theorem 1, 36 pairs for Theorem 2a, 20 pairs for Theorem 2b/2c, and Lean hygiene.
- [`REPORT.md`](REPORT.md) — full literature audit through Dec 2026, proofs, and axiom audit.

## Verification

```bash
lean CorteelLovejoyMallet.lean
python3 verify_all.py
```
