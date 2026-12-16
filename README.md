# Algebraic irrationals have superpolylogarithmically many digit changes

Marlon Moenius, Stanford University. Preprint, 15 December 2026; version 2, 16 December 2026.

Archived on Zenodo: version 2 [doi:10.5281/zenodo.25284858](https://doi.org/10.5281/zenodo.25284858), version 1 [doi:10.5281/zenodo.25231134](https://doi.org/10.5281/zenodo.25231134) (all versions: [doi:10.5281/zenodo.25231133](https://doi.org/10.5281/zenodo.25231133)).

The paper is [`paper.pdf`](paper.pdf), and its LaTeX source is in [`paper/`](paper/).

## Result

Let x be a real algebraic irrational and b ≥ 2 an integer base, with base-b digits a₁a₂…. For all fixed C, K > 0 and all sufficiently large N, every shift 1 ≤ r ≤ (log N)^C has more than (log N)^K indices i < N with aᵢ ≠ aᵢ₊ᵣ. For r = 1: the number of changes between consecutive digits among the first N digits grows faster than every power of log N.

Version 2 (16 December 2026) adds an explicit rate: the bound (log N)^K may be replaced by (log N)^{f(N)} with f(N) = (1/10)(log₍₆₎N / log₍₇₎N)^{1/2}, where log₍ⱼ₎ is the j-fold iterated logarithm. The proof needs a supply threshold for primes of rootless reduction of the minimal polynomial of x, which is not made explicit, and no claim is made about whether it is effective.

The best general bound previously published in a refereed journal is of order (log N)^{3/2}(log log N)^{−1/2} (Bugeaud and Evertse). The author's earlier preprint, [doi:10.5281/zenodo.25216055](https://doi.org/10.5281/zenodo.25216055), gave (log N)³ up to logarithmic factors for quadratic x.

## Building

    cd paper && pdflatex paper.tex && pdflatex paper.tex && pdflatex paper.tex

Standard TeX Live (amsart, hyperref, enumitem). No computations are needed for the proofs.

## License

The paper is licensed under CC BY 4.0 (see `LICENSE-paper`).
