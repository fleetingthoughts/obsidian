---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $f$ and $g$ are integrable on $[a, b]$, then $f^2$ and $fg$ are integrable on $[a, b]$.
#### Notes
- **Strategy:** Direct oscillation bound via the Integrability Criterion for $f^2$, followed by a polarization identity for $fg$.
- **Pivots:**
  - Since $f$ is bounded, choose $M > 0$ with $|f(x)| \le M$ on $[a, b]$; then $|f(x)^2 - f(y)^2| = |f(x) + f(y)||f(x) - f(y)| \le 2M|f(x) - f(y)|$.
  - Taking suprema over each subinterval of a partition $P$ yields $U(f^2, P) - L(f^2, P) \le 2M[U(f, P) - L(f, P)]$, establishing integrability of $f^2$ (Integrability Criterion).
  - Write $fg = \frac{1}{2}\big[(f + g)^2 - f^2 - g^2\big]$, which is integrable by linearity and closure under squaring.
- **Method:** Lipschitz oscillation bound and polarization identity.
