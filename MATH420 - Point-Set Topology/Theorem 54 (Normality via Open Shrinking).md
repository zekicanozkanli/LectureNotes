
> [!thm] [Theorem 54 (Normality via Open Shrinking)](Theorem%2054%20%28Normality%20via%20Open%20Shrinking%29.md): A topological space $(X,\mathcal{T})$ is normal if and only if, for every closed $F\subseteq X$ and every open $V$ containing $F$, there is an open set $U$ such that $F\subseteq U\subseteq\overline{U}\subseteq V$.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) Let $F$ be closed and $V$ open with $F\subseteq V$. The sets $F$ and $X\setminus V$ are disjoint and closed. By normality there are disjoint open sets $U,G$ with $F\subseteq U$ and $X\setminus V\subseteq G$. Since $U\cap G=\emptyset$, we have $U\subseteq X\setminus G$. The set $X\setminus G$ is closed, so
>
> $$
> F\subseteq U\subseteq\overline{U}\subseteq X\setminus G=\overline{X\setminus G}\subseteq V.
> $$
>
> ($\Leftarrow$) Let $K_1,K_2$ be disjoint closed subsets of $X$. Since $K_1\subseteq X\setminus K_2$ and $X\setminus K_2$ is open, there is an open $U$ with $K_1\subseteq U\subseteq\overline{U}\subseteq X\setminus K_2$. Thus $K_1\subseteq U$ and $K_2\subseteq X\setminus\overline{U}$, where both sets are open. Moreover, $U\cap(X\setminus\overline{U})=U\cap(X\setminus U)^\circ=\emptyset$. Hence $X$ is normal.$\blacksquare$

###### Dependencies.
- [Definition 44 (Normal and T4 Spaces)](Definition%2044%20%28Normal%20and%20T4%20Spaces%29.md)
- [Definition 02 (Closed Sets)](Definition%2002%20%28Closed%20Sets%29.md)
- [Definition 19 (Closure)](Definition%2019%20%28Closure%29.md)
- [Theorem 12 (Closure Properties)](Theorem%2012%20%28Closure%20Properties%29.md)
- [0-Preliminaries](0-Preliminaries.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 1.pdf](_attachments/420-Week%2011-Lecture%201.pdf) (pp. 271 (4), 272 (5)).

#mathematics #point-set-topology #theorem
