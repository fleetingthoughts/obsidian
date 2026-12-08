---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.2 The Gram-Schmidt Orthogonalization Process and Orthogonal Complements]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: If $\{w_1, w_2, \dots, w_n\}$ is an orthogonal set of nonzero vectors in an inner product space, then the vectors $v_1, v_2, \dots, v_n$ produced by the unnormalized Gram–Schmidt process satisfy $v_k = w_k$ for $1 \le k \le n$.
#### Notes
By strong induction on $k$:
1. **Base case ($k = 1$):** $v_1 = w_1$ by definition.
2. **Inductive step:** Assume $v_j = w_j$ for all $1 \le j < k$. Since $\{w_1, \dots, w_n\}$ is orthogonal and nonzero, $\langle w_k, v_j \rangle = \langle w_k, w_j \rangle = 0$ and $\|v_j\| \ne 0$ for all $j < k$. Thus:
$$v_k = w_k - \sum_{j=1}^{k-1} \frac{\langle w_k, v_j \rangle}{\|v_j\|^2} v_j = w_k.$$
<!--SR:!fsrs,2026-12-16T01:46:52.027Z,8,8.2956,1,2,1,0,0,2026-12-08T01:46:52.027Z-->
