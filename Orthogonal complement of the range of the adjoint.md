---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.3 The Adjoint of a Linear Operator]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: If $T$ is a linear operator on an inner product space $V$ whose adjoint exists, then $(R(T^*))^\perp = N(T)$, and if $\dim(V) \lt \infty$, then $R(T^*) = (N(T))^\perp$.
#### Notes
- **Strategy:** Direct chain of biconditionals via the adjoint definition for the first equality, followed by double orthogonal complementation for the finite-dimensional case.
- **Pivots:**
  1. $x \in (R(T^*))^\perp \iff \langle x, T^*y \rangle = 0 \ \forall y \in V \iff \langle Tx, y \rangle = 0 \ \forall y \in V$ *(warrant: definitions of orthogonal complement and adjoint)*.
  2. $\langle Tx, y \rangle = 0 \ \forall y \in V \iff Tx = 0 \iff x \in N(T)$ *(warrant: positive-definiteness of the inner product, setting $y = Tx$)*.
  3. Taking orthogonal complements of $(R(T^*))^\perp = N(T)$ yields $R(T^*) = ((R(T^*))^\perp)^\perp = (N(T))^\perp$ *(warrant: $(W^\perp)^\perp = W$ for any subspace $W$ of a finite-dimensional inner product space)*.
- **Method:** Adjoint inner-product shift and finite-dimensional double-complement duality.
<!--SR:!fsrs,2026-12-03T05:05:40.115Z,0,1.2931,5.11217071,1,1,0,0,2026-12-03T04:59:40.115Z-->

$$\begin{aligned} x \in (R(T^*))^\perp &\iff \langle x, T^*(y) \rangle = 0 \quad \text{for all } y \in V \\ &\iff \langle T(x), y \rangle = 0 \quad \text{for all } y \in V \\ &\iff T(x) = 0 \iff x \in N(T) \end{aligned}$$

When $\dim(V) \lt \infty$, taking orthogonal complements yields $R(T^*) = ((R(T^*))^\perp)^\perp = (N(T))^\perp$.
