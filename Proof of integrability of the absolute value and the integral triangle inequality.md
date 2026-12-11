---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $f$ is integrable on $[a, b]$, then $|f|$ is integrable on $[a, b]$ and $\left|\int_a^b f\right| \le \int_a^b |f|$.
#### Notes
- **Strategy:** Direct proof via the Integrability Criterion using an oscillation bound on each subinterval, followed by monotonicity.
- **Pivots:**
  - On any set $A$, the reverse triangle inequality $\big||f(x)| - |f(y)|\big| \le |f(x) - f(y)|$ yields $M' - m' \le M - m$, where $M', m'$ are the supremum and infimum of $|f|$ and $M, m$ are those of $f$.
  - Summing over any partition $P$ gives $U(|f|, P) - L(|f|, P) \le U(f, P) - L(f, P) < \varepsilon$, proving $|f|$ is integrable (Integrability Criterion).
  - Apply monotonicity and homogeneity to $-|f(x)| \le f(x) \le |f(x)|$ to obtain $\left|\int_a^b f\right| \le \int_a^b |f|$.
- **Method:** Oscillation domination via the reverse triangle inequality.
