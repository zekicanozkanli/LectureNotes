
> [!prop] [Proposition 07 (Separation from Closed Subspaces)](Proposition%2007%20%28Separation%20from%20Closed%20Subspaces%29.md) — Let $E$ be a normed space and let $M$ be a closed subspace of $E$. For each $x_{0}\notin M$, there exists a bounded linear functional $u\colon E\to\mathbb{K}$ such that $u(x_{0})=1$ and $u(x)=0$ for every $x\in M$.

###### Proof.
> [!pf] *Proof.* Let $F=\operatorname{span}(\{x_{0}\}\cup M)$. Define $u_{0}\colon F\to\mathbb{K}$ by
>
> $$
> u_{0}(\lambda x_{0}+x)=\lambda,\qquad x\in M.
> $$
>
> The functional $u_{0}$ is clearly linear. Put
>
> $$
> d=\inf\bigl\{\|x_{0}+x\|:x\in M\bigr\}=d(x_{0},M)>0,
> $$
>
> since $M$ is closed and $x_{0}\notin M$. For $\lambda\ne0$,
>
> $$
> \|\lambda x_{0}+x\|=|\lambda|\left\|x_{0}+\frac{x}{\lambda}\right\|\geq|\lambda|d.
> $$
>
> Thus
>
> $$
> |u_{0}(\lambda x_{0}+x)|=|\lambda|\leq\frac{1}{d}\|\lambda x_{0}+x\|,
> $$
>
> so $u_{0}$ is bounded and $\|u_{0}\|\leq1/d$. By [Theorem 14 (Norm-Preserving Extension of Functionals)](Theorem%2014%20%28Norm-Preserving%20Extension%20of%20Functionals%29.md), extend $u_{0}$ to $U\colon E\to\mathbb{K}$ with $U|_{F}=u_{0}$ and $\|U\|=\|u_{0}\|$. Then, for $x\in M$,
>
> $$
> U(x)=u_{0}(x)=u_{0}(0x_{0}+x)=0,
> $$
>
> and $U(x_{0})=u_{0}(1x_{0}+0)=1$. $\blacksquare$

###### Dependencies.
- [Theorem 14 (Norm-Preserving Extension of Functionals)](Theorem%2014%20%28Norm-Preserving%20Extension%20of%20Functionals%29.md)
- [Definition 05 (Bounded Linear Operator)](Definition%2005%20%28Bounded%20Linear%20Operator%29.md)
- Distance to a Closed Set {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied photograph containing the closed-subspace separation statement and its proof.

#mathematics #functional-analysis #proposition
