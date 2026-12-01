---
parent: "[[Understanding Analysis - 4.5 Intermediate Value Theorem]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-29
---
Prove: Let $f : [a, b] \to \mathbf{R}$ be continuous. If $f(a) < 0 < f(b)$, then there exists a point $c \in (a, b)$ where $f(c) = 0$ using the axiom of completeness.
#### Notes
- **Strategy:** Construct $c = \sup\{x \in [a, b] : f(x) < 0\}$ and eliminate $f(c) \neq 0$ by contradiction.
- **Pivots:**
  1. Set $K = \{x \in [a, b] : f(x) < 0\}$; since $a \in K$ and $b$ bounds $K$ above, $c = \sup K \in [a, b]$ exists (*axiom of completeness*).
  2. If $f(c) < 0$, then $c < b$ and $f < 0$ on $[c, c + \delta)$ for some $\delta > 0$, yielding $x \in K$ with $x > c$ (*continuity / sign preservation*).
  3. If $f(c) > 0$, then $c > a$ and $f > 0$ on $(c - \delta, c]$ for some $\delta > 0$, making $c - \delta$ a smaller upper bound for $K$ (*continuity / sign preservation*).
  4. Conclude $f(c) = 0$ (*trichotomy*), which forces $c \in (a, b)$ since $f(a) < 0 < f(b)$.
- **Method:** Supremum-of-sublevel-set contradiction.
<!--SR:!fsrs,2026-12-09T02:08:41.933Z,8,8.2956,1,2,1,0,0,2026-12-01T02:08:41.933Z-->
    
- Invoke the Axiom of completeness to set $c = \sup K$.
    
- Rule out $f(c) > 0$: continuity implies a neighborhood where $f(x) > 0$, making $c - \delta$ an upper bound, contradicting $c = \sup K$.
    
- Rule out $f(c) < 0$: continuity implies a neighborhood where $f(x) < 0$, yielding elements of $K$ greater than $c$, contradicting $c$ as an upper bound.
    
- Conclude by trichotomy that $f(c) = 0$.
