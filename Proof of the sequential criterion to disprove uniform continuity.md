---
parent: "[[Understanding Analysis - 4.4 Continuous Functions on Compact Sets]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-27
---
Prove: A function $f : A \to \mathbf{R}$ fails to be uniformly continuous on $A$ if and only if there exists $\epsilon_0 > 0$ and sequences $(x_n), (y_n) \subseteq A$ satisfying $\lim \vert{}x_n - y_n\vert{} = 0$ while $\vert{}f(x_n) - f(y_n)\vert{} \ge \epsilon_0$.
#### Notes
1. Negate uniform continuity: $\exists \epsilon_0 > 0,\ \forall \delta > 0,\ \exists x, y \in A$ with $|x - y| < \delta$ and $|f(x) - f(y)| \ge \epsilon_0$.
2. ($\Rightarrow$) Set $\delta = 1/n$ to pick $x_n, y_n \in A$; apply Squeeze Theorem to $0 \le |x_n - y_n| < 1/n$.
3. ($\Leftarrow$) Fix arbitrary $\delta > 0$; $\lim |x_n - y_n| = 0 \implies \exists N$ with $|x_N - y_N| < \delta$ and $|f(x_N) - f(y_N)| \ge \epsilon_0$.
<!--SR:!fsrs,2026-12-09T01:58:37.875Z,8,8.2956,1,2,1,0,0,2026-12-01T01:58:37.875Z-->
    
- Backward: Assume sequences exist. For any candidate $\delta > 0$, select $N$ such that $\vert{}x_N - y_N\vert{} < \delta$.
    
- Conclude that $\vert{}f(x_N) - f(y_N)\vert{} \ge \epsilon_0$ demonstrates no $\delta$ satisfies the uniform continuity condition.
