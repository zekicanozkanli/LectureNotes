
> [!prop] [Proposition 08 (Closedness of Annihilators)](Proposition%2008%20%28Closedness%20of%20Annihilators%29.md) — If $A$ is a subset of a normed space $E$, then $A^{\perp}$ is a closed linear subspace of $E'$.

###### Proof.
> [!pf] *Proof.* Let $u,v\in A^{\perp}$ and $\lambda\in\mathbb{K}$. For every $x\in A$,
>
> $$
> (u+\lambda v)(x)=u(x)+\lambda v(x)=0,
> $$
>
> so $u+\lambda v\in A^{\perp}$. Thus $A^{\perp}$ is a linear subspace.
>
> Let $u\in\overline{A^{\perp}}$ and choose a sequence $(u_{n})$ in $A^{\perp}$ such that $\|u_{n}-u\|\to0$. Given $\varepsilon>0$, choose $n_{0}$ such that, for $n\geq n_{0}$,
>
> $$
> \sup_{\|x\|\leq1}|u_{n}(x)-u(x)|=\|u_{n}-u\|<\varepsilon.
> $$
>
> For each $x\in E$, $|u_{n}(x)-u(x)|\leq\|u_{n}-u\|\|x\|$, hence $u_{n}(x)\to u(x)$. If $x\in A$, then $u_{n}(x)=0$ for every $n$, so $u(x)=0$. Therefore $u\in A^{\perp}$, proving closedness. $\blacksquare$

###### Dependencies.
- [Definition 12 (Annihilators)](Definition%2012%20%28Annihilators%29.md)
- [Theorem 06 (Operator Norm Formulas)](Theorem%2006%20%28Operator%20Norm%20Formulas%29.md)
- Sequential Characterization of Closure in Metric Spaces {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photographs 1, 3.

#mathematics #functional-analysis #proposition
