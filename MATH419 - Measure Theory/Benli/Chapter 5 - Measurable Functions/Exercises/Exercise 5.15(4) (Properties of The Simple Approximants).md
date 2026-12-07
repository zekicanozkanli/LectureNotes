
> [!ex] [[Exercise 5.15(4) (Properties of The Simple Approximants)]]: Convince yourself that $\varphi_n$ in [Theorem 5.13](../Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md) satisfy conditions (1),(2),(3).

###### Proof.
> [!pf] *Proof.* Let $f:X\to[0,\infty]$ be measurable. For each $n\ge1$, write the construction from [Theorem 26 (Approximation by Nonnegative Simple Functions)](../Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md) as
>
> $$
> \varphi_n(x)=2^{-n}\left\lfloor 2^n\min\{f(x),n\}\right\rfloor.
> $$
>
> Let $D_n=\{k2^{-n}:k=0,1,\ldots,n2^n\}$. The floor formula makes $\varphi_n(x)$ the largest element of $D_n$ that is at most $f(x)$.
>
> **(1) Bounds and monotonicity.** Since $0\in D_n$, we have $0\le\varphi_n(x)\le f(x)$. Each $k2^{-n}\in D_n$ can be written as $(2k)2^{-(n+1)}$ and is at most $n$, so it also belongs to $D_{n+1}$. Thus the previous grid choice remains available at step $n+1$, giving $0\le\varphi_n(x)\le\varphi_{n+1}(x)\le f(x)$.
>
> **(2) Pointwise convergence.** Fix $x\in X$. If $f(x)=+\infty$, then $\varphi_n(x)=n\to+\infty$. If $f(x)<+\infty$, then $\min\{f(x),n\}=f(x)$ for every $n\ge f(x)$. By the floor inequality, $0\le f(x)-\varphi_n(x)<2^{-n}$ for such $n$. Hence $\varphi_n(x)\to f(x)$ in either case.
>
> **(3) Finite range and measurability.** The range of $\varphi_n$ is contained in $D_n$, which has $n2^n+1$ elements. For $t\in D_n$, the grid construction gives $\{\varphi_n\ge t\}=\{f\ge t\}\in\mathcal A$ by the equivalent threshold test in [Definition 32 (Measurable Extended Real-Valued Function)](../Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md). Thus, for every $a\in\mathbb R$,
>
> $$
> \{\varphi_n>a\}=\bigcup_{\substack{t\in D_n\\t>a}}\{\varphi_n\ge t\}\in\mathcal A.
> $$
>
> Therefore $\varphi_n$ is measurable and has finite range.$\blacksquare$

###### Dependencies.
- [[Theorem 26 (Approximation by Nonnegative Simple Functions)]]
- [Definition 32 (Measurable Extended Real-Valued Function)](../Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 42 (42)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Exercises 5.15(4).

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 42 (42)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 5.15(4).

#mathematics #measure-theory #exercise
