
> [!ex] [[Exercise 3.1.1(8) (Verification of Measure Examples)]]: Convince yourself that the functions in [Example 3.8](../Definition%2010%20%28Measure%29.md) are really measures.

###### Proof.
> [!pf] *Proof.* (iii. Dirac measure) Since $p\notin\varnothing$, we have $\delta_p(\varnothing)=0$. Let $(A_n)_{n=1}^{\infty}$ be a sequence of pairwise disjoint subsets of $X$.
>
> (Case I ($p\notin\bigcup_{n=1}^{\infty}A_n$)) Then $p\notin A_n$ for every $n$, so $\delta_p(A_n)=0$ for every $n$. Hence $\delta_p(\bigcup_{n=1}^{\infty}A_n)=0=\sum_{n=1}^{\infty}\delta_p(A_n)$.
>
> (Case II ($p\in\bigcup_{n=1}^{\infty}A_n$)) There is an index $k$ such that $p\in A_k$. Pairwise disjointness makes this index unique, so $\delta_p(A_k)=1$ and $\delta_p(A_n)=0$ for $n\ne k$. Therefore
>
> $$
> \delta_p\left(\bigcup_{n=1}^{\infty}A_n\right)=1=\sum_{n=1}^{\infty}\delta_p(A_n).
> $$
>
> Thus $\delta_p$ is countably additive and is a measure on $\mathcal P(X)$. $\blacksquare$

> [!pf] *Proof.* (iv. Normalized counting measure) Let $X$ be finite and nonempty. Since $|\varnothing|=0$ and $|X|>0$, we have $\mu_{\mathrm{fin}}(\varnothing)=0$. Let $(A_n)_{n=1}^{\infty}$ be a sequence of pairwise disjoint subsets of $X$. At most $|X|$ of the sets $A_n$ can be nonempty, so the following sums have only finitely many nonzero terms. Additivity of cardinality for disjoint finite sets gives
>
> $$
> \mu_{\mathrm{fin}}\left(\bigcup_{n=1}^{\infty}A_n\right)
> =\frac{\left|\bigcup_{n=1}^{\infty}A_n\right|}{|X|}
> =\frac{\sum_{n=1}^{\infty}|A_n|}{|X|}
> =\sum_{n=1}^{\infty}\mu_{\mathrm{fin}}(A_n).
> $$
>
> Thus $\mu_{\mathrm{fin}}$ is countably additive and is a measure on $\mathcal P(X)$. $\blacksquare$

###### Dependencies.
- [[Definition 10 (Measure)]]

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 11 (11), 13 (13)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Example 3.8; Section 3.1.1(8).

#mathematics #measure-theory #exercise
