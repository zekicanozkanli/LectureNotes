
> [!thm] [Theorem 14 (Norm-Preserving Extension of Functionals)](Theorem%2014%20%28Norm-Preserving%20Extension%20of%20Functionals%29.md) — Let $E$ be a normed space and let $F\subseteq E$ be a subspace. Let $u\colon F\to\mathbb{K}$ be linear and bounded. Then there exists a linear, bounded functional $U\colon E\to\mathbb{K}$ with $U|_{F}=u$ and $\|U\|=\|u\|$.

###### Proof.
> [!pf] *Proof.* Since $u$ is bounded,
>
> $$
> |u(x)|\leq\|u\|\|x\|,\qquad x\in F.
> $$
>
> Define the seminorm $p$ on $E$ by
>
> $$
> p(x)=\|u\|\|x\|,\qquad x\in E.
> $$
>
> Use [Theorem 13 (Hahn-Banach for Seminorms)](Theorem%2013%20%28Hahn-Banach%20for%20Seminorms%29.md) to find a linear functional $U\colon E\to\mathbb{K}$ such that $U|_{F}=u$ and
>
> $$
> |U(x)|\leq p(x)=\|u\|\|x\|,\qquad x\in E.
> $$
>
> Thus $\|U\|\leq\|u\|$. On the other hand,
>
> $$
> \begin{aligned}
> \|U\|&=\sup_{\substack{x\in E\\\|x\|\leq1}}|U(x)|\\
> &\geq\sup_{\substack{x\in F\\\|x\|\leq1}}|U(x)|\\
> &=\sup_{\substack{x\in F\\\|x\|\leq1}}|u(x)|=\|u\|.
> \end{aligned}
> $$
>
> Therefore $\|u\|=\|U\|$. $\blacksquare$

###### Dependencies.
- [Theorem 13 (Hahn-Banach for Seminorms)](Theorem%2013%20%28Hahn-Banach%20for%20Seminorms%29.md)
- [Definition 05 (Bounded Linear Operator)](Definition%2005%20%28Bounded%20Linear%20Operator%29.md)
- [Definition 09 (Seminorm)](Definition%2009%20%28Seminorm%29.md)
- [Theorem 06 (Operator Norm Formulas)](Theorem%2006%20%28Operator%20Norm%20Formulas%29.md)

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied lower-board photograph labelled “Thm 3” and its clearer version.

#mathematics #functional-analysis #theorem
