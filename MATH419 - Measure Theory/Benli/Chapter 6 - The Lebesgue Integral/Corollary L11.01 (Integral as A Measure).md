
> [!cor] [Corollary L11.01 (Integral as A Measure)](Corollary%20L11.01%20%28Integral%20as%20A%20Measure%29.md): For $f\in M^+(X,\mathcal{A})$, the function $\lambda(E)=\int_Ef\,d\mu$ is a measure on $\mathcal{A}$. In particular, for disjoint measurable $E,F$, $\int_{E\cup F}f\,d\mu=\int_Ef\,d\mu+\int_Ff\,d\mu$.

###### Proof.
> [!pf] *Proof.* Nonnegativity and $\lambda(\varnothing)=0$ are immediate. If disjoint measurable $E_k$ have union $E$, the functions $f_n=\sum_{k=1}^nf\chi_{E_k}$ increase to $f\chi_E$. Monotone convergence and finite linearity give $\lambda(E)=\int f\chi_E\,d\mu=\lim_n\int f_n\,d\mu=\lim_n\sum_{k=1}^n\int_{E_k}f\,d\mu=\sum_{k=1}^{\infty}\lambda(E_k)$.$\blacksquare$

###### Dependencies.
- [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Lemma 11 (Properties of Simple-Function Integrals)](Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 47 (47), 48 (48)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 47 (47), 48 (48)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Corollary 6.9.

#mathematics #measure-theory #corollary
