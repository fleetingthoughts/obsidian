---
parent: "[[Understanding Analysis - 5.2 Derivatives and the Intermediate Value Property]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch5
date_created: 2026-10-03
---
Prove: If $f$ is differentiable on an interval $[a, b]$, and if $\alpha$ satisfies $f'(a) < \alpha < f'(b)$, then there exists a point $c \in (a, b)$ where $f'(c) = \alpha$.
#### Notes
**Strategy:** Direct proof shifting the target slope to $0$ via an auxiliary function $g$ and locating an interior minimum where $g'(c) = 0$.

**Pivots:**
- Define $g(x) = f(x) - \alpha x$ on $[a, b]$; then $g$ is differentiable—hence continuous—on $[a, b]$ with $g'(x) = f'(x) - \alpha$ *(differentiability implies continuity)*.
- Since $g$ is continuous on the compact interval $[a, b]$, $g$ attains a global minimum at some $c \in [a, b]$ *(extreme value theorem)*.
- Because $g'(a) < 0$ and $g'(b) > 0$, there exist $x_1, x_2 \in (a, b)$ with $g(x_1) < g(a)$ and $g(x_2) < g(b)$, ruling out $c = a$ and $c = b$ *(definition of one-sided derivative)*.
- Thus $c \in (a, b)$ is an interior minimum of $g$, forcing $g'(c) = 0$ and hence $f'(c) = \alpha$ *(interior extremum theorem)*.

**Method:** Auxiliary linear shift to an interior extremum.
<!--SR:!fsrs,2026-12-12T01:36:42.258Z,8,8.2956,1,2,1,0,0,2026-12-04T01:36:42.258Z-->
    
- Because $g'(a) < 0$ and $g'(b) > 0$, show $g$ cannot attain its minimum at $a$ or $b$.
    
- By the Extreme Value Theorem, $g$ attains a minimum at some interior point $c \in (a, b)$.
    
- Apply the Interior Extremum Theorem to $g$ at $c$ to obtain $g'(c) = 0 \implies f'(c) = \alpha$.
