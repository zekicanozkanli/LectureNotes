
> [!thm] [Theorem 52 (Closed Subspaces of Normal Spaces)](Theorem%2052%20%28Closed%20Subspaces%20of%20Normal%20Spaces%29.md): Let $(X,\mathcal{T})$ be normal and let $Y\subseteq X$ be closed. Then the subspace $(Y,\mathcal{T}_Y)$ is normal.

> [!rem] The ambient closed sets representing disjoint subspace-closed sets need not be disjoint, as asserted in the source; normality is applied to $F_1,F_2$ themselves.

###### Proof.
> [!pf] *Proof.* Let $F_1,F_2$ be disjoint closed subsets of $Y$. There are closed subsets $K_1,K_2\subseteq X$ with $F_1=K_1\cap Y$ and $F_2=K_2\cap Y$. Since $Y$ is closed in $X$, both $F_1$ and $F_2$ are closed in $X$. Normality gives disjoint $U,V\in\mathcal{T}$ with $F_1\subseteq U$ and $F_2\subseteq V$. Then $F_1\subseteq U\cap Y$ and $F_2\subseteq V\cap Y$, where $U\cap Y,V\cap Y\in\mathcal{T}_Y$ and $(U\cap Y)\cap(V\cap Y)=(U\cap V)\cap Y=\emptyset$. Hence $Y$ is normal.$\blacksquare$

###### Dependencies.
- [Definition 44 (Normal and T4 Spaces)](Definition%2044%20%28Normal%20and%20T4%20Spaces%29.md)
- [Theorem 28 (Subspace Topology)](Theorem%2028%20%28Subspace%20Topology%29.md)
- [Proposition 09 (Closed Sets in Subspaces)](Proposition%2009%20%28Closed%20Sets%20in%20Subspaces%29.md)
- [Theorem 30 (Closed Subspaces and Ambient Closedness)](Theorem%2030%20%28Closed%20Subspaces%20and%20Ambient%20Closedness%29.md)
- [0-Preliminaries](0-Preliminaries.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 1.pdf](_attachments/420-Week%2011-Lecture%201.pdf) (pp. 269 (2), 270 (3)).

#mathematics #point-set-topology #theorem
