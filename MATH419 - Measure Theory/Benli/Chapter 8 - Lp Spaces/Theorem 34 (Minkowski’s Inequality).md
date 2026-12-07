
> [!thm] [Theorem 34 (Minkowski’s Inequality)](Theorem%2034%20%28Minkowski%E2%80%99s%20Inequality%29.md): For $1\le p<\infty$ and $f,h\in L^p(X)$, one has $f+h\in L^p(X)$ and $\|f+h\|_p\le\|f\|_p+\|h\|_p$.

###### Proof.
> [!pf] *Proof.* The case $p=1$ was established by the integral triangle inequality. For $p>1$, the source bounds $|f+h|^p$ by $2^p(|f|^p+|h|^p)$, implying integrability; its intermediate expression is $(2\max\{f,h\})^p$ {unresolved: absolute values are absent from this intermediate maximum}. Let $q=p/(p-1)$. Then $|f+h|^{p-1}\in L^q$, and [Theorem 33 (Hölder’s Inequality)](Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md) gives $\int|f||f+h|^{p-1}\,d\mu\le\|f\|_p\|f+h\|_p^{p/q}$ and the corresponding bound with $h$. Since $|f+h|^p\le(|f|+|h|)|f+h|^{p-1}$, integration gives $\|f+h\|_p^p\le(\|f\|_p+\|h\|_p)\|f+h\|_p^{p/q}$. If the last norm is zero the conclusion is immediate; otherwise divide by its $p/q$ power and use $p-p/q=1$.$\blacksquare$

###### Dependencies.
- [Theorem 33 (Hölder’s Inequality)](Theorem%2033%20%28H%C3%B6lder%E2%80%99s%20Inequality%29.md)
- [Theorem 28 (Absolute Integrability)](../Chapter%207%20-%20Integrable%20Functions/Theorem%2028%20%28Absolute%20Integrability%29.md)
- [Definition 46 (The Lp Spaces)](Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Theorem 25 (Algebra of Real Measurable Functions)](../Chapter%205%20-%20Measurable%20Functions/Theorem%2025%20%28Algebra%20of%20Real%20Measurable%20Functions%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 61 (61), 62 (62)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 61 (61), 62 (62)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 8.8.

#mathematics #measure-theory #theorem
