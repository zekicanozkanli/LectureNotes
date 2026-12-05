
> [!ex] [Exercise 6.14(1) (Uniqueness of Standard Representation)](Exercise%206.14%281%29%20%28Uniqueness%20of%20Standard%20Representation%29.md): Show that the standard representation of a simple function is unique.

###### Proof.
> [!pf] *Proof.* Suppose $\varphi$ has two standard representations in the sense of [Definition 39 (Simple Function)](../Definition%2039%20%28Simple%20Function%29.md).
>
> $$
> \varphi=\sum_{i=1}^{m}r_i\chi_{E_i}
>        =\sum_{j=1}^{n}s_j\chi_{F_j}.
> $$
>
> Since the $E_i$ form a partition of $X$ and the $r_i$ are pairwise distinct, $\varphi(x)=r_i$ if and only if $x\in E_i$. Thus $E_i=\varphi^{-1}(\{r_i\})$. Similarly, $F_j=\varphi^{-1}(\{s_j\})$.
>
> The sets in each partition are nonempty and cover $X$, so both coefficient sets equal $\varphi(X)$. Hence $m=n$. Because both lists are strictly increasing, $r_i=s_i$ for every $i$. It follows that $E_i=\varphi^{-1}(\{r_i\})=\varphi^{-1}(\{s_i\})=F_i$ for every $i$. Therefore, the two standard representations coincide.$\blacksquare$

###### Dependencies.
- [Definition 39 (Simple Function)](../Definition%2039%20%28Simple%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 43 (43), 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 43 (43), 49 (49)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Definition 6.1: uniqueness exercise; Exercises 6.14(1).

#mathematics #measure-theory #exercise
