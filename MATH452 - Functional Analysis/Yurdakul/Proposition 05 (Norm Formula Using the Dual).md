
> [!prop] [Proposition 05 (Norm Formula Using the Dual)](Proposition%2005%20%28Norm%20Formula%20Using%20the%20Dual%29.md) — In a normed space $(E,\|\cdot\|)$,
>
> $$
> \|x\|=\sup\bigl\{|u(x)|:u\in E',\ \|u\|\leq1\bigr\},\qquad x\in E.
> $$
>

###### Proof.
> [!pf] *Proof.* For $u\in E'$ and $x\in E$, $|u(x)|\leq\|u\|\|x\|$. Therefore
>
> $$
> \sup_{\substack{u\in E'\\\|u\|\leq1}}|u(x)|\leq\|x\|.
> $$
>
> On the other hand, the [normed-space remark following Corollary T13.01](Corollary%20T13.01%20%28Functional%20Attaining%20a%20Seminorm%29.md) gives, for each $x\ne0$, a linear functional $U\colon E\to\mathbb{K}$ such that $|U(y)|\leq\|y\|$ for $y\in E$ and $U(x)=\|x\|$. Thus $U\in E'$ and $\|U\|\leq1$, giving the reverse inequality. $\blacksquare$

###### Dependencies.
- [Definition 07 (Continuous Dual Space)](Definition%2007%20%28Continuous%20Dual%20Space%29.md)
- [Corollary T13.01 (Functional Attaining a Seminorm)](Corollary%20T13.01%20%28Functional%20Attaining%20a%20Seminorm%29.md)
- [Theorem 06 (Operator Norm Formulas)](Theorem%2006%20%28Operator%20Norm%20Formulas%29.md)

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied upper-board photograph labelled “Fact (norm formula)” and its clearer versions.

#mathematics #functional-analysis #proposition
