
> [!prop] [Proposition 09 (Annihilators and Closed Spans)](Proposition%2009%20%28Annihilators%20and%20Closed%20Spans%29.md) — For every subset $A$ of a normed space $E$,
>
> $$
> \overline{\operatorname{span}A}=(A^{\perp})_{\perp}.
> $$
>

###### Proof.
> [!pf] *Proof.* ($\subseteq$) Let $x\in A$ and $u\in A^{\perp}$. Then $u(x)=0$, so $x\in(A^{\perp})_{\perp}$. Thus $A\subseteq(A^{\perp})_{\perp}$. Since $(A^{\perp})_{\perp}$ is a closed linear subspace,
>
> $$
> \operatorname{span}A\subseteq(A^{\perp})_{\perp},\qquad
> \overline{\operatorname{span}A}\subseteq(A^{\perp})_{\perp}.
> $$
>
> ($\supseteq$) Suppose there is $x_{0}\in(A^{\perp})_{\perp}\setminus\overline{\operatorname{span}A}$. Put $M=\overline{\operatorname{span}A}$. By [Proposition 07 (Separation from Closed Subspaces)](Proposition%2007%20%28Separation%20from%20Closed%20Subspaces%29.md), there is a bounded linear functional $f\colon E\to\mathbb{K}$ such that $f(x)=0$ for every $x\in M$ and $f(x_{0})=1$. Since $A\subseteq M$, we have $f\in A^{\perp}$. But $x_{0}\in(A^{\perp})_{\perp}$ then gives $f(x_{0})=0$, a contradiction. This proves the reverse inclusion. $\blacksquare$

###### Dependencies.
- [Definition 12 (Annihilators)](Definition%2012%20%28Annihilators%29.md)
- [Exercise 06 (Closedness of Preannihilators)](Exercises/Exercise%2006%20%28Closedness%20of%20Preannihilators%29.md)
- [Proposition 07 (Separation from Closed Subspaces)](Proposition%2007%20%28Separation%20from%20Closed%20Subspaces%29.md)

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph 3.

#mathematics #functional-analysis #proposition
