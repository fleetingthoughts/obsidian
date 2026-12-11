---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $f_n \to f$ uniformly on $[a, b]$ and each $f_n$ is integrable on $[a, b]$, then $f$ is integrable on $[a, b]$ and $\lim_{n\to\infty} \int_a^b f_n = \int_a^b f$.
#### Notes
- **Strategy:** Direct $\varepsilon$-$N$ proof establishing integrability of $f$ via an $\varepsilon/3$ oscillation bound, then bounding the integral difference uniformly.
- **Pivots:**
  - Fix $n$ with $|f_n - f| < \varepsilon / [3(b - a)]$ on $[a, b]$ and a partition $P$ with $U(f_n, P) - L(f_n, P) < \varepsilon/3$; triangle-inequality bounds give $U(f, P) - L(f, P) < \varepsilon$ (Integrability Criterion).
  - By linearity and the integral triangle inequality, $\left|\int_a^b f_n - \int_a^b f\right| = \left|\int_a^b (f_n - f)\right| \le \int_a^b |f_n - f|$.
  - By uniform convergence, choose $N$ so $|f_n(x) - f(x)| < \varepsilon/(b - a)$ for $n \ge N$ and $x \in [a, b]$, yielding $\int_a^b |f_n - f| \le \varepsilon$ (integral bounds).
- **Method:** Uniform $\varepsilon/(b - a)$ bound under the integral triangle inequality.
