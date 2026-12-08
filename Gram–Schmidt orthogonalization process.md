---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.2 The Gram-Schmidt Orthogonalization Process and Orthogonal Complements]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: Let $V$ be an inner product space and $S = \{w_1, w_2, \dots, w_n\}$ be a linearly independent subset of $V$. Define $S' = \{v_1, v_2, \dots, v_n\}$ by $v_1 = w_1$ and $$v_k = w_k - \sum_{j=1}^{k-1} \frac{\langle w_k, v_j \rangle}{\Vert{}v_j\Vert{}^2} v_j \quad \text{for } 2 \le k \le n.$$

Prove: Let $V$ be an inner product space and $S = \{w_1, w_2, \dots, w_n\}$ be a linearly independent subset of $V$. Define $S' = \{v_1, v_2, \dots, v_n\}$ by $v_1 = w_1$ and
$$v_k = w_k - \sum_{j=1}^{k-1} \frac{\langle w_k, v_j \rangle}{\|v_j\|^2} v_j \quad \text{for } 2 \le k \le n.$$
Then $S'$ is an orthogonal set of nonzero vectors such that $\operatorname{span}(S') = \operatorname{span}(S)$.
#### Notes
- **Strategy:** Use mathematical induction on $k$ ($1 \le k \le n$) to prove that $S'_k = \{v_1, \dots, v_k\}$ is an orthogonal set of nonzero vectors with $\operatorname{span}(S'_k) = \operatorname{span}(S_k)$, where $S_k = \{w_1, \dots, w_k\}$.
- **Pivots:**
  - Base case ($k = 1$): $v_1 = w_1 \ne 0$ (linear independence of $S$), so $S'_1$ is orthogonal and $\operatorname{span}(S'_1) = \operatorname{span}(S_1)$.
  - Nonzero vector: Assuming the claim for $k - 1$, $v_k = 0$ forces $w_k \in \operatorname{span}(S'_{k-1}) = \operatorname{span}(S_{k-1})$, contradicting linear independence of $S_k$.
  - Orthogonality: For $1 \le i \le k - 1$, $\langle v_k, v_i \rangle = \langle w_k, v_i \rangle - \sum_{j=1}^{k-1} \frac{\langle w_k, v_j \rangle}{\|v_j\|^2} \langle v_j, v_i \rangle = 0$ (linearity of the inner product and orthogonality of $S'_{k-1}$).
  - Span equality: $S'_k \subseteq \operatorname{span}(S'_{k-1} \cup \{w_k\}) = \operatorname{span}(S_k)$, and $S'_k$ is linearly independent of size $k = \dim(\operatorname{span}(S_k))$ (nonzero orthogonal sets are linearly independent; subspace dimension equality).
- **Method:** Induction with orthogonal projection subtraction and dimension counting.
<!--SR:!fsrs,2026-12-08T02:15:39.442Z,0,1.2931,5.11217071,1,1,0,0,2026-12-08T02:09:39.442Z-->
    
- Assume $S_{k-1}' = \{v_1, \dots, v_{k-1}\}$ is an orthogonal set of nonzero vectors with $\text{span}(S_{k-1}') = \text{span}(S_{k-1})$.
    
- If $v_k = 0$, then $w_k \in \text{span}(S_{k-1}') = \text{span}(S_{k-1})$, contradicting linear independence of $S$; thus $v_k \neq 0$.
    
- For $1 \le i \lt k$, take the inner product $\langle v_k, v_i \rangle$ and use the inductive orthogonality $\langle v_j, v_i \rangle = 0$ ($j \neq i$) to obtain $\langle v_k, v_i \rangle = \langle w_k, v_i \rangle - \frac{\langle w_k, v_i \rangle}{\Vert{}v_i\Vert{}^2}\Vert{}v_i\Vert{}^2 = 0$.
    
- Observe $\text{span}(S_k') \subseteq \text{span}(S_k)$; since $S_k'$ is an orthogonal set of $k$ nonzero vectors, it is linearly independent, so equal dimensions force $\text{span}(S_k') = \text{span}(S_k)$.
