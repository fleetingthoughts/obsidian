---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $g$ is continuous on $[a, b]$, $g(x) \ge 0$ for all $x \in [a, b]$, and $g(y_0) > 0$ for some $y_0 \in [a, b]$, then $\int_a^b g > 0$.
#### Notes
- **Strategy:** Direct lower-bound proof using continuity at $y_0$ to isolate a positive-length subinterval where $g$ stays bounded away from $0$.
- **Pivots:**
  - By continuity at $y_0$ with $\varepsilon = g(y_0)/2$, choose a closed subinterval $[c, d] \subseteq [a, b]$ of positive length containing $y_0$ such that $g(x) > g(y_0)/2$ on $[c, d]$.
  - Split $\int_a^b g = \int_a^c g + \int_c^d g + \int_d^b g$ (additivity of the integral).
  - Bound the outer integrals below by $0$ (monotonicity) and the middle integral below by $\frac{g(y_0)}{2}(d - c) > 0$ (integral bounds).
- **Method:** Local sign-preservation and subinterval isolation.
