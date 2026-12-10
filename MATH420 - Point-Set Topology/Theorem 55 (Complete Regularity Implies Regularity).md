
> [!thm] [Theorem 55 (Complete Regularity Implies Regularity)](Theorem%2055%20%28Complete%20Regularity%20Implies%20Regularity%29.md): Every completely regular topological space is regular.

> [!rem] The converse fails: the lecture names the Tychonoff corkscrew as a regular space that is not completely regular.

###### Proof.
> [!pf] *Proof.* Let $F$ be closed in $X$ and $x\in X\setminus F$. Complete regularity gives a continuous function $f:X\to[0,1]$ with $f(x)=0$ and $f(y)=1$ for every $y\in F$. Give $Y=[0,1]$ the subspace topology $\mathcal{U}_Y$ induced by the usual topology on $\mathbb{R}$. Since $Y$ is Hausdorff and $0\ne1$, there are disjoint $U,V\in\mathcal{U}_Y$ with $0\in U$ and $1\in V$. Continuity gives $f^{-1}(U),f^{-1}(V)\in\mathcal{T}$. Moreover, $f^{-1}(U)\cap f^{-1}(V)=\emptyset$, $x\in f^{-1}(U)$ and $F\subseteq f^{-1}(V)$. Hence $X$ is regular.$\blacksquare$

###### Dependencies.
- [Definition 45 (Complete Regularity and Tychonoff Spaces)](Definition%2045%20%28Complete%20Regularity%20and%20Tychonoff%20Spaces%29.md)
- Regular Spaces {unresolved}
- [Definition 05 (Continuous Functions)](Definition%2005%20%28Continuous%20Functions%29.md)
- [Definition 42 (Hausdorff Spaces)](Definition%2042%20%28Hausdorff%20Spaces%29.md)
- [Theorem 22 (Metric Spaces Are Hausdorff)](Theorem%2022%20%28Metric%20Spaces%20Are%20Hausdorff%29.md)
- [Theorem 28 (Subspace Topology)](Theorem%2028%20%28Subspace%20Topology%29.md)
- [Theorem 45 (Hereditary Separation Axioms)](Theorem%2045%20%28Hereditary%20Separation%20Axioms%29.md)
- [0-Preliminaries](0-Preliminaries.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 1.pdf](_attachments/420-Week%2011-Lecture%201.pdf) (pp. 273 (6), 274 (7), 275 (8)).

#mathematics #point-set-topology #theorem
