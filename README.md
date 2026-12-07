# A Universal Sub-Two-Thirds Path Decomposition Bound for Connected Graphs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24948081.svg)](https://doi.org/10.5281/zenodo.24948081)

**Author:** Gaurang Kumar (Independent Researcher, Bhagalpur, India)  
**Date:** December 7, 2026  
**DOI (v1.0.0):** [10.5281/zenodo.24948081](https://doi.org/10.5281/zenodo.24948081) (All versions: [10.5281/zenodo.24948080](https://doi.org/10.5281/zenodo.24948080))  
**MSC 2020:** 05C70, 05C38  
**Keywords:** Gallai's conjecture, path decomposition, cycle flowers, Lovász's theorem, Erdős Problem #583

## Main Result

Gallai's path decomposition conjecture (1966; Erdős Problem #583) asserts that every connected simple graph on $n$ vertices can be partitioned into at most $\lceil n/2 \rceil$ edge-disjoint simple paths. For arbitrary connected simple graphs without hypotheses on maximum degree, girth, or degree ratio, the best universal upper bound has stood at $\lfloor 2n/3 \rfloor$ (Yan 1998; Dean & Kouider 2000).

This repository contains the complete proof and standalone computational verification of the following universal sub-$\frac{2}{3}$ bound:

> **Theorem 1.1 (Main Theorem).** For every finite simple graph $G$,
> $$p(G) \le \frac{37}{72}\,n_o(G) + \left(\frac{2}{3} - \frac{1}{84{,}000}\right) n_e(G) + \frac{1}{28{,}000}\,\kappa(G),$$
> where $n_o(G)$ is the number of odd-degree vertices, $n_e(G)$ is the number of non-isolated even-degree vertices, and $\kappa(G)$ is the number of non-trivial connected components of $G$.

> **Corollary 1.2 (Universal Sub-Two-Thirds Bound).** Every connected simple graph $G$ on $n \ge 4$ vertices admits a decomposition into at most
> $$\left(\frac{2}{3} - \frac{1}{336{,}000}\right) n$$
> edge-disjoint simple paths.

The proof introduces the **4-Cycle Flower Theorem** ($p(C_1 \cup C_2 \cup C_3 \cup C_4) \le 5$ for any four edge-disjoint simple cycles sharing a common vertex) and combines it with Lovász's path-fan re-insertion and degree-2 chain extraction on a component-penalized potential.

## Repository Contents

- `paper/gallai_sub_two_thirds.tex` — Complete LaTeX manuscript (compiles cleanly with `pdflatex` or `lualatex`).
- `verify_all.py` — Zero-dependency Python 3 verification suite checking:
  1. All 15 neighbor-pair linear matchings in Table 1 (11 Type 1, 4 Type 2, and Subcase 2.2 out-star closure).
  2. Constructive edge-disjoint simple-path decomposition of 600+ diverse 4-cycle flowers.
  3. Exact `fractions.Fraction` verification of every inequality in Steps 0–4 and Corollary 1.2.
- `.github/workflows/verify.yml` — Automated GitHub Actions CI running `python3 verify_all.py`.
- `.zenodo.json` & `CITATION.cff` — Archival and citation metadata.

## Quick Verification

Requires only Python 3 (standard library only, no third-party packages):

```bash
python3 verify_all.py
```

Expected output:

```text
[PASS] Table 1: All 15 matchings, Type 1 (11), Type 2 (4), and Subcase 2.2 verified.
[PASS] Constructive 4-Cycle Flower verification: ...
[PASS] Exact rational arithmetic: All inequalities in Steps 0-4 and Corollary 1.2 verified.

ALL VERIFICATION CHECKS PASSED.
```

## Citation

If you reference this preprint or verification suite, please cite:

> Kumar, G. (2026). *A Universal Sub-Two-Thirds Path Decomposition Bound for Connected Graphs* (Version v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24948081

## License

Released under the [MIT License](LICENSE).
