# Spectral Graph Theory Notes

Lecture notes for **15-859N Spectral Graph Theory** at Carnegie Mellon University, taught by **Gary L. Miller** in Spring 2020. Notes by Lichen Zhang.

**PDF:** [SpectralGraphNotes.pdf](SpectralGraphNotes.pdf)

**Topics:** the Laplacian and effective resistance; energy, Rayleigh monotonicity and Thomson's principle; random walks, commute times and mixing; Perron–Frobenius; differential equations on graphs; sparsifiers and matrix concentration (Ahlswede–Winter, Golden–Thompson, matrix Chernoff); bounding eigenvalues and Cheeger's inequality; direct solvers and nested dissection; iterative methods, steepest descent and conjugate gradient; preconditioning with low-stretch spanning trees; Fiedler's nodal domains; iterative eigenvalue methods; spectral max cut; nearly-linear time Laplacian and SDD solvers; local PageRank; counting and sampling spanning trees, the Markov chain tree theorem; random walks for bipartite matching; electrical flows and max flow; and three guest lectures by Zico Kolter on machine learning and graph neural networks.

The notes are written from Gary Miller's handwritten lecture notes (his Spring 2021 notes for the two lectures whose Spring 2020 notes are not available), rewritten as formal notes. Statements that were wrong in the handwritten notes are corrected. Any remaining errors are mine; corrections are welcome as issues.

## Building from source

```bash
latexmk -pdf main.tex
```
