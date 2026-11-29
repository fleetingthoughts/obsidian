---
parent: "[[Linear Algebra by Friedberg, Insel, and Spence - 2.4 Invertibility and Isomorphisms]]"
tags:
  - "#flashcard"
  - micro/math/friedberg/ch2
date_created: 2026-09-23
---
Prove the following: Let $T: V \to W$ be a linear transformation from an $n$-dimensional vector space $V$ to an $m$-dimensional vector space $W$, and let $\beta$ and $\gamma$ be ordered bases for $V$ and $W$, respectively. Then $\text{rank}(T) = \text{rank}(L_A)$ and $\text{nullity}(T) = \text{nullity}(L_A)$, where $A = [T]_\beta^\gamma$. It is helpful to first prove the fact that isomorphisms preserve the dimensions of a subspace, which is proved by showing that $T$ is an isomorphism if it preserves the basis.
#### Notes
1. Let $F$ be the underlying field, and introduce the coordinate isomorphisms $\phi_\beta : V \to F^n$ and $\phi_\gamma : W \to F^m$.
2. Invoke the fundamental matrix-representation identity $\phi_\gamma \circ T = L_A \circ \phi_\beta$.
3. Show $\phi_\gamma(R(T)) = R(L_A)$: apply the identity and the surjectivity of $\phi_\beta$ to obtain $\phi_\gamma(T(V)) = L_A(\phi_\beta(V)) = L_A(F^n) = R(L_A)$.
4. Conclude $\operatorname{rank}(T) = \operatorname{rank}(L_A)$, because the restriction of the isomorphism $\phi_\gamma$ to $R(T)$ is an isomorphism onto $R(L_A)$ and thus preserves dimension.
5. Apply the Dimension Theorem to $T$ and $L_A$: since $\dim(V) = n = \dim(F^n)$ and $\operatorname{rank}(T) = \operatorname{rank}(L_A)$, it follows that $\operatorname{nullity}(T) = \operatorname{nullity}(L_A)$. *(Alternatively, prove $\phi_\beta(N(T)) = N(L_A)$ using the injectivity of $\phi_\gamma$.)*
<!--SR:!fsrs,2026-11-29T04:15:16.950Z,0,0.212,6.4133,1,1,0,0,2026-11-29T04:14:16.950Z-->
    
- For rank: Demonstrate that $\phi_\gamma(R(T)) = R(L_A)$ using the fact that $\phi_\beta$ is surjective. Apply the dimension-preserving property of the isomorphism $\phi_\gamma$ to conclude $\dim(R(T)) = \dim(R(L_A))$.
    
- For nullity: Either show $\phi_\beta(N(T)) = N(L_A)$ and use the dimension-preserving property of $\phi_\beta$, or invoke the Dimension Theorem (Rank-Nullity) on both $T$ and $L_A$, noting their domains share dimension $n$.
