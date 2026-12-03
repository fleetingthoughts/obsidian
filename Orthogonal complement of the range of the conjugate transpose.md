---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.2 The Gram-Schmidt Orthogonalization Process and Orthogonal Complements]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: For any matrix $A \in \mathcal{M}_{m \times n}(F)$, $(R(L_{A^*}))^\perp = N(L_A)$.
#### Notes
For $x \in F^n$, $x \in (R(L_{A^*}))^\perp \iff \langle x, A^*y \rangle = 0 \ \forall y \in F^m \iff \langle Ax, y \rangle = 0 \ \forall y \in F^m \iff Ax = 0 \iff x \in N(L_A)$
<!--SR:!fsrs,2026-12-11T04:51:59.782Z,8,8.2956,1,2,1,0,0,2026-12-03T04:51:59.782Z-->
