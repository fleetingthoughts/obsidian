---
parent: "[[Understanding Analysis - 4.4 Continuous Functions on Compact Sets]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-27
---
Prove: If $f : A \to \mathbf{R}$ is continuous on $A$ and $K \subseteq A$ is compact, then $f(K)$ is compact.
#### Notes
1. Let $(y_n)$ be an arbitrary sequence in $f(K)$. For each $n \in \mathbb{N}$, choose $x_n \in K$ such that $f(x_n) = y_n$.
2. Since $K$ is compact, $(x_n)$ contains a convergent subsequence $(x_{n_k})$ with limit $x \in K$.
3. Since $f$ is continuous at $x \in K \subseteq A$, sequential continuity gives $\lim_{k \to \infty} f(x_{n_k}) = f(x)$.
4. Thus $(y_{n_k}) = (f(x_{n_k}))$ is a subsequence of $(y_n)$ converging to $f(x) \in f(K)$, so $f(K)$ is compact.
<!--SR:!fsrs,2026-12-09T01:48:01.211Z,8,8.2956,1,2,1,0,0,2026-12-01T01:48:01.211Z-->
    
- Use the compactness of $K$ to extract a convergent subsequence $x_{n_k} \to x \in K$.
    
- Apply sequential continuity of $f$ at $x$ to deduce $y_{n_k} \to f(x)$.
    
- Conclude $f(x) \in f(K)$, showing every sequence in $f(K)$ has a convergent subsequence, rendering $f(K)$ compact.
