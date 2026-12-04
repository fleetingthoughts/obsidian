---
parent: "[[Understanding Analysis - 5.3 The Mean Value Theorems]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch5
date_created: 2022-08-25
---
Prove: Let $f$ and $g$ be differentiable on $(a, b)$ with $g'(x) \neq 0$ for all $x \in (a, b)$. If $\lim_{x \to a^+} f(x) = \lim_{x \to a^+} g(x) = \infty$ and $\lim_{x \to a^+} \frac{f'(x)}{g'(x)} = L \in \mathbf{R}$, then $\lim_{x \to a^+} \frac{f(x)}{g(x)} = L$.

Hint: Fix $\varepsilon > 0$, anchor a point $t \in (a, b)$ close enough to $a$ to bound $\left|\frac{f'}{g'} - L\right|$ on $(a, t)$, apply the generalized mean value theorem on $[x, t]$, and solve for $\frac{f(x)}{g(x)} - L$.
#### Notes
**Strategy:** Direct $\varepsilon$-$\delta$ proof fixing an intermediate anchor $t \in (a, b)$ to apply the generalized mean value theorem on $[x, t]$, then driving $x \to a^+$ so the anchor's contribution vanishes.

**Pivots:**
- Fix $\varepsilon > 0$; choose $t \in (a, b)$ such that $g(t) > 0$ and $\left|\frac{f'(c)}{g'(c)} - L\right| < \frac{\varepsilon}{2}$ for all $c \in (a, t)$ *(definitions of infinite and finite limits)*.
- For any $x \in (a, t)$ with $g(x) > g(t)$, there exists $c \in (x, t)$ such that $\frac{f(x) - f(t)}{g(x) - g(t)} = \frac{f'(c)}{g'(c)}$ *(generalized mean value theorem)*.
- Multiply by $1 - \frac{g(t)}{g(x)}$ and subtract $L$ to obtain $\frac{f(x)}{g(x)} - L = \left(\frac{f'(c)}{g'(c)} - L\right)\left(1 - \frac{g(t)}{g(x)}\right) + \frac{f(t) - Lg(t)}{g(x)}$ *(algebraic isolation of anchor terms)*.
- Since $t$ is fixed and $\lim_{x \to a^+} g(x) = \infty$, choose $\delta \in (0, t - a)$ so $x \in (a, a + \delta)$ gives $g(x) > g(t)$ (hence $0 < 1 - \frac{g(t)}{g(x)} < 1$) and $\frac{|f(t) - Lg(t)|}{g(x)} < \frac{\varepsilon}{2}$, yielding $\left|\frac{f(x)}{g(x)} - L\right| < \varepsilon$ *(triangle inequality)*.

**Method:** Fixed-anchor Cauchy mean value theorem with asymptotic damping.
