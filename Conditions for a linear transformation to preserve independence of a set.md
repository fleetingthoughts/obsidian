---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 2.1 Linear Transformations, Null Spaces, and Ranges]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch2
date_created: 2026-07-24
---
Prove: If a linear transformation $T$ is one-to-one, a subset $S$ of the domain is linearly independent if and only if its mapped image $T(S)$ is linearly independent in the codomain.
#### Notes
- **($\Rightarrow$)** Let $w_1, \dots, w_k \in T(S)$ be distinct with $\sum_{i=1}^k c_i w_i = 0$.
  - Pick $v_i \in S$ such that $T(v_i) = w_i$ (distinct since the $w_i$ are distinct).
  - By linearity, $T\!\left(\sum_{i=1}^k c_i v_i\right) = 0$.
  - Since $T$ is injective ($\ker(T) = \{0\}$), $\sum_{i=1}^k c_i v_i = 0$; linear independence of $S$ gives $c_1 = \dots = c_k = 0$.
- **($\Leftarrow$)** Let $v_1, \dots, v_k \in S$ be distinct with $\sum_{i=1}^k c_i v_i = 0$.
  - By linearity, $\sum_{i=1}^k c_i T(v_i) = 0$.
  - Since $T$ is injective, $T(v_1), \dots, T(v_k)$ are distinct elements of $T(S)$; linear independence of $T(S)$ gives $c_1 = \dots = c_k = 0$.
<!--SR:!fsrs,2026-12-07T04:47:01.400Z,8,8.2956,1,2,1,0,0,2026-11-29T04:47:01.400Z-->
