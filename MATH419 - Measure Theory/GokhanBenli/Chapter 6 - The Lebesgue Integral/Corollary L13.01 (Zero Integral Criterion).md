
> [!cor] [Corollary L13.01 (Zero Integral Criterion)](Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md): For $f\in M^+(X,\mathcal{A})$, $\int f\,d\mu=0$ if and only if $f=0$ almost everywhere.

###### Proof.
> [!pf] *Proof.* ($\Leftarrow$) Let $E=\{f>0\}$, which has measure zero, and set $f_n=n\chi_E$. Then $\int f_n\,d\mu=0$. At points where $f=0$ the sequence is zero, and at points where $f>0$ it tends to infinity; therefore $f\le\liminf_n f_n$. By [Lemma 13 (Fatou’s Lemma)](Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md), $0\le\int f\,d\mu\le\int\liminf_n f_n\,d\mu\le\liminf_n\int f_n\,d\mu=0$. ($\Rightarrow$) Put $E_n=\{f>1/n\}$, so $\{f>0\}=\bigcup_nE_n$. Since $f\ge n^{-1}\chi_{E_n}$, $0=\int f\,d\mu\ge n^{-1}\mu(E_n)$. Hence every $E_n$ has measure zero and so does their countable union.$\blacksquare$

###### Dependencies.
- [Lemma 13 (Fatou’s Lemma)](Lemma%2013%20%28Fatou%E2%80%99s%20Lemma%29.md)
- [Definition 42 (Almost Everywhere)](Definition%2042%20%28Almost%20Everywhere%29.md)
- [Lemma 12 (Monotonicity of The Integral)](Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)
- [Lemma 1 (Monotonicity, Difference, and Subadditivity)](../Chapter%203%20-%20Measure%20Theory/Lemma%201%20%28Monotonicity%2C%20Difference%2C%20and%20Subadditivity%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 48 (48)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 48 (48)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Corollary 6.11.

#mathematics #measure-theory #corollary
