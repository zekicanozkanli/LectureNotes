
> [!cor] [Corollary T27.01 (Linearity and Nonnegative Series)](Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md): For nonnegative measurable functions:  
> i. $\int cf\,d\mu=c\int f\,d\mu$ for $c\ge0$.  
> ii. $\int(f+g)\,d\mu=\int f\,d\mu+\int g\,d\mu$.  
> iii. $\int(\sum_{n=1}^{\infty}f_n)\,d\mu=\sum_{n=1}^{\infty}\int f_n\,d\mu$.

###### Proof.
> [!pf] *Proof.* The scalar identity is immediate for $c=0$. For $c>0$, choose increasing simple $\varphi_n\to f$; then $c\varphi_n\uparrow cf$, so [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) and [Lemma 11 (Properties of Simple-Function Integrals)](Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md) give $\int cf=\lim_n\int c\varphi_n=c\lim_n\int\varphi_n=c\int f$. For addition choose increasing simple $\varphi_n\to f$ and $\psi_n\to g$. Their sums increase to $f+g$, and the same results give $\int(f+g)=\lim_n\int(\varphi_n+\psi_n)=\int f+\int g$. Finite additivity follows by induction. The partial sums $\sum_{k=1}^nf_k$ increase to $\sum_{k=1}^{\infty}f_k$, so one more application of [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) gives the series identity.$\blacksquare$

###### Dependencies.
- [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Lemma 11 (Properties of Simple-Function Integrals)](Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md)
- [Theorem 26 (Approximation by Nonnegative Simple Functions)](../Chapter%205%20-%20Measurable%20Functions/Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 46 (46), 47 (47)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 46 (46), 47 (47)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Corollary 6.7.

#mathematics #measure-theory #corollary
