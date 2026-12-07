
> [!cor] [Corollary T27.02 (Almost Everywhere Monotone Convergence)](Corollary%20T27.02%20%28Almost%20Everywhere%20Monotone%20Convergence%29.md): If $(f_n)$ is increasing in $M^+(X,\mathcal{A})$ and converges almost everywhere to $f\in M^+(X,\mathcal{A})$, then $\lim_n\int f_n\,d\mu=\int f\,d\mu$.

###### Proof.
> [!pf] *Proof.* Choose measurable null $N$ outside which $f_n\to f$. By [Corollary CL13.01.01 (Integration over Null Sets)](Corollary%20CL13.01.01%20%28Integration%20over%20Null%20Sets%29.md), $\int_Nf_n\,d\mu=\int_Nf\,d\mu=0$. The sequence $f_n\chi_{X\setminus N}$ increases everywhere to $f\chi_{X\setminus N}$. By [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) and [Corollary L11.01 (Integral as A Measure)](Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md), $\lim_n\int f_n\,d\mu=\lim_n\int_{X\setminus N}f_n\,d\mu=\int_{X\setminus N}f\,d\mu=\int f\,d\mu$.$\blacksquare$

###### Dependencies.
- [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Corollary CL13.01.01 (Integration over Null Sets)](Corollary%20CL13.01.01%20%28Integration%20over%20Null%20Sets%29.md)
- [Corollary L11.01 (Integral as A Measure)](Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Corollary 6.13.

#mathematics #measure-theory #corollary
