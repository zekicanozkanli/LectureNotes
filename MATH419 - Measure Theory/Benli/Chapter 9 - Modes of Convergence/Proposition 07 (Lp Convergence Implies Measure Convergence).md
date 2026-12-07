
> [!prop] [Proposition 07 (Lp Convergence Implies Measure Convergence)](Proposition%2007%20%28Lp%20Convergence%20Implies%20Measure%20Convergence%29.md): If $f_n\to f$ in $L^p$, with $1\le p<\infty$, then $f_n\to f$ in measure.

> [!rem] The converse fails for $g_n=n\chi_{[0,1/n]}$ from [Definition 49 (Modes of Function Convergence)](Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md).

###### Proof.
> [!pf] *Proof.* For $\epsilon>0$, put $E_{n,\epsilon}=\{|f_n-f|\ge\epsilon\}$. Then $\int|f_n-f|^p\,d\mu\ge\int_{E_{n,\epsilon}}|f_n-f|^p\,d\mu\ge\epsilon^p\mu(E_{n,\epsilon})$. Convergence in $L^p$ forces the measure to tend to zero for every $\epsilon>0$.$\blacksquare$

###### Dependencies.
- [Definition 50 (Convergence in Measure)](Definition%2050%20%28Convergence%20in%20Measure%29.md)
- [Definition 46 (The Lp Spaces)](../Chapter%208%20-%20Lp%20Spaces/Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Lemma 12 (Monotonicity of The Integral)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)
- [Definition 49 (Modes of Function Convergence)](Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 68 (68)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 68 (68)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Proposition 9.5.

#mathematics #measure-theory #proposition
