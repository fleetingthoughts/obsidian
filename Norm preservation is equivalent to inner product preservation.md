---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 6.3 The Adjoint of a Linear Operator]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch6
date_created: 2022-08-25
---
Prove: Let $T$ be a linear operator on an inner product space $V$. Then $\Vert{}T(x)\Vert{} = \Vert{}x\Vert{}$ for all $x \in V$ if and only if $\langle T(x), T(y) \rangle = \langle x, y \rangle$ for all $x, y \in V$.
#### Notes
- **Strategy:** Prove both implications directly, deriving inner product preservation from norm preservation via the polarization identity.
- **Pivots:**
  - $(\Leftarrow)$ Set $y = x$ in $\langle T(x), T(y) \rangle = \langle x, y \rangle$ and take non-negative square roots (definition of induced norm).
  - $(\Rightarrow)$ Express $\langle T(x), T(y) \rangle$ as a linear combination of norms $\|T(x) + \alpha T(y)\|^2$ for $\alpha \in \{\pm 1\}$ ($\mathbb{F} = \mathbb{R}$) or $\alpha \in \{\pm 1, \pm i\}$ ($\mathbb{F} = \mathbb{C}$) (polarization identity).
  - Replace each term via $\|T(x) + \alpha T(y)\|^2 = \|T(x + \alpha y)\|^2 = \|x + \alpha y\|^2$ (linearity of $T$ and norm preservation).
  - Reassemble the resulting linear combination of $\|x + \alpha y\|^2$ back into $\langle x, y \rangle$ (polarization identity).
- **Method:** Polarization identity reduction.
<!--SR:!fsrs,2026-12-08T01:38:03.452Z,0,1.2931,5.11217071,1,1,0,0,2026-12-08T01:32:03.452Z-->
