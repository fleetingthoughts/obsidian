---
parent: "[[Understanding Analysis - 4.3 Continuous Functions]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-27
---
Prove: Let $f: A \to B$ and $g: B \to \mathbb{R}$. If $\lim_{x \to c} f(x) = q$, $\lim_{y \to q} g(y) = L$, and $f(x) \neq q$ for all $x \neq c$ in some neighborhood of $c$, then $\lim_{x \to c} g(f(x)) = L$
#### Notes
1. Fix $\varepsilon \gt 0$. Apply $\lim_{y \to q} g(y) = L$ to obtain $\delta_1 \gt 0$ such that $y \in B$ and $0 \lt \vert{}y - q\vert{} \lt \delta_1 \implies \vert{}g(y) - L\vert{} \lt \varepsilon$.
2. Apply $\lim_{x \to c} f(x) = q$ with $\delta_1$ to obtain $\delta_2 \gt 0$ such that $x \in A$ and $0 \lt \vert{}x - c\vert{} \lt \delta_2 \implies \vert{}f(x) - q\vert{} \lt \delta_1$.
3. Extract $\delta_3 \gt 0$ from the neighborhood hypothesis so that $x \in A$ and $0 \lt \vert{}x - c\vert{} \lt \delta_3 \implies f(x) \neq q$.
4. Set $\delta = \min(\delta_2, \delta_3)$. For $x \in A$ with $0 \lt \vert{}x - c\vert{} \lt \delta$, both $f(x) \in B$ and $0 \lt \vert{}f(x) - q\vert{} \lt \delta_1$ hold, yielding $\vert{}g(f(x)) - L\vert{} \lt \varepsilon$.
<!--SR:!fsrs,2026-12-09T01:15:26.064Z,8,8.2956,1,2,1,0,0,2026-12-01T01:15:26.064Z-->
    
- Invoke the limit of $f$ at $c$ to find $\delta_2 > 0$ such that $0 < \vert{}x - c\vert{} < \delta_2$ implies $\vert{}f(x) - q\vert{} < \delta_1$.
    
- Restrict $\delta_2$ to the punctured neighborhood where $f(x) \neq q$, ensuring $0 < \vert{}f(x) - q\vert{}$.
    
- Chain the inequalities: for $0 < \vert{}x - c\vert{} < \delta_2$, let $y = f(x)$ to verify $0 < \vert{}f(x) - q\vert{} < \delta_1$, forcing $\vert{}g(f(x)) - L\vert{} < \epsilon$.
