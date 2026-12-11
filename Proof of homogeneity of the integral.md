---
parent: "[[Understanding Analysis - 7.4 Properties of the Integral]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch7
date_created: 2022-08-25
---
Prove: If $f$ is integrable on $[a, b]$ and $k \in \mathbf{R}$, then $kf$ is integrable on $[a, b]$ and $\int_a^b kf = k \int_a^b f$.
#### Notes
- **Strategy:** Direct proof using the Sequential Criterion for Integrability and the Algebraic Limit Theorem, splitting by the sign of $k$.
- **Pivots:**
  - Choose a sequence of partitions $(P_n)$ with $\lim [U(f, P_n) - L(f, P_n)] = 0$ (Sequential Criterion).
  - For $k \ge 0$, use $\sup(kf) = k\sup f$ and $\inf(kf) = k\inf f$ to get $U(kf, P_n) = kU(f, P_n)$ and $L(kf, P_n) = kL(f, P_n)$.
  - For $k < 0$, use $\sup(kf) = k\inf f$ and $\inf(kf) = k\sup f$ to get $U(kf, P_n) = kL(f, P_n)$ and $L(kf, P_n) = kU(f, P_n)$, then pass to limits (Algebraic Limit Theorem).
- **Method:** Sequential criterion with sign-case supremum scaling.
