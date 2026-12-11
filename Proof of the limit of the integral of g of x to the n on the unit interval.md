---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $g$ is integrable on $[0, 1]$ and continuous at $0$, then $\lim_{n\to\infty} \int_0^1 g(x^n)\,dx = g(0)$.
#### Notes
- **Strategy:** Direct $\varepsilon$-$N$ proof splitting $[0, 1]$ at $\alpha < 1$ to bound the tail by boundedness of $g$ and the bulk by continuity at $0$.
- **Pivots:**
  - Let $|g(x)| \le M$ on $[0, 1]$ and split $\left|\int_0^1 g(x^n)\,dx - g(0)\right| \le \int_0^\alpha |g(x^n) - g(0)|\,dx + \int_\alpha^1 |g(x^n) - g(0)|\,dx$ (additivity and triangle inequality).
  - Choose $\alpha \in (0, 1)$ with $2M(1 - \alpha) < \varepsilon/2$ to bound the integral over $[\alpha, 1]$ by $\varepsilon/2$ for all $n$.
  - By continuity of $g$ at $0$, pick $\delta > 0$ so $|y| < \delta \implies |g(y) - g(0)| < \varepsilon/2$; since $\alpha^n \to 0$, pick $N$ with $\alpha^N < \delta$ so $|g(x^n) - g(0)| < \varepsilon/2$ on $[0, \alpha]$ for all $n \ge N$.
- **Method:** Domain-splitting tail truncation with continuity at $0$.
