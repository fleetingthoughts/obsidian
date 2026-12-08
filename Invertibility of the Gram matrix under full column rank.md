---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.3 The Adjoint of a Linear Operator]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: If $A \in \mathcal{M}_{m \times n}(F)$ has $\text{rank}(A) = n$, then $A^* A$ is invertible.
#### Notes
Let $x \in F^n$ satisfy $A^*Ax = 0$. Then
$$\|Ax\|^2 = \langle Ax, Ax \rangle = \langle A^*Ax, x \rangle = 0 \implies Ax = 0.$$
Since $\operatorname{rank}(A) = n$, $\operatorname{nullity}(A) = 0$, so $x = 0$. Thus $\operatorname{nullity}(A^*A) = 0$; as $A^*A \in \mathrm{M}_{n \times n}(F)$ is square, $A^*A$ is invertible.
<!--SR:!fsrs,2026-12-08T01:59:46.123Z,0,1.2931,5.11217071,1,1,0,0,2026-12-08T01:53:46.123Z-->
