
> [!thm] [Theorem 31 (Riemann and Lebesgue Integrals Agree)](Theorem%2031%20%28Riemann%20and%20Lebesgue%20Integrals%20Agree%29.md): If a bounded $f:[a,b]\to\mathbb{R}$ is Riemann integrable, it is Lebesgue measurable and integrable, and $\int_a^bf(x)\,dx=\int_{[a,b]}f\,dm$.

> [!rem] The source treats a function on $[a,b]$ as measurable when its zero extension to $\mathbb{R}$ is measurable. Its step functions use half-open intervals $(t_{i-1},t_i]$; the printed pointwise comparisons omit the exceptional endpoint $a$, which is a null set.

###### Examples.
> [!eg] Ex. 1: The Lebesgue integral of a nonnegative continuous function on the half-line equals its improper Riemann integral. (see [Exercise 55 (Nonnegative Continuous Improper Integrals)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2055%20%28Nonnegative%20Continuous%20Improper%20Integrals%29.md)).

###### Proof.
> [!pf] *Proof.* For a partition $P=\{t_0,\ldots,t_n\}$, put $g_P=\sum_iM_i\chi_{(t_{i-1},t_i]}$ and $h_P=\sum_im_i\chi_{(t_{i-1},t_i]}$, with $M_i,m_i$ the supremum and infimum over each partition subinterval. These are measurable and $\int g_P\,dm=U(f,P)$, $\int h_P\,dm=L(f,P)$. Choose refining partitions $P_k$ with mesh tending to zero and both Riemann sums tending to the Riemann integral. Then $g_{P_k}$ decreases to $g$ and $h_{P_k}$ increases to $h$, with $h\le f\le g$ apart from the endpoint qualification. Boundedness on the finite interval permits [Theorem 29 (Lebesgue Dominated Convergence Theorem)](Theorem%2029%20%28Lebesgue%20Dominated%20Convergence%20Theorem%29.md), so $\int g\,dm=\int h\,dm=\int_a^bf(x)\,dx$. Hence $\int(g-h)\,dm=0$, and [Proposition 05 (Equality Almost Everywhere and Integrals)](Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md) gives $g=h$ almost everywhere. The sandwich yields $f=g$ almost everywhere. Since $g$ is measurable as a limit of measurable functions, [Exercise 47 (Measurability under Null Modifications)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2047%20%28Measurability%20under%20Null%20Modifications%29.md) gives measurability of $f$. Equality of almost-everywhere integrals finishes the argument.$\blacksquare$

###### Dependencies.
- [Definition 6 (Riemann Integral)](../Chapter%202%20-%20Introduction/Definition%206%20%28Riemann%20Integral%29.md)
- [Definition 40 (Integral of A Simple Function)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Theorem 29 (Lebesgue Dominated Convergence Theorem)](Theorem%2029%20%28Lebesgue%20Dominated%20Convergence%20Theorem%29.md)
- [Proposition 05 (Equality Almost Everywhere and Integrals)](Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md)
- [Corollary L9.1 (Measurability of Pointwise Limits)](../Chapter%205%20-%20Measurable%20Functions/Corollary%20L9.1%20%28Measurability%20of%20Pointwise%20Limits%29.md)
- [Exercise 47 (Measurability under Null Modifications)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2047%20%28Measurability%20under%20Null%20Modifications%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 55 (55), 56 (56)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 55 (55), 56 (56)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 7.10.

#mathematics #measure-theory #theorem
