
> [!ex] [Exercise 118 (Cofinite Spaces Not First Countable)](Exercise%20118%20%28Cofinite%20Spaces%20Not%20First%20Countable%29.md): Let $X$ be uncountable and let $\mathcal{T}$ be the cofinite topology on $X$. Show that $(X,\mathcal{T})$ is separable but is not first countable.

###### Proof.
> [!pf] *Proof.* The space is separable by [Exercise 116 (Separability of Cofinite Spaces)](Exercise%20116%20%28Separability%20of%20Cofinite%20Spaces%29.md). Suppose, to the contrary, that it is first countable. Fix $x\in X$ and let $\mathfrak{m}(x)=\{B_n\mid n\in\mathbb{Z}^{+}\}$ be a countable neighbourhood base at $x$. Each $B_n$ is a neighbourhood of $x$, so there is an open set $U$ with $x\in U\subseteq B_n$. Then $X\setminus B_n\subseteq X\setminus U$, and $X\setminus U$ is finite. Thus $B_n$ is cofinite and open. Write $B_n=X\setminus S_n$, where $S_n$ is finite and $x\notin S_n$, and set
>
> $$
> S=\bigcup_{n=1}^{\infty}S_n.
> $$
>
> The set $S$ is countable and $x\notin S$. Since $X$ is uncountable, choose $y\in X\setminus S$ with $y\ne x$. The set $X\setminus\{y\}$ is an open neighbourhood of $x$, so some $B_m\in\mathfrak{m}(x)$ satisfies $B_m\subseteq X\setminus\{y\}$. Hence $X\setminus S_m\subseteq X\setminus\{y\}$, which implies $y\in S_m\subseteq S$. This contradicts the choice of $y$. Therefore $X$ is not first countable.$\blacksquare$

###### Dependencies.
- [Definition 46 (Separable Spaces)](../Definition%2046%20%28Separable%20Spaces%29.md)
- [Definition 47 (First and Second Countability)](../Definition%2047%20%28First%20and%20Second%20Countability%29.md)
- [Definition 22 (Neighbourhoods and Neighbourhood Systems)](../Definition%2022%20%28Neighbourhoods%20and%20Neighbourhood%20Systems%29.md)
- [Exercise 77 (Neighbourhoods in Cofinite Spaces)](Exercise%2077%20%28Neighbourhoods%20in%20Cofinite%20Spaces%29.md)
- [Exercise 116 (Separability of Cofinite Spaces)](Exercise%20116%20%28Separability%20of%20Cofinite%20Spaces%29.md)
- Neighbourhood Bases {unresolved}
- Countable Sets {unresolved}
- [0-Preliminaries](../0-Preliminaries.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 3 blackboard photograph](../_attachments/420-Week%2011-Lecture%203/WhatsApp%20Image%202026-12-10%20at%2014.30.07%20%281%29.jpeg).
[3] [420-Week 11-Lecture 3 blackboard photograph](../_attachments/420-Week%2011-Lecture%203/WhatsApp%20Image%202026-12-10%20at%2014.30.07.jpeg).

#mathematics #point-set-topology #exercise
