---
parent: "[[Understanding Analysis - 4.5 Intermediate Value Theorem]]"
tags:
  - "#flashcard"
  - micro/math/abbott/ch4
date_created: 2026-09-29
---
Prove: Let $f : G \to \mathbf{R}$ be continuous. If $E \subseteq G$ is connected, then $f(E)$ is connected.
#### Notes
- **Strategy:** Proceed by contradiction: assume $f(E)$ admits a separation and pull it back via $f^{-1}$ to separate $E$.
- **Pivots:**
  1. Assume $f(E) = A \cup B$ with $A, B$ nonempty and $\overline{A} \cap B = A \cap \overline{B} = \emptyset$, and define $C = E \cap f^{-1}(A)$ and $D = E \cap f^{-1}(B)$.
  2. Then $E = C \cup D$, and both $C, D$ are nonempty since $A, B$ are nonempty subsets of $f(E)$ (*definition of preimage*).
  3. If $x \in \overline{C} \cap D$, pick $(c_n) \subseteq C$ with $c_n \to x$; continuity at $x \in E \subseteq G$ yields $f(c_n) \to f(x) \in \overline{A} \cap B$, contradicting $\overline{A} \cap B = \emptyset$ (*sequential characterization of closure and continuity*).
  4. By symmetry $C \cap \overline{D} = \emptyset$, so $E = C \cup D$ separates $E$, contradicting connectedness (*definition of separated sets*).
- **Method:** Preimage pullback of a separation.
<!--SR:!fsrs,2026-12-09T02:34:22.327Z,8,8.2956,1,2,1,0,0,2026-12-01T02:34:22.327Z-->
    
- Define preimages $C = \{x \in E : f(x) \in A\}$ and $D = \{x \in E : f(x) \in B\}$, noting they are nonempty, disjoint, and $E = C \cup D$.
    
- Apply the sequential characterization of connectedness to $E = C \cup D$ to find a sequence in $C$ converging to a limit in $D$ (or vice versa).
    
- Apply the continuity of $f$ to show the sequence maps to limits violating the separation condition of $A$ and $B$, establishing $f(E)$ is connected.
