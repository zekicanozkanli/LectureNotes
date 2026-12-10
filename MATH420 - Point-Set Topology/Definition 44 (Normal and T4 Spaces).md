
> [!def] [Definition 44 (Normal and T4 Spaces)](Definition%2044%20%28Normal%20and%20T4%20Spaces%29.md): A topological space $(X,\mathcal{T})$ is **normal** if it satisfies:  
> i. For any disjoint closed subsets $F_1,F_2\subseteq X$, there exist disjoint open sets $U,V\in\mathcal{T}$ such that $F_1\subseteq U$ and $F_2\subseteq V$.  
> A normal $T_1$-space is called a **$T_4$-space**.

> [!rem] A normal space need not be a $T_0$-space, let alone a $T_3$-space.

###### Examples.
> [!eg] Ex. 1: Let $X=\{a,b,c\}$ and $\mathcal{T}=\{\emptyset,\{a\},\{b,c\},X\}$. This space is normal but is not $T_0$. Its closed sets are exactly $\emptyset,\{a\},\{b,c\},X$. The disjoint nonempty closed sets $\{a\}$ and $\{b,c\}$ are themselves disjoint open sets, so they have the required separation.

> [!eg] Ex. 2: The Sierpiński space $X=\{a,b\}$ with $\mathcal{T}=\{\emptyset,\{a\},X\}$ is normal but is not regular. Its closed sets are $\emptyset,\{b\},X$. There are no disjoint nonempty closed sets, so normality holds vacuously for such pairs. However, $a\notin\{b\}$; the open neighbourhoods of $a$ are $\{a\}$ and $X$, while the only open set containing $\{b\}$ is $X$. Thus the point $a$ and the closed set $\{b\}$ cannot be separated by disjoint open sets.

###### Dependencies.
- [Definition 01 (Topological Space)](Definition%2001%20%28Topological%20Space%29.md)
- [Definition 02 (Closed Sets)](Definition%2002%20%28Closed%20Sets%29.md)
- [Definition 41 (T1 Spaces)](Definition%2041%20%28T1%20Spaces%29.md)
- [Definition 40 (T0 Spaces)](Definition%2040%20%28T0%20Spaces%29.md)
- $T_3$ Spaces {unresolved}
- Regular Spaces {unresolved}

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 10-Lecture 3.pdf](_attachments/420-Week%2010-Lecture%203.pdf) (pp. 266 (5), 267 (6)).

[3] [420-Week 11-Lecture 1.pdf](_attachments/420-Week%2011-Lecture%201.pdf) (pp. 268 (1), 269 (2)).

#mathematics #point-set-topology #definition
