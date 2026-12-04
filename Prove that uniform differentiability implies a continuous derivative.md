---
parent: "[[Understanding Analysis - 5.2 Derivatives and the Intermediate Value Property]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch5
date_created: 2026-10-03
---
Prove: If $f$ is uniformly differentiable on an interval $A$, then $f'$ is continuous on $A$.
#### Notes
**Strategy:** Direct $\varepsilon$-$\delta$ proof showing $f'$ is uniformly continuous on $A$ by bridging $f'(x)$ and $f'(y)$ through their shared difference quotient.

**Pivots:**
- Fix $\varepsilon > 0$; choose $\delta > 0$ so $0 < |x - y| < \delta$ implies $\left|\frac{f(y) - f(x)}{y - x} - f'(x)\right| < \frac{\varepsilon}{2}$ for all $x, y \in A$ *(definition of uniform differentiability)*.
- Swap $x$ and $y$ using $\frac{f(x) - f(y)}{x - y} = \frac{f(y) - f(x)}{y - x}$ to obtain $\left|\frac{f(y) - f(x)}{y - x} - f'(y)\right| < \frac{\varepsilon}{2}$ *(symmetry of the difference quotient)*.
- Conclude $|f'(x) - f'(y)| \le \left|f'(x) - \frac{f(y) - f(x)}{y - x}\right| + \left|\frac{f(y) - f(x)}{y - x} - f'(y)\right| < \varepsilon$ whenever $|x - y| < \delta$ (trivially for $x = y$), establishing uniform continuity—and thus continuity—of $f'$ on $A$ *(triangle inequality)*.

**Method:** Symmetric difference-quotient bridge.
<!--SR:!fsrs,2026-12-04T01:09:00.591Z,0,0.212,6.4133,1,1,0,0,2026-12-04T01:08:00.591Z-->
