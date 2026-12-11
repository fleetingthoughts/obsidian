---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $f$ and $g$ are integrable on $[a, b]$ and $f(x) \le g(x)$ on $[a, b]$, then $\int_a^b f \le \int_a^b g$.
#### Notes
Set $h = g - f \ge 0$, which is integrable by linearity. Integral bounds with $m = 0$ give $0 \le \int_a^b (g - f) = \int_a^b g - \int_a^b f$, so $\int_a^b f \le \int_a^b g$.
