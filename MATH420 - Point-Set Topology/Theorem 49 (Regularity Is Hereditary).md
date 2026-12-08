
> [!thm] [Theorem 49 (Regularity Is Hereditary)](Theorem%2049%20%28Regularity%20Is%20Hereditary%29.md): Let $(X,\mathcal{T})$ be a regular space and $Y\subseteq X$. Then the subspace $(Y,\mathcal{T}_Y)$ is regular. The same conclusion holds for $T_3$-spaces.

> [!rem] Only the regular case is proved in the supplied pages.

###### Proof.
> [!pf] *Proof.* Let $K$ be closed in $Y$ and $y\in Y\setminus K$. There is a closed set $F\subseteq X$ such that $K=F\cap Y$. Since $y\in Y$ and $y\notin F\cap Y$, we have $y\notin F$. By regularity of $X$, there are disjoint open sets $U,V\in\mathcal{T}$ with $y\in U$ and $F\subseteq V$. Then $y\in U\cap Y\in\mathcal{T}_Y$ and $K=F\cap Y\subseteq V\cap Y\in\mathcal{T}_Y$, while $(U\cap Y)\cap(V\cap Y)=(U\cap V)\cap Y=\emptyset$. Hence $Y$ is regular.$\blacksquare$

###### Dependencies.
- [Definition 01 (Topological Space)](Definition%2001%20%28Topological%20Space%29.md)
- Regular Spaces {unresolved}
- $T_3$ Spaces {unresolved}
- [Theorem 28 (Subspace Topology)](Theorem%2028%20%28Subspace%20Topology%29.md)
- [Proposition 09 (Closed Sets in Subspaces)](Proposition%2009%20%28Closed%20Sets%20in%20Subspaces%29.md)
- [Definition 41 (T1 Spaces)](Definition%2041%20%28T1%20Spaces%29.md)
- [Theorem 45 (Hereditary Separation Axioms)](Theorem%2045%20%28Hereditary%20Separation%20Axioms%29.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 10-Lecture 3.pdf](_attachments/420-Week%2010-Lecture%203.pdf) (pp. 263 (1), 263(a) (2)).

#mathematics #point-set-topology #theorem
