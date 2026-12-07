
> [!thm] [Theorem 39 (Almost-Everywhere Convergent Subsequences)](Theorem%2039%20%28Almost-Everywhere%20Convergent%20Subsequences%29.md): If $f_n\to f$ in measure, there is a subsequence $(f_{n_k})$ converging to $f$ almost everywhere and in measure.

###### Proof.
> [!pf] *Proof.* Put $E_{n,k}=\{|f_n-f|\ge1/k\}$. For each $k$, $\mu(E_{n,k})\to0$ as $n\to\infty$. Choose $n_k$ large enough that $\mu(E_{n_k,2^k})\le2^{-k}$ and let $F_k=\bigcup_{j=k}^{\infty}E_{n_j,2^j}$. Subadditivity gives $\mu(F_k)\le\sum_{j=k}^{\infty}2^{-j}=2^{-(k-1)}$. Outside $F_k$, $|f_{n_j}-f|<2^{-j}$ for all $j\ge k$, so the subsequence tends to $f$ there. The intersection $F=\bigcap_kF_k$ is null, giving almost-everywhere convergence; the source sets $f=0$ on $F$. For convergence in measure it notes uniform convergence on $X\setminus F_k$, then prints $\{|f-f_{n_j}|<\epsilon\}\subseteq\{|f-f_{n_j}|<2^{-(k-1)}\}\subseteq F_k$ {unresolved: the printed small-error inclusions have the wrong direction and use good-error sets where a bad-error estimate is needed}.$\blacksquare$

###### Dependencies.
- [Definition 50 (Convergence in Measure)](Definition%2050%20%28Convergence%20in%20Measure%29.md)
- [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md)
- [Lemma 2 (Continuity of Measures)](../Chapter%203%20-%20Measure%20Theory/Lemma%202%20%28Continuity%20of%20Measures%29.md)
- [Definition 42 (Almost Everywhere)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 68 (68)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 68 (68)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 9.6.

#mathematics #measure-theory #theorem
