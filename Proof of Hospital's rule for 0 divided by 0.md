---
parent: "[[Understanding Analysis - 5.3 The Mean Value Theorems]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch5
date_created: 2022-08-25
---
Prove: Let $f$ and $g$ be differentiable on $(a, b) \setminus \{c\}$ for some $c \in (a, b)$, with $g'(x) \neq 0$ for all $x \in (a, b) \setminus \{c\}$. If $\lim_{x \to c} f(x) = \lim_{x \to c} g(x) = 0$ and $\lim_{x \to c} \frac{f'(x)}{g'(x)} = L \in \mathbf{R}$, then $\lim_{x \to c} \frac{f(x)}{g(x)} = L$.

Hint: Extend $f$ and $g$ continuously at $c$, then apply the generalized mean value theorem between $c$ and $x$.
#### Notes
**Strategy:** Direct proof extending $f$ and $g$ continuously to $c$ so the generalized mean value theorem replaces $\frac{f(x)}{g(x)}$ with $\frac{f'(t_x)}{g'(t_x)}$.

**Pivots:**
- Set $f(c) = g(c) = 0$; then $f$ and $g$ are continuous on the closed interval between $c$ and any $x \in (a, b) \setminus \{c\}$ *(limit-based continuous extension)*.
- Since $g'(t) \neq 0$ on $(a, b) \setminus \{c\}$, we have $g(x) \neq g(c) = 0$ for all $x \neq c$ *(Rolle's theorem)*.
- For each $x \in (a, b) \setminus \{c\}$, there exists $t_x$ strictly between $c$ and $x$ such that $\frac{f(x)}{g(x)} = \frac{f(x) - f(c)}{g(x) - g(c)} = \frac{f'(t_x)}{g'(t_x)}$ *(generalized mean value theorem)*.
- As $x \to c$, $t_x \to c$, yielding $\lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(t_x)}{g'(t_x)} = L$ *(squeeze theorem and limit composition)*.

**Method:** Continuous extension with Cauchy's mean value theorem.
