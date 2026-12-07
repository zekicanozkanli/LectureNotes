
> [!ex] [Exercise 6.14(3) (Integration with Counting Measure)](Exercise%206.14%283%29%20%28Integration%20with%20Counting%20Measure%29.md): Let $X=\mathbb{N}$, $\mathcal{A}=\mathcal{P}(\mathbb{N})$ and let $\mu$ be the counting measure (See [Example 3.8](../../Chapter%203%20-%20Measure%20Theory/Definition%2010%20%28Measure%29.md)).
>
> (a) Show that every function $f:\mathbb{N}\to[0,\infty]$ is measurable.
>
> (b) Find an explicit formula for $\int f\,d\mu$.
>
> (c) Interpret the [Monotone Convergence Theorem](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) and the [Fatou’s Lemma](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md) in this setting.

###### Proof.
> [!pf] *Proof.* (a) Let $f:\mathbb{N}\to[0,\infty]$. For every $a\in\mathbb{R}$,
>
> $$
> f^{-1}((a,\infty])=\{n\in\mathbb{N}:f(n)>a\}\subseteq\mathbb{N}.
> $$
>
> Every subset of $\mathbb{N}$ belongs to $\mathcal{P}(\mathbb{N})$, so $f$ is measurable by [Definition 32 (Measurable Extended Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md).
>
> (b) For each $k\ge1$, define
>
> $$
> \varphi_k(n)=
> \begin{cases}
> \min\{f(n),k\}, & n\le k,\\
> 0, & n>k.
> \end{cases}
> $$
>
> Each $\varphi_k$ is a nonnegative measurable simple function. For fixed $n$, its value is zero for $k<n$ and then increases to $f(n)$. If $f(n)=+\infty$, its value is $k$ for every $k\ge n$.
>
> Write $\varphi_k=\sum_{n=1}^{k}\min\{f(n),k\}\chi_{\{n\}}$. By [Lemma 11 (Properties of Simple-Function Integrals)](../Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md) and [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md),
>
> $$
> \int\varphi_k\,d\mu
> =\sum_{n=1}^{k}\min\{f(n),k\}\int\chi_{\{n\}}\,d\mu
> =\sum_{n=1}^{k}\min\{f(n),k\}\,\mu(\{n\})
> =\sum_{n=1}^{k}\min\{f(n),k\}.
> $$
>
> The last equality uses $\mu(\{n\})=1$ for counting measure. Each of these sums is at most $\sum_{n=1}^{\infty}f(n)$. Hence their supremum has the same upper bound. By [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md),
>
> $$
> \int f\,d\mu=\lim_{k\to\infty}\int\varphi_k\,d\mu
> =\sup_{k\ge1}\int\varphi_k\,d\mu
> \le\sum_{n=1}^{\infty}f(n).
> $$
>
> For the reverse inequality, fix $m\ge1$. For every $k\ge m$,
>
> $$
> \int\varphi_k\,d\mu\ge\sum_{n=1}^{m}\min\{f(n),k\}.
> $$
>
> Letting $k\to\infty$ gives $\int f\,d\mu\ge\sum_{n=1}^{m}f(n)$. Taking the supremum over $m$ gives $\int f\,d\mu\ge\sum_{n=1}^{\infty}f(n)$. Thus $\int f\,d\mu=\sum_{n=1}^{\infty}f(n)$, with both sides allowed to equal $+\infty$.
>
> (c) Let $f_k:\mathbb{N}\to[0,\infty]$. Part (b) turns each integral into a series over $n$. If $f_k(n)\uparrow f(n)$ for each $n$, the Monotone Convergence Theorem gives
>
> $$
> \lim_{k\to\infty}\sum_{n=1}^{\infty} f_k(n)
> =\sum_{n=1}^{\infty} f(n).
> $$
>
> For an arbitrary sequence of such functions, [Lemma 13 (Fatou’s Lemma)](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md) gives
>
> $$
> \sum_{n=1}^{\infty}\liminf_{k\to\infty} f_k(n)
> \le\liminf_{k\to\infty}\sum_{n=1}^{\infty} f_k(n).
> $$
>
> These are the two convergence results for nonnegative series under counting measure.$\blacksquare$

###### Dependencies.
- [Definition 32 (Measurable Extended Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md)
- [Definition 39 (Simple Function)](../Definition%2039%20%28Simple%20Function%29.md)
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Lemma 11 (Properties of Simple-Function Integrals)](../Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)
- [Definition 10 (Measure)](../../Chapter%203%20-%20Measure%20Theory/Definition%2010%20%28Measure%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Lemma 13 (Fatou’s Lemma)](../Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(3).

#mathematics #measure-theory #exercise
