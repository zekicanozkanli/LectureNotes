
> [!thm] [Theorem 37 (Uniform Convergence Implies Lp Convergence)](Theorem%2037%20%28Uniform%20Convergence%20Implies%20Lp%20Convergence%29.md): On a finite measure space and for $1\le p<\infty$, if $f_n\in L^p$ converge uniformly to $f$, then $f\in L^p$ and $\|f_n-f\|_p\to0$.

###### Proof.
> [!pf] *Proof.* The case $\mu(X)=0$ is immediate. If $\mu(X)>0$, choose $N$ so that $|f_n(x)-f(x)|<\epsilon/\mu(X)^{1/p}$ for all $x$ and $n\ge N$. Then $\|f_n-f\|_p=(\int|f_n-f|^p\,d\mu)^{1/p}\le(\int\epsilon^p/\mu(X)\,d\mu)^{1/p}=\epsilon$.$\blacksquare$

###### Dependencies.
- [Definition 46 (The Lp Spaces)](../Chapter%208%20-%20Lp%20Spaces/Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Definition 49 (Modes of Function Convergence)](Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md)
- [Definition 12 (Finite and Sigma-Finite Measures)](../Chapter%203%20-%20Measure%20Theory/Definition%2012%20%28Finite%20and%20Sigma-Finite%20Measures%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 67 (67)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 67 (67)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 9.2.

#mathematics #measure-theory #theorem
