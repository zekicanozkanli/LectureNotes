
> [!thm] [Theorem 11 (Absolutely Convergent Series)](Theorem%2011%20%28Absolutely%20Convergent%20Series%29.md) — Let $E$ be a Banach space and let $(x_{n})_{n\geq1}$ be a sequence in $E$ such that $\sum_{n=1}^{\infty}\|x_{n}\|<\infty$. Then $\sum_{n=1}^{\infty}x_{n}$ converges in $E$, and its sum $x$ satisfies
>
> $$
> \|x\|\leq\sum_{n=1}^{\infty}\|x_{n}\|.
> $$
>

###### Proof.
> [!pf] *Proof.* Put $S_{k}=\sum_{n=1}^{k}x_{n}$. For $k,m\geq1$, the triangle inequality gives
>
> $$
> \|S_{k+m}-S_{k}\|
> =\left\|\sum_{n=k+1}^{k+m}x_{n}\right\|
> \leq\sum_{n=k+1}^{k+m}\|x_{n}\|
> \leq\sum_{n>k}\|x_{n}\|.
> $$
>
> The last expression tends to zero as $k\to\infty$, so $(S_{k})$ is Cauchy. Since $E$ is Banach, $S_{k}\to x$ for some $x\in E$. Finally, $\|S_{k}\|\leq\sum_{n=1}^{k}\|x_{n}\|$ for every $k$. Taking limits yields $\|x\|\leq\sum_{n=1}^{\infty}\|x_{n}\|$. $\blacksquare$

###### Dependencies.
- [Definition 04 (Banach Space)](Definition%2004%20%28Banach%20Space%29.md)
- [Definition 01 (Norm and Induced Metric)](Definition%2001%20%28Norm%20and%20Induced%20Metric%29.md)
- Tails of a Convergent Numerical Series {unresolved}
- Continuity of the Norm {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph 2.

#mathematics #functional-analysis #theorem
