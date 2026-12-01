---
parent: "[[Understanding Analysis - 4.5 Intermediate Value Theorem]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-29
---
Prove: If $f$ is increasing on $[a, b]$ and satisfies the intermediate value property, then $f$ is continuous on $[a, b]$.
#### Notes
StrategyFix $c \in [a, b]$ and $\varepsilon \gt 0$. Construct $\delta_1, \delta_2 \gt 0$ to bound $f(x)$ within $\varepsilon$ of $f(c)$ on the left and right of $c$.
2. **Left bound ($x \le c$):** If $f(a) \ge f(c) - \varepsilon/2$, set $\delta_1 = 1$. Otherwise, $f(a) \lt f(c) - \varepsilon/2 \lt f(c)$, so the intermediate value property yields $x_1 \in (a, c)$ with $f(x_1) = f(c) - \varepsilon/2$; set $\delta_1 = c - x_1$. In either case, monotonicity gives $f(c) - \varepsilon \lt f(x) \le f(c)$ for all $x \in [a, c]$ with $c - \delta_1 \lt x \le c$.
3. **Right bound ($x \ge c$):** If $f(b) \le f(c) + \varepsilon/2$, set $\delta_2 = 1$. Otherwise, $f(c) \lt f(c) + \varepsilon/2 \lt f(b)$, so the intermediate value property yields $x_2 \in (c, b)$ with $f(x_2) = f(c) + \varepsilon/2$; set $\delta_2 = x_2 - c$. In either case, monotonicity gives $f(c) \le f(x) \lt f(c) + \varepsilon$ for all $x \in [c, b]$ with $c \le x \lt c + \delta_2$.
4. Set $\delta = \min(\delta_1, \delta_2) \gt 0$. For every $x \in [a, b]$ with $\vert{}x - c\vert{} \lt \delta$, the left ($x \le c$) and right ($x \ge c$) bounds yield $\vert{}f(x) - f(c)\vert{} \lt \varepsilon$, establishing continuity on $[a, b]$.
<!--SR:!fsrs,2026-12-09T01:42:34.474Z,8,8.2956,1,2,1,0,0,2026-12-01T01:42:34.474Z-->
    
- Because $f$ is increasing, the left limit $L$ and right limit $R$ exist at $c$, with $L < R$.
    
- Select $y \in (L, R)$ such that $y \neq f(c)$.
    
- Observe $f(x) \le L$ for $x < c$ and $f(x) \ge R$ for $x > c$, meaning $y$ is never attained on $[a, b]$.
    
- Conclude this violates the intermediate value property, forcing continuity at $c$.
