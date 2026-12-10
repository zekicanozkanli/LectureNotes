
> [!ex] [Exercise 116 (Separability of Cofinite Spaces)](Exercise%20116%20%28Separability%20of%20Cofinite%20Spaces%29.md): Let $(X,\mathcal{T})$ be the cofinite topological space. Show that $(X,\mathcal{T})$ is separable.

###### Proof.
> [!pf] *Proof.* (Case I ($X$ is countable)) The set $X$ itself is a countable dense subset, so $(X,\mathcal{T})$ is separable. (Case II ($X$ is uncountable)) A subset $K\subseteq X$ is closed if and only if $X\setminus K$ is open, equivalently if and only if $X\setminus K=\emptyset$ or $K$ is finite. Thus the closed sets are $X$ and the finite subsets, and for every $A\subseteq X$,
>
> $$
> \overline{A}=\begin{cases}A,&\text{if }A\text{ is finite},\\ X,&\text{if }A\text{ is infinite}.\end{cases}
> $$
>
> Since $X$ is uncountable, it contains a countably infinite subset $A$. Then $\overline{A}=X$, so $X$ has a countable dense subset and is separable.$\blacksquare$

###### Dependencies.
- [Definition 46 (Separable Spaces)](../Definition%2046%20%28Separable%20Spaces%29.md)
- [Definition 02 (Closed Sets)](../Definition%2002%20%28Closed%20Sets%29.md)
- [Definition 19 (Closure)](../Definition%2019%20%28Closure%29.md)
- [Theorem 12 (Closure Properties)](../Theorem%2012%20%28Closure%20Properties%29.md)
- Countable Sets {unresolved}
- [0-Preliminaries](../0-Preliminaries.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 2.pdf](../_attachments/420-Week%2011-Lecture%202.pdf) (pp. 279 (4), 280 (5)).

#mathematics #point-set-topology #exercise
