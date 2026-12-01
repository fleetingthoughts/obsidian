---
parent: "[[Understanding Analysis - 4.4 Continuous Functions on Compact Sets]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-27
---
Prove: A function that is continuous on a compact set $K$ is uniformly continuous on $K$.
#### Notes
- **Strategy:** Assume $f$ is not uniformly continuous on $K$, extract a convergent subsequence via compactness, and contradict continuity at the limit.
- **Pivots:**
  1. Negating uniform continuity yields $\epsilon_0 > 0$ and sequences $(x_n), (y_n)$ in $K$ with $|x_n - y_n| < 1/n$ and $|f(x_n) - f(y_n)| \geq \epsilon_0$ for all $n$ (*negation of uniform continuity*).
  2. Extract a subsequence $(x_{n_k}) \to x \in K$ (*sequential compactness of $K$*).
  3. Because $|y_{n_k} - x| \leq |y_{n_k} - x_{n_k}| + |x_{n_k} - x| \to 0$, we also have $y_{n_k} \to x$ (*triangle inequality / squeeze theorem*).
  4. Continuity at $x$ gives $f(x_{n_k}) \to f(x)$ and $f(y_{n_k}) \to f(x)$, forcing $|f(x_{n_k}) - f(y_{n_k})| \to 0$ and contradicting $|f(x_{n_k}) - f(y_{n_k})| \geq \epsilon_0$ (*sequential criterion for continuity*).
- **Method:** Sequential negation and compactness extraction.
<!--SR:!fsrs,2026-12-09T02:32:27.841Z,8,8.2956,1,2,1,0,0,2026-12-01T02:32:27.841Z-->
    
- Apply the sequential criterion to obtain $(x_n), (y_n) \subseteq K$ with $\vert{}x_n - y_n\vert{} \to 0$ and $\vert{}f(x_n) - f(y_n)\vert{} \ge \epsilon_0$.
    
- Use compactness to extract a convergent subsequence $x_{n_k} \to x \in K$. Limit theorems force $y_{n_k} \to x$.
    
- Apply continuity at $x$ to show both $f(x_{n_k})$ and $f(y_{n_k})$ converge to $f(x)$.
    
- Deduce $\lim \vert{}f(x_{n_k}) - f(y_{n_k})\vert{} = 0$, contradicting the $\epsilon_0$ separation.