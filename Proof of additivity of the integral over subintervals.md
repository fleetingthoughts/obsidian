---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: Assume $f : [a, b] \to \mathbf{R}$ is bounded and $c \in (a, b)$. Then $f$ is integrable on $[a, b]$ if and only if $f$ is integrable on $[a, c]$ and $[c, b]$, in which case $\int_a^b f = \int_a^c f + \int_c^b f$.
#### Notes
- **Strategy:** Direct bidirectional proof via the Integrability Criterion, followed by an arbitrary-$\varepsilon$ squeeze for equality.
- **Pivots:**
  - ($\Rightarrow$) Given $\varepsilon > 0$, refine a partition $P$ satisfying $U(f, P) - L(f, P) < \varepsilon$ by adding $c$ (refinement monotonicity), and restrict to $P_1 = P \cap [a, c]$ and $P_2 = P \cap [c, b]$.
  - ($\Leftarrow$) Choose $P_1, P_2$ with $U(f, P_i) - L(f, P_i) < \varepsilon/2$ and form $P = P_1 \cup P_2$ so $U(f, P) - L(f, P) < \varepsilon$.
  - Bound $\int_a^b f \le U(f, P) < L(f, P_1) + L(f, P_2) + \varepsilon \le \int_a^c f + \int_c^b f + \varepsilon$ and symmetrically reverse the inequality; let $\varepsilon \to 0$.
- **Method:** Partition refinement and arbitrary-$\varepsilon$ squeeze.
