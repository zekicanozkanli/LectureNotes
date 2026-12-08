
> [!thm] [Theorem 50 (Products of Regular Spaces)](Theorem%2050%20%28Products%20of%20Regular%20Spaces%29.md): Let $(X,\mathcal{T})$ and $(Y,\mathcal{V})$ be nonempty topological spaces. Their product $(X\times Y,\mathcal{T}\times\mathcal{V})$ is regular if and only if both factors are regular. Likewise, the product is a $T_3$-space if and only if both factors are $T_3$-spaces.

> [!rem] The source omits the nonemptiness required to infer the properties of both factors from the product. Only the regular case is proved.

> [!rem] In the forward proof, the source incorrectly infers $U_a\times Y\subseteq O_2$ from openness; the argument below uses rectangles through a fixed $y$. In the reverse proof, the final disjointness formula must use $U\times V$, rather than $G\times H$.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) Assume that $X\times Y$ is regular. Let $K$ be closed in $X$ and $x\notin K$, and fix $y\in Y$. The set $K\times Y$ is closed in the product and $(x,y)\notin K\times Y$. There are disjoint product-open sets $O_1,O_2$ with $(x,y)\in O_1$ and $K\times Y\subseteq O_2$. Choose $U\in\mathcal{T}$ and $V\in\mathcal{V}$ with $(x,y)\in U\times V\subseteq O_1$. For each $a\in K$, choose $U_a\in\mathcal{T}$ and $V_a\in\mathcal{V}$ with $(a,y)\in U_a\times V_a\subseteq O_2$, and put $U'=\bigcup_{a\in K}U_a$. Then $K\subseteq U'\in\mathcal{T}$. If $c\in U\cap U'$, then $(c,y)\in O_1\cap O_2$, a contradiction. Thus $x\in U$, $K\subseteq U'$ and $U\cap U'=\emptyset$, so $X$ is regular. Similarly, $Y$ is regular.
>
> ($\Leftarrow$) Suppose that both factors are regular. Let $K$ be closed in $X\times Y$ and $(x,y)\notin K$. Since $K=\overline{K}$, there are $G\in\mathcal{T}$ and $H\in\mathcal{V}$ with $(x,y)\in G\times H$ and $(G\times H)\cap K=\emptyset$. The set $X\setminus G$ is closed and does not contain $x$. By regularity, there are disjoint $U,U'\in\mathcal{T}$ with $x\in U$ and $X\setminus G\subseteq U'$. Similarly, there are disjoint $V,V'\in\mathcal{V}$ with $y\in V$ and $Y\setminus H\subseteq V'$. Hence $(x,y)\in U\times V$. For $(a,b)\in K$, we have $(a,b)\notin G\times H$, so $a\in X\setminus G$ or $b\in Y\setminus H$. Therefore $a\in U'$ or $b\in V'$, and consequently
>
> $$
> K\subseteq (U'\times Y)\cup(X\times V')\in\mathcal{T}\times\mathcal{V}.
> $$
>
> Finally,
>
> $$
> (U\times V)\cap\bigl[(U'\times Y)\cup(X\times V')\bigr]=\emptyset.
> $$
>
> These disjoint open sets separate $(x,y)$ and $K$. Thus $X\times Y$ is regular.$\blacksquare$

###### Dependencies.
- [Definition 01 (Topological Space)](Definition%2001%20%28Topological%20Space%29.md)
- Regular Spaces {unresolved}
- $T_3$ Spaces {unresolved}
- [Definition 02 (Closed Sets)](Definition%2002%20%28Closed%20Sets%29.md)
- [Definition 12 (Basis For A Topology)](Definition%2012%20%28Basis%20For%20A%20Topology%29.md)
- [Definition 19 (Closure)](Definition%2019%20%28Closure%29.md)
- [Theorem 33 (Product Topology)](Theorem%2033%20%28Product%20Topology%29.md)
- [Theorem 34 (Interior and Closure of Products)](Theorem%2034%20%28Interior%20and%20Closure%20of%20Products%29.md)
- [Definition 41 (T1 Spaces)](Definition%2041%20%28T1%20Spaces%29.md)
- [Theorem 44 (T0 and T1 Products)](Theorem%2044%20%28T0%20and%20T1%20Products%29.md)
- [0-Preliminaries](0-Preliminaries.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 10-Lecture 3.pdf](_attachments/420-Week%2010-Lecture%203.pdf) (pp. 263 (1), 264 (3), 265 (4), 266 (5)).

#mathematics #point-set-topology #theorem
