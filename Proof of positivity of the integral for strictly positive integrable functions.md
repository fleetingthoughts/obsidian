---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $f$ is integrable on $[a, b]$ and $f(x) > 0$ for all $x \in [a, b]$, then $\int_a^b f > 0$.
#### Notes
- **Strategy:** Proof by contradiction constructing nested closed subintervals on which $\sup f$ shrinks to $0$.
- **Pivots:**
  - Assume $\int_a^b f = 0$; since $f > 0$, additivity forces $\int_I f = 0$ on every closed subinterval $I \subseteq [a, b]$.
  - Inductively construct $I_1 \supseteq I_2 \supseteq \cdots$ by choosing a partition of $I_n$ with $U(f, P) < \frac{|I_n|}{n+1}$, guaranteeing a subinterval $I_{n+1} \subseteq I_n$ with $\sup_{I_{n+1}} f < \frac{1}{n+1}$ (pigeonhole/averaging).
  - By the Nested Interval Property, pick $x_0 \in \bigcap_{n=1}^\infty I_n$; then $0 < f(x_0) < 1/n$ for all $n$, contradiction.
- **Method:** Nested interval trap via upper-sum averaging.
