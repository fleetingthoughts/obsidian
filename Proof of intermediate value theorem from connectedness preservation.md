---
parent: "[[Understanding Analysis - 4.5 Intermediate Value Theorem]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-29
---
Prove by preservation of connectedness: Let $f : [a, b] \to \mathbf{R}$ be continuous. If $L$ is strictly between $f(a)$ and $f(b)$, then there exists a point $c \in (a, b)$ where $f(c) = L$.
#### Notes
- **Strategy:** Use the connectedness of $f([a, b])$ to rule out $L \notin f([a, b])$ by constructing a separation around $L$.
- **Pivots:**
  1. Since $[a, b]$ is connected and $f$ is continuous, $E = f([a, b])$ is connected (*preservation of connectedness*).
  2. Assume $L \notin E$, and partition $E = A \cup B$ with $A = E \cap (-\infty, L)$ and $B = E \cap (L, \infty)$.
  3. Both $A$ and $B$ are nonempty (as $L$ lies strictly between $f(a)$ and $f(b)$) and satisfy $\overline{A} \cap B = \emptyset$ and $A \cap \overline{B} = \emptyset$, forming a separation that contradicts the connectedness of $E$ (*definition of separated sets*).
  4. Conclude $L = f(c)$ for some $c \in [a, b]$, and $L \notin \{f(a), f(b)\}$ forces $c \in (a, b)$.
- **Method:** Image connectedness and cut-point separation.
<!--SR:!fsrs,2026-12-09T02:09:46.978Z,8,8.2956,1,2,1,0,0,2026-12-01T02:09:46.978Z-->
