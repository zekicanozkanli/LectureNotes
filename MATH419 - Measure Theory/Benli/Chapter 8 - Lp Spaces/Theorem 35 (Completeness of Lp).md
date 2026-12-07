
> [!thm] [Theorem 35 (Completeness of Lp)](Theorem%2035%20%28Completeness%20of%20Lp%29.md): For $1\le p<\infty$, the normed space $L^p(X)$ is complete.

###### Proof.
> [!pf] *Proof.* Let $(f_n)$ be Cauchy in $L^p$. Choose a subsequence $(g_k)$ with $\|g_{k+1}-g_k\|_p<2^{-k}$, and put $g(x)=|g_1(x)|+\sum_{k=1}^{\infty}|g_{k+1}(x)-g_k(x)|$. Fatou’s lemma and Minkowski’s inequality yield $(\int|g|^p\,d\mu)^{1/p}\le\liminf_n(\|g_1\|_p+\sum_{k=1}^n\|g_{k+1}-g_k\|_p)\le\|g_1\|_p+1$. Thus $E=\{g<\infty\}$ is measurable and its complement is null. On $E$ the difference series converges absolutely. Define $f(x)=g_1(x)+\sum_{k=1}^{\infty}(g_{k+1}(x)-g_k(x))$ on $E$ and $f=0$ outside $E$. {The source prints a finite telescoping sum ending at $k$ for $g_k$ in one occurrence; its other occurrence ends at $k-1$.} The functions $g_k$ are dominated in absolute value by $g$ and converge to $f$ almost everywhere. Dominated convergence, applied to their powers as in the surrounding argument, gives $f\in L^p$. Moreover $|f-g_k|^p=|\sum_{j=k}^{\infty}(g_{j+1}-g_j)|^p\le(\sum_{j=k}^{\infty}|g_{j+1}-g_j|)^p\le g^p$. This tends to zero almost everywhere and has integrable dominator $g^p$, so dominated convergence gives $\|f-g_k\|_p\to0$.
>
> Finally, because $(f_n)$ is Cauchy, for large $m,k$ one has $\int|f_m-g_k|^p\,d\mu<\epsilon^p$. Fatou’s lemma gives $\int|f_m-f|^p\,d\mu\le\liminf_k\int|f_m-g_k|^p\,d\mu\le\epsilon^p$. Thus the entire sequence converges to $f$ in $L^p$.$\blacksquare$

###### Dependencies.
- [Definition 47 (Cauchy Sequences and Completeness)](Definition%2047%20%28Cauchy%20Sequences%20and%20Completeness%29.md)
- [Lemma 13 (Fatou’s Lemma)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md)
- [Theorem 34 (Minkowski’s Inequality)](Theorem%2034%20%28Minkowski%E2%80%99s%20Inequality%29.md)
- [Theorem 29 (Lebesgue Dominated Convergence Theorem)](../Chapter%207%20-%20Integrable%20Functions/Theorem%2029%20%28Lebesgue%20Dominated%20Convergence%20Theorem%29.md)
- [Exercise 6.14(8) (Finite Integral Implies Finiteness)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%288%29%20%28Finite%20Integral%20Implies%20Finiteness%29.md)
- [Corollary L9.1 (Measurability of Pointwise Limits)](../Chapter%205%20-%20Measurable%20Functions/Corollary%20L9.1%20%28Measurability%20of%20Pointwise%20Limits%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 62 (62), 63 (63)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 62 (62), 63 (63)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 8.10.

#mathematics #measure-theory #theorem
