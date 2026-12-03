
> [!lem] [Lemma 13 (Fatou’s Lemma)](Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md): For every sequence $(f_n)$ in $M^+(X,\mathcal{A})$, $\int\liminf_n f_n\,d\mu\le\liminf_n\int f_n\,d\mu$.

###### Motivation.
The increasing-sequence hypothesis is essential for equality in monotone convergence. Fatou’s inequality applies to an arbitrary sequence of nonnegative measurable functions.

###### Examples.
> [!eg] Ex. 1: {unresolved: the source requests the spike convergence analysis without supplying its solution.} (see [Exercise 40 (Shrinking Spikes)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2040%20%28Shrinking%20Spikes%29.md)).

> [!eg] Ex. 2. Pointwise Limit of Continuous Functions. Let $X=[0,1]$ with Lebesgue measure $m$, and set $f_n(x)=x^n$ for $n\ge1$. At each $x$, the sequence decreases from $f_1(x)=x$ to $\mathbf{1}_{\{1\}}(x)$. Hence
>
> $$
> \inf_n f_n=\liminf_n f_n=\limsup_n f_n=\mathbf{1}_{\{1\}},
> \qquad \sup_n f_n(x)=x.
> $$
>
> The limit is discontinuous at $1$ and Borel-measurable because $\{1\}$ is closed in $X$. Since $m(\{1\})=0$, its integral is zero. For every $0<a<1$, we have $\int_X f_n\,dm\le a^n+1-a$ by bounding $f_n$ by $a^n$ on $[0,a]$ and by $1$ on $(a,1]$. Letting $n\to\infty$ and then $a\uparrow1$ shows that the integrals tend to zero. Thus Fatou’s inequality is an equality here.

> [!eg] Ex. 3. Four Distinct Pointwise Extrema. On the same space, let $(f_n(x))_{n\ge1}$ be the sequence $-x,2x,0,x,0,x,\ldots$. Each $f_n$ is continuous. The first two terms determine the infimum and supremum, and the alternating tail determines the limit inferior and limit superior.
>
> $$
> \inf_n f_n(x)=-x,\qquad \sup_n f_n(x)=2x,\qquad
> \liminf_n f_n(x)=0,\qquad \limsup_n f_n(x)=x.
> $$
>
> All four values are distinct for $x>0$. The tail starting at $n=3$ consists of nonnegative functions and has the same pointwise limit inferior. Fatou’s lemma applies to that tail, and both sides are zero because the tail alternates between the zero function and $x\mapsto x$.

###### Proof.
> [!pf] *Proof.* Put $g_n=\inf_{m\ge n}f_m$. These functions are measurable and increase to $\liminf_n f_n$. For $k\le n$, $g_k\le f_n$, so $\int g_k\,d\mu\le\int f_n\,d\mu$, and hence $\int g_k\,d\mu\le\liminf_n\int f_n\,d\mu$ for every $k$. By [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md), $\int\liminf_n f_n\,d\mu=\lim_k\int g_k\,d\mu\le\liminf_n\int f_n\,d\mu$.$\blacksquare$

###### Dependencies.
- [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Lemma 9 (Measurability of Pointwise Extrema)](../Chapter%205%20-%20Measurable%20Functions/Lemma%209%20%28Measurability%20of%20Pointwise%20Extrema%29.md)
- [Lemma 12 (Monotonicity of The Integral)](Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 47 (47)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 47 (47)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Lemma 6.8.

#mathematics #measure-theory #lemma
