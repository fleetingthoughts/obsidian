---
parent: "[[Understanding Analysis - 5.2 Derivatives and the Intermediate Value Property]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch5
date_created: 2026-10-03
---
Prove: Let $f$ be differentiable on an open interval $(a, b)$. If $f$ attains a maximum value at some point $c \in (a, b)$, then $f'(c) = 0$.
#### Notes
**Strategy:** Direct proof bounding $f'(c)$ from above and below by evaluating the difference quotient from both sides of $c$.

**Pivots:**
- Since $c \in (a, b)$ is an interior point and $f'(c)$ exists, $f'(c)$ equals both the left-hand and right-hand limits of $\frac{f(x) - f(c)}{x - c}$ as $x \to c$ *(openness of $(a, b)$)*.
- Because $f(x) - f(c) \le 0$ on $(a, b)$, we have $\frac{f(x) - f(c)}{x - c} \ge 0$ for $x \in (a, c)$ and $\frac{f(x) - f(c)}{x - c} \le 0$ for $x \in (c, b)$.
- Taking limits as $x \to c^-$ and $x \to c^+$ yields $f'(c) \ge 0$ and $f'(c) \le 0$, forcing $f'(c) = 0$ *(order limit theorem)*.

**Method:** Two-sided difference-quotient squeeze.
<!--SR:!fsrs,2026-12-12T01:19:08.506Z,8,8.2956,1,2,1,0,0,2026-12-04T01:19:08.506Z-->
