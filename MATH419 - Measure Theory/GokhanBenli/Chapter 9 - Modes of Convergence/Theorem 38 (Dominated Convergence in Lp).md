
> [!thm] [Theorem 38 (Dominated Convergence in Lp)](Theorem%2038%20%28Dominated%20Convergence%20in%20Lp%29.md): For $1\le p<\infty$, suppose $f_n\in L^p$ converge almost everywhere to a measurable $f$, and $|f_n(x)|\le g(x)$ for all $n,x$ with $g\in L^p$. Then $f\in L^p$ and $\|f_n-f\|_p\to0$.

###### Proof.
> [!pf] *Proof.* Almost everywhere, $|f|\le g$, so $f\in L^p$. Moreover $|f_n-f|^p\le2^p|g|^p$ almost everywhere. The left side tends to zero almost everywhere and is dominated by an integrable function. By [Theorem 29 (Lebesgue Dominated Convergence Theorem)](../Chapter%207%20-%20Integrable%20Functions/Theorem%2029%20%28Lebesgue%20Dominated%20Convergence%20Theorem%29.md) its integral tends to zero, hence so does $\|f_n-f\|_p$.$\blacksquare$

###### Dependencies.
- [Definition 46 (The Lp Spaces)](../Chapter%208%20-%20Lp%20Spaces/Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Theorem 29 (Lebesgue Dominated Convergence Theorem)](../Chapter%207%20-%20Integrable%20Functions/Theorem%2029%20%28Lebesgue%20Dominated%20Convergence%20Theorem%29.md)
- [Definition 49 (Modes of Function Convergence)](Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 67 (67)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 67 (67)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 9.3.

#mathematics #measure-theory #theorem
