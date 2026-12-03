
> [!thm] [Theorem 28 (Absolute Integrability)](Theorem%2028%20%28Absolute%20Integrability%29.md): For measurable $f:X\to\mathbb{R}$, $f\in L(X,\mathcal{A},\mu)$ if and only if $|f|\in L(X,\mathcal{A},\mu)$, and then $|\int f\,d\mu|\le\int|f|\,d\mu$.

###### Proof.
> [!pf] *Proof.* The equivalence follows from the finite-absolute-integral criterion. Since $|f|=f^++f^-$, $|\int f\,d\mu|=|\int f^+\,d\mu-\int f^-\,d\mu|\le\int f^+\,d\mu+\int f^-\,d\mu=\int|f|\,d\mu$.$\blacksquare$

###### Dependencies.
- [Exercise 43 (The Absolute-Integral Criterion)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2043%20%28The%20Absolute-Integral%20Criterion%29.md)
- [Definition 43 (Integrable Function)](Definition%2043%20%28Integrable%20Function%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 52 (52)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 52 (52)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 7.4.

#mathematics #measure-theory #theorem
