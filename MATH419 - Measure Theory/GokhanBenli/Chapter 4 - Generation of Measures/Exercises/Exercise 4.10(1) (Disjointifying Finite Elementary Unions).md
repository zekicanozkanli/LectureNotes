
> [!ex] [[Exercise 4.10(1) (Disjointifying Finite Elementary Unions)]]: Suppose $\mathcal{E}\subseteq\mathcal{P}(X)$ satisfies
>
> (a) $\varnothing\in\mathcal{E}$,
>
> (b) $\mathcal{E}$ is closed under finite intersections,
>
> (c) If $E\in\mathcal{E}$, then $E^c$ is a finite disjoint union of members of $\mathcal{E}$.
>
> Let $\mathcal{A}=\left\{A\subseteq X\mid A=\bigsqcup_{i=1}^{n}E_i,\text{ where }E_1,\ldots,E_n\in\mathcal{E}\text{ are disjoint}\right\}$ and $\mathcal{B}=\left\{A\subseteq X\mid A=\bigcup_{i=1}^{n}E_i,\text{ where }E_1,\ldots,E_n\in\mathcal{E}\right\}$. Show that $\mathcal{A}=\mathcal{B}$.

###### Proof.
> [!pf] *Proof.* Every finite disjoint union of members of $\mathcal E$ is also a finite union of members of $\mathcal E$. Hence
>
> $$
> \mathcal A\subseteq\mathcal B.
> $$
>
> Conversely, let $B\in\mathcal B$. Then
>
> $$
> B=\bigcup_{i=1}^{n}E_i
> \qquad\text{for some }E_1,\ldots,E_n\in\mathcal E.
> $$
>
> By [Proposition 2 (Algebra from an Elementary Family)](../Proposition%202%20%28Algebra%20from%20an%20Elementary%20Family%29.md), $\mathcal A$ is an algebra containing $\mathcal E$. Thus each $E_i\in\mathcal A$, and closure under finite unions implies $B\in\mathcal A$. Therefore $\mathcal B\subseteq\mathcal A$, proving $\mathcal A=\mathcal B$.$\blacksquare$

###### Dependencies.
- [[Proposition 2 (Algebra from an Elementary Family)]]
- [Definition 25 (Algebra of Sets)](../Definition%2025%20%28Algebra%20of%20Sets%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 34 (34)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Exercises 4.10(1).

[3] OpenAI. (2026, November 3). *Proof of Exercise 20 using Proposition 4.2* [Chat response selected by the user].

[4] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 34 (34)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 4.10(1).

#mathematics #measure-theory #exercise
