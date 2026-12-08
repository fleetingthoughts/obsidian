---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.2 The Gram-Schmidt Orthogonalization Process and Orthogonal Complements]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: Let $V$ be an inner product space and $S = \{v_1, v_2, \dots, v_k\}$ be an orthogonal subset of $V$ consisting of nonzero vectors. If $y \in \operatorname{span}(S)$, then $y = \sum_{i=1}^k \frac{\langle y, v_i \rangle}{\|v_i\|^2} v_i$.
#### Notes
Write $y = \sum_{i=1}^k a_i v_i$ for $a_1, \dots, a_k \in F$. For each $1 \le j \le k$, linearity and orthogonality ($\langle v_i, v_j \rangle = 0$ for $i \ne j$) give
$$\langle y, v_j \rangle = \sum_{i=1}^k a_i \langle v_i, v_j \rangle = a_j \|v_j\|^2.$$
Since $v_j \ne 0$, $\|v_j\|^2 \ne 0$, so $a_j = \frac{\langle y, v_j \rangle}{\|v_j\|^2}$.
<!--SR:!fsrs,2026-12-16T02:14:12.203Z,8,8.2956,1,2,1,0,0,2026-12-08T02:14:12.203Z-->
