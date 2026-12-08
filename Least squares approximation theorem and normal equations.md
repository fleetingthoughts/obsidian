---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.3 The Adjoint of a Linear Operator]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
State the least squares approximation theorem for $A \in \mathcal{M}_{m \times n}(F)$ and $y \in F^m$, including the explicit formula when $\text{rank}(A) = n$.
#### Notes
There exists $x_0 \in F^n$ such that $(A^*A)x_0 = A^*y$ and $\|Ax_0 - y\| \le \|Ax - y\|$ for all $x \in F^n$.

If $\operatorname{rank}(A) = n$, then $A^*A$ is invertible and $x_0$ is unique:
$$x_0 = (A^*A)^{-1}A^*y.$$
<!--SR:!fsrs,2026-12-16T01:37:56.208Z,8,8.2956,1,2,1,0,0,2026-12-08T01:37:56.208Z-->

$$x_0 = (A^* A)^{-1} A^* y$$
