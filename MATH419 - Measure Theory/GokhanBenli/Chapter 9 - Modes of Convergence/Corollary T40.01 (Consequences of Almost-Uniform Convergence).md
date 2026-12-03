
> [!cor] [Corollary T40.01 (Consequences of Almost-Uniform Convergence)](Corollary%20T40.01%20%28Consequences%20of%20Almost-Uniform%20Convergence%29.md): If for every $\epsilon>0$ there is measurable $E$ with $\mu(E)<\epsilon$ such that $f_n\to f$ uniformly on $X\setminus E$, then $f_n\to f$ almost everywhere and in measure. In particular, on a finite measure space, almost-everywhere convergence implies convergence in measure.

###### Proof.
> [!pf] *Proof.* For $k\ge1$, choose $E_k$ with $\mu(E_k)\le1/k$ and uniform convergence on $X\setminus E_k$. The set $E=\bigcap_kE_k$ is null, and every $x\notin E$ lies outside at least one $E_k$, giving pointwise convergence there. For fixed $\epsilon>0$ and arbitrary $\delta>0$, choose $E_\delta$ with $\mu(E_\delta)<\delta$ and uniform convergence off it. For large $n$, $\{|f_n-f|\ge\epsilon\}\subseteq E_\delta$, so its measure is at most $\delta$. Letting $\delta$ tend to zero gives convergence in measure. The finite-space conclusion follows from [Theorem 40 (Egoroff’s Theorem)](Theorem%2040%20%28Egoroff%E2%80%99s%20Theorem%29.md).$\blacksquare$

###### Dependencies.
- [Theorem 40 (Egoroff’s Theorem)](Theorem%2040%20%28Egoroff%E2%80%99s%20Theorem%29.md)
- [Definition 50 (Convergence in Measure)](Definition%2050%20%28Convergence%20in%20Measure%29.md)
- [Definition 42 (Almost Everywhere)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)
- [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 69 (69)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 69 (69)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Corollary 9.9.

#mathematics #measure-theory #corollary
