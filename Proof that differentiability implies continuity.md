---
parent: "[[Understanding Analysis - 5.2 Derivatives and the Intermediate Value Property]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch5
date_created: 2026-10-03
---
Prove: If $g : A \to \mathbf{R}$ is differentiable at a point $c \in A$, then $g$ is continuous at $c$.
#### Notes
For $x \in A \setminus \{c\}$, write $g(x) - g(c) = \frac{g(x) - g(c)}{x - c}(x - c)$.

By the algebraic limit theorem, $\lim_{x \to c} (g(x) - g(c)) = g'(c) \cdot 0 = 0$, so $\lim_{x \to c} g(x) = g(c)$.
<!--SR:!fsrs,2026-12-04T01:20:40.416Z,0,1.2931,5.11217071,1,1,0,0,2026-12-04T01:14:40.416Z-->
