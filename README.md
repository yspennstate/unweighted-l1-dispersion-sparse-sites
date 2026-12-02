# Unweighted maximin dispersion over the unit l1-ball: sparse integer sites and no FPTAS

Yitzchak Shmalo, Einstein Institute of Mathematics and the Rachel and Selim Benin School of Computer Science and
Engineering, The Hebrew University of Jerusalem.

Zenodo: https://doi.org/10.5281/zenodo.24757549

Given sites a_1, ..., a_r in R^d, maximin dispersion over the unit l1-ball asks for the largest value of
min_s |x - a_s|_2^2 over |x|_1 <= 1. Li, Xia and Xu (arXiv:2611.22578) proved strong NP-completeness of the weighted
problem and asked whether strong NP-hardness persists without weights. A reduction from Exact Cover by 3-Sets with
rational sites, posted in November 2026 (the-omega-institute/trureturing, issue #32055), shows that it does. This paper
gives a different reduction, from 3-SAT, in which the sites are integer vectors with at most four nonzero coordinates
and the dimension is the number of variables plus three. The reduction has a gap of order 1/n^2 against a threshold of
order n^2, so the maximization has no fully polynomial-time approximation scheme unless P = NP. The decision problem
also has rational certificates.

Contents

- `paper/main.tex`, `paper/main.pdf`: the paper.
