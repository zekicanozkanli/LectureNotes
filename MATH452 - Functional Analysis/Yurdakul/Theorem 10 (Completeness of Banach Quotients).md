
> [!thm] [Theorem 10 (Completeness of Banach Quotients)](Theorem%2010%20%28Completeness%20of%20Banach%20Quotients%29.md) — Let $E$ be a Banach space and let $L$ be a closed linear subspace of $E$. Then $E/L$, equipped with the quotient norm, is a Banach space.

###### Proof.
> [!pf] *Proof.* Let $(u_{n})$ be a Cauchy sequence in $E/L$. Choose a subsequence $(u_{k_{n}})$ such that $\|u_{k_{n+1}}-u_{k_{n}}\|_{E/L}<2^{-n}$ for every $n\geq1$, and choose representatives $x_{n}\in E$ with $u_{k_{n}}=x_{n}+L$. By the definition of the quotient norm, for each $n$ there is $y_{n}\in L$ such that
>
> $$
> z_{n}=x_{n+1}-x_{n}-y_{n},\qquad \|z_{n}\|_{E}<2^{1-n}.
> $$
>
> Consequently $\sum_{n=1}^{\infty}\|z_{n}\|_{E}<\infty$, so [Theorem 11 (Absolutely Convergent Series)](Theorem%2011%20%28Absolutely%20Convergent%20Series%29.md) gives $z=\sum_{n=1}^{\infty}z_{n}\in E$. Let $Q\colon E\to E/L$ be the canonical map. The estimate $\|Q(x)\|_{E/L}\leq\|x\|_{E}$ makes $Q$ continuous, and $Q(z_{n})=u_{k_{n+1}}-u_{k_{n}}$. Therefore
>
> $$
> Q(z)=\lim_{N\to\infty}\sum_{n=1}^{N}Q(z_{n})
> =\lim_{N\to\infty}\bigl(u_{k_{N+1}}-u_{k_{1}}\bigr).
> $$
>
> {Thus the selected subsequence converges to $u_{k_{1}}+Q(z)$. Since $(u_{n})$ is Cauchy and has a convergent subsequence, it converges to the same limit. Hence $E/L$ is complete.} $\blacksquare$

###### Dependencies.
- [Definition 04 (Banach Space)](Definition%2004%20%28Banach%20Space%29.md)
- [Definition 08 (Quotient Norm)](Definition%2008%20%28Quotient%20Norm%29.md)
- [Theorem 11 (Absolutely Convergent Series)](Theorem%2011%20%28Absolutely%20Convergent%20Series%29.md)
- Cauchy Sequence with a Convergent Subsequence {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph 1.

#mathematics #functional-analysis #theorem
