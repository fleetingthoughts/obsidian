---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $g_n$ and $g$ are integrable on $[0, 1]$ with $|g_n(x)| \le M$ and $|g(x)| \le M$ for all $n \in \mathbf{N}$ and $x \in [0, 1]$, and if $g_n \to g$ pointwise on $[0, 1]$ and uniformly on $[0, \alpha]$ for every $0 < \alpha < 1$, then $\lim_{n\to\infty} \int_0^1 g_n = \int_0^1 g$.
#### Notes
- **Strategy:** Direct $\varepsilon$-$N$ proof splitting $[0, 1]$ into $[0, \alpha]$ and $[\alpha, 1]$ to isolate the non-uniform tail.
- **Pivots:**
  - By linearity, additivity, and the integral triangle inequality, $\left|\int_0^1 g_n - \int_0^1 g\right| \le \int_0^\alpha |g_n - g| + \int_\alpha^1 |g_n - g|$.
  - Using $|g_n - g| \le 2M$, choose $\alpha \in (0, 1)$ with $2M(1 - \alpha) < \varepsilon/2$ so $\int_\alpha^1 |g_n - g| < \varepsilon/2$ for all $n$ (integral bounds).
  - By uniform convergence on $[0, \alpha]$, choose $N$ so $\int_0^\alpha |g_n - g| < \varepsilon/2$ for all $n \ge N$ (Integrable Limit Theorem).
- **Method:** Domain-splitting tail truncation.
