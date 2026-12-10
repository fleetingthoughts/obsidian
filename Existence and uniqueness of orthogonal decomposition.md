---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.2 The Gram-Schmidt Orthogonalization Process and Orthogonal Complements]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: Let $W$ be a finite-dimensional subspace of an inner product space $V$, and let $y \in V$. Then there exist unique vectors $u \in W$ and $z \in W^\perp$ such that $y = u + z$. Furthermore, if $\{v_1, v_2, \dots, v_k\}$ is an orthonormal basis for $W$, then

Prove: Let $W$ be a finite-dimensional subspace of an inner product space $V$. Then every $y \in V$ can be written uniquely as $y = u + z$ with $u \in W$ and $z \in W^\perp$. Moreover, if $\{v_1, \dots, v_k\}$ is an orthonormal basis for $W$, then
$$u = \sum_{i=1}^k \langle y, v_i \rangle v_i.$$
#### Notes
- **Strategy:** Construct the decomposition via an orthonormal basis of $W$, verify orthogonality on the basis, and prove uniqueness by isolating the difference in $W \cap W^\perp$.
- **Pivots:**
  1. Take an orthonormal basis $\{v_1, \dots, v_k\}$ for $W$ (warrant: Gram–Schmidt on finite-dimensional $W$); define $u = \sum_{i=1}^k \langle y, v_i \rangle v_i \in W$ and $z = y - u$.
  2. For each $j \in \{1, \dots, k\}$, compute $\langle z, v_j \rangle = \langle y, v_j \rangle - \sum_{i=1}^k \langle y, v_i \rangle \langle v_i, v_j \rangle = 0$ (warrant: linearity in the first argument and orthonormality $\langle v_i, v_j \rangle = \delta_{ij}$); since $z$ is orthogonal to a spanning set of $W$, $z \in W^\perp$.
  3. For uniqueness, assume $y = u + z = u' + z'$ with $u, u' \in W$ and $z, z' \in W^\perp$, and rearrange to $u - u' = z' - z \in W \cap W^\perp$.
  4. Conclude $u - u' = z' - z = 0$ (warrant: $W \cap W^\perp = \{0\}$ by positive-definiteness of the inner product), so $u = u'$ and $z = z'$.
- **Method:** Orthonormal-basis construction + subspace-intersection uniqueness
<!--SR:!fsrs,2026-12-10T02:45:06.160Z,0,1.2931,5.11217071,1,1,0,0,2026-12-10T02:39:06.160Z-->
