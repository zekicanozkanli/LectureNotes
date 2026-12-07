
> [!thm] [Theorem 40 (Egoroff’s Theorem)](Theorem%2040%20%28Egoroff%E2%80%99s%20Theorem%29.md): On a measure space with $\mu(X)<\infty$, suppose measurable $f_n$ converge to $f$ almost everywhere. For every $\epsilon>0$ there is measurable $E$ with $\mu(E)<\epsilon$ such that $f_n\to f$ uniformly on $X\setminus E$.

> [!rem] The source notes the alternative spelling “Egorov”.

###### Proof.
> [!pf] *Proof.* As in the source, first discard the measurable null exceptional set so that convergence holds everywhere. For $k\ge1$ define $E_n(k)=\bigcup_{m=n}^{\infty}\{|f_m-f|\ge1/k\}$. For fixed $k$ these sets decrease to the empty set. Because $\mu(X)<\infty$, continuity from above gives $\mu(E_n(k))\to0$. Choose $n_k$ with $\mu(E_{n_k}(k))<\epsilon/2^k$ and let $E=\bigcup_{k=1}^{\infty}E_{n_k}(k)$. {The source’s displayed bound uses $n$ in place of the chosen $n_k$.} Then $\mu(E)<\epsilon$, and for $n>n_k$, $|f_n(x)-f(x)|<1/k$ for every $x\notin E$. This is uniform convergence off $E$.$\blacksquare$

###### Dependencies.
- [Definition 50 (Convergence in Measure)](Definition%2050%20%28Convergence%20in%20Measure%29.md)
- [Definition 49 (Modes of Function Convergence)](Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md)
- [Lemma 2 (Continuity of Measures)](../Chapter%203%20-%20Measure%20Theory/Lemma%202%20%28Continuity%20of%20Measures%29.md)
- [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 69 (69)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 69 (69)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 9.8.

#mathematics #measure-theory #theorem
