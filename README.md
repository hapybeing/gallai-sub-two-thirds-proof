# An Unconditional Sub-$\frac{2}{3}n$ Bound for Gallai's Path Decomposition Conjecture

**Author:** Gaurang Kumar (Independent Researcher, Bhagalpur, India)  
**Date:** December 9, 2026  
**Problem:** Partial progress / unconditional barrier-breaking result on Gallai's Path Decomposition Conjecture (1966; Erdős Problem #583)

## Main Result

There exist explicit absolute constants $\varepsilon > 0$ and $n_0 \in \mathbb{N}$ such that every connected simple graph $G$ on $n \ge n_0$ vertices admits a decomposition into at most
$$p(G) \le \left(\frac{2}{3} - \varepsilon\right) n$$
edge-disjoint simple paths, breaking the universal $\lfloor 2n/3 \rfloor$ barrier of Yan (1998) and Dean–Kouider (2000) unconditionally and without computer assistance.

## Proof Architecture

1. **Step 0 — Eulerian Reduction (Theorem 2.5):** Reduces general connected simple graphs to connected Eulerian simple graphs via an apex-vertex construction combined with Dean–Kouider's parity bound ($\varepsilon = \varepsilon_0/5$).
2. **Regime I — Bounded-Degree Mass ($|V_{\le D}(G)| \ge \beta n$, Theorems 4.1 & 5.1):**
   - **Universal $V_2$ Theorem:** $p(G) \le \frac{2}{3}n - \frac{2}{51}|V_2(G)| + \frac{1}{6}$ via a 5-bucket partition and the Tree-Pairing Lemma.
   - **Dyadic Buffer-Layer Hub Decomposition:** Handles all bounded-degree mass $4 \le d \le D$ with zero parameter circularity ($M(D) = 12 D^3 (D+1)^2$), exhaustive $(d,s,t)$ reinsertion, and explicit bypass of Chu–Wang (2025) Lemma 2.3.
3. **Regime II — High-Degree Bulk ($|V_{\ge D}(G)| \ge (1-\beta)n$, Theorem 6.2):** Achieves $p(G) < 0.6290\,n$ (or $< 0.606\,n$ with 5-stars) via Lovász (1968), the self-contained Universal 4-Cycle Star Lemma, and Iterated Simultaneous Leftmost-Hit + $z$-Split Absorption over proper color classes of the cycle intersection graph.

## Building the Manuscript

```bash
lualatex gallai_sub_two_thirds.tex
lualatex gallai_sub_two_thirds.tex
lualatex gallai_sub_two_thirds.tex
```

## Files

- `gallai_sub_two_thirds.tex` — Complete, self-contained LaTeX manuscript (compiles with zero warnings under `lualatex`).
- `CITATION.cff` — Machine-readable citation metadata for Zenodo archiving.
