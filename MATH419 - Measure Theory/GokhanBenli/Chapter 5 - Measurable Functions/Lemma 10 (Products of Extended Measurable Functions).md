
> [!lem] [[Lemma 10 (Products of Extended Measurable Functions)]]: If $f,g\in M(X,\mathcal A)$, then $fg\in M(X,\mathcal A)$.

> [!rem] The convention $0(\pm\infty)=0$ is in force. The sum $f+g$ need not be defined because $\infty+(-\infty)$ is undefined. The lecture states that assigning zero wherever this occurs gives a measurable resulting function.

> [!rem] For $r>0$, the truncation used below can be written as $f_r(x)=\min\{r,\max\{-r,f(x)\}\}$. Its graph follows $f$ wherever $-r\le f(x)\le r$, and lies at the corresponding threshold wherever $f$ falls outside this range. The examples below use $X=\mathbb{R}$ with its Borel $\sigma$-algebra.

###### Examples.
> [!eg] Ex. 1: The truncation at every positive real height is measurable. (see [[MATH419 - Measure Theory/GokhanBenli/Chapter 5 - Measurable Functions/Exercises/Exercise 5.15(2) (Measurability of Truncations).md|Exercise 5.15(2) (Measurability of Truncations)]]).

> [!eg] Ex. 2. Touching both thresholds. Let $f(x)=\sin x$ and $r=1$. Since $-1\le\sin x\le1$ everywhere, $f_1=f$. The maximum and minimum touch the thresholds, and the curve retains its shape there.
>
> ![The sine curve touches both thresholds and coincides with its truncation](../../_attachments/lemma10-truncation-threshold-contact.png)

> [!eg] Ex. 3. Crossing both thresholds. Let $f(x)=x$ and $r=1$. Then $f_1(x)=-1$ for $x<-1$, $f_1(x)=x$ for $-1\le x\le1$, and $f_1(x)=1$ for $x>1$. In particular, $\{f_1>-1\}=(-1,\infty)$ and $\{f_1>1\}=\varnothing$. The strict inequality excludes points at the threshold in both cases.
>
> ![The truncated line has a lower plateau on the left and an upper plateau on the right](../../_attachments/lemma10-truncation-both-thresholds.png)

> [!eg] Ex. 4. The same threshold on both tails. Let $f(x)=x^2$ and $r=5$. Then $f_5(x)=x^2$ for $|x|\le\sqrt{5}$ and $f_5(x)=5$ for $|x|>\sqrt{5}$. Both tails flatten at $5$, and the lower threshold stays below the entire graph.
>
> ![The parabola is preserved between minus square root of five and square root of five and capped at five on both sides](../../_attachments/lemma10-truncation-upper-threshold-both-tails.png)

> [!eg] Ex. 5. Crossing only the lower threshold. Let $f(x)=-e^x$ and $r=1$. Then $f_1(x)=-e^x$ for $x\le0$ and $f_1(x)=-1$ for $x>0$. The plateau is on the right because $f(x)<-1$ there.
>
> ![The decreasing negative exponential flattens at the lower threshold on the right](../../_attachments/lemma10-truncation-lower-threshold-only.png)

> [!eg] Ex. 6. Repeated crossings. Let $f(x)=2\sin x$ and $r=1$. The graph is at $1$ where $\sin x>\frac12$, at $-1$ where $\sin x<-\frac12$, and follows $2\sin x$ where $|\sin x|\le\frac12$. Each period contains a plateau at each threshold.
>
> ![The truncated sine wave repeatedly flattens at both thresholds](../../_attachments/lemma10-truncation-repeated-crossings.png)

> [!eg] Ex. 7. An infinite value and a jump. Let $f(x)=1/x$ for $x\ne0$ and $f(0)=+\infty$. With $r=1$, we have
>
> $$
> f_1(x)=\begin{cases}
> -1,& -1\le x<0,\\
> 1,& 0\le x\le1,\\
> 1/x,& |x|>1.
> \end{cases}
> $$
>
> The open dot at $(0,-1)$ marks the left-hand limit. The filled dot at $(0,1)$ marks the value $f_1(0)$.
>
> ![The truncated reciprocal jumps at zero, with an open dot at minus one and a filled dot at one](../../_attachments/lemma10-truncation-infinite-value-and-jump.png)

###### Proof.
> [!pf] *Proof.* For $n\ge1$, let $f_n(x)=f(x)$ if $-n\le f(x)\le n$, $f_n(x)=n$ if $f(x)>n$, and $f_n(x)=-n$ if $f(x)<-n$. Then $f_n\to f$ pointwise. Measurability of these truncations is assigned in [[MATH419 - Measure Theory/GokhanBenli/Chapter 5 - Measurable Functions/Exercises/Exercise 5.15(2) (Measurability of Truncations).md|Exercise 5.15(2) (Measurability of Truncations)]]. Define $g_m$ similarly. For all $n,m\ge1$, $f_n$ and $g_m$ are measurable and real-valued, so $f_ng_m$ is measurable by [[Theorem 25 (Algebra of Real Measurable Functions)]]. For each fixed $m$, $fg_m=\lim_{n\to\infty}f_ng_m$, which is measurable by [[Corollary L9.1 (Measurability of Pointwise Limits)]]. Now $fg=\lim_{m\to\infty}fg_m$, so another application of [[Corollary L9.1 (Measurability of Pointwise Limits)]] establishes measurability.$\blacksquare$

###### Dependencies.
- [[Theorem 25 (Algebra of Real Measurable Functions)]]
- [[Corollary L9.1 (Measurability of Pointwise Limits)]]
- [[MATH419 - Measure Theory/GokhanBenli/Chapter 5 - Measurable Functions/Exercises/Exercise 5.15(2) (Measurability of Truncations).md|Exercise 5.15(2) (Measurability of Truncations)]]
- [[Definition 2 (Extended Real Numbers)]]

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 39 (39), 40 (40)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Lemma 5.12.

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 39 (39), 40 (40)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Lemma 5.12.

#mathematics #measure-theory #lemma
