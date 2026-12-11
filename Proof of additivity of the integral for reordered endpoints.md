---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $b \le a \le c$ and $f$ is integrable on $[b, c]$, then $\int_a^b f = \int_a^c f + \int_c^b f$.
#### Notes
By standard additivity on $[b, c]$, $\int_b^c f = \int_b^a f + \int_a^c f$. Reversing limits gives $-\int_c^b f = -\int_a^b f + \int_a^c f$, so $\int_a^b f = \int_a^c f + \int_c^b f$.
