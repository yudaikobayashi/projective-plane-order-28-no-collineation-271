# A projective plane of order 28 admits no collineation of order 271

> **Status.** Computer-assisted result, **not peer reviewed**.
> We did not find the main result in the literature we searched (zbMATH and the web, December 2026). It does not follow from the known results on cyclic difference sets modulo 813, which concern a group of order 813 acting regularly, nor from the condition of Hughes (1957, Theorem 3.1), which n = 28, p = 271 satisfies.
> The search was repeated with a second, separately written program (same normalisation), with identical counts at every stage.
> Most derivations and programs were made by AI (Claude, Anthropic) under the author's direction.
> This does **not** settle whether a projective plane of order 28 exists.

**Main result.** A projective plane of order 28 has no collineation of order 271. Such a collineation would give a planar difference family in Z/271 with blocks of sizes 13, 9, 7; an exhaustive search finds none.

**Corollary.** For every order n < 36 that is not a prime power, a projective plane of order n has no collineation of prime order p > n + 1.

Only the case n = 28 of the corollary is not covered by known results. The cases n = 10, 26 (p = 37), n = 34 (p = 397) and n = 35 (p = 97) follow from Hughes (1957, Theorem 3.1; n = 26 is stated explicitly by Cigić 1986), the cases n = 12, 15, 20, 24 from the nonexistence of cyclic planes of these orders (Evans and Mann 1951), and the remaining orders from Bruck and Ryser (1949) or because no such prime exists (n = 18).

- Paper: [`paper/main.pdf`](paper/main.pdf) (source `paper/main.tex`; build: `make -C paper`).
- Code: [`code/`](code/) (`search.cpp`, `run.sh`, per-chunk output `results.txt`; re-check `recheck.cpp`; brute-force comparison `brute.cpp`).
- Licence: paper and documents CC BY 4.0 (`LICENSE`), source code MIT (`code/LICENSE`). Citation: `CITATION.cff`.

## References

- L. D. Baumert and D. M. Gordon, On the existence of cyclic difference sets with small parameters, 2003, arXiv:math/0304502 (cyclic planes, Section 5).
- R. H. Bruck and H. J. Ryser, The nonexistence of certain finite projective planes, *Canad. J. Math.* 1 (1949), 88–93.
- V. Cigić, A study of the full collineation group of the projective plane of order 26, *Publ. Inst. Math. (Beograd) (N.S.)* 40(54) (1986), 153–159.
- T. A. Evans and H. B. Mann, On simple difference sets, *Sankhyā* 11 (1951), 357–364.
- D. R. Hughes, Collineations and generalized incidence matrices, *Trans. Amer. Math. Soc.* 86 (1957), 284–296.
- E. S. Lander, Symmetric designs and self-dual codes, *J. London Math. Soc. (2)* 24 (1981), 193–204 (abstract read: for an automorphism of odd prime order, its theorem is equivalent to the norm-parity lemma used in the paper, which is therefore not new; see also Lander, *Symmetric Designs: An Algebraic Approach*, Cambridge University Press, 1983, Theorem 3.20(2)).
