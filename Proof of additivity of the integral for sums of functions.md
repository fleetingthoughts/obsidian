---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $f$ and $g$ are integrable on $[a, b]$, then $f + g$ is integrable on $[a, b]$ and $\int_a^b (f + g) = \int_a^b f + \int_a^b g$.
#### Notes
- **Strategy:** Direct proof via the Integrability Criterion using common partition refinements and upper/lower sum subadditivity.
- **Pivots:**
  - On any partition $P$, establish $U(f + g, P) \le U(f, P) + U(g, P)$ and $L(f + g, P) \ge L(f, P) + L(g, P)$ via supremum/infimum properties.
  - Given $\varepsilon > 0$, choose $P_1, P_2$ with $U(f, P_1) - L(f, P_1) < \varepsilon/2$ and $U(g, P_2) - L(g, P_2) < \varepsilon/2$, then set $P = P_1 \cup P_2$ (refinement monotonicity) to get $U(f + g, P) - L(f + g, P) < \varepsilon$.
  - Squeeze $\int_a^b (f + g)$ between $L(f, P) + L(g, P)$ and $U(f, P) + U(g, P)$ within $\varepsilon$ of $\int_a^b f + \int_a^b g$ (or pass to limits via the Sequential Criterion and Algebraic Limit Theorem).
- **Method:** Common refinement with sum-bound squeezing.
