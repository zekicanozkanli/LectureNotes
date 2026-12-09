
> [!prop] [Proposition 06 (Norm of the Adjoint)](Proposition%2006%20%28Norm%20of%20the%20Adjoint%29.md) — The adjoint $T'\colon F'\to E'$ of a bounded linear operator $T\colon E\to F$ is linear and bounded, and $\|T'\|=\|T\|$.

###### Proof.
> [!pf] *Proof.* The adjoint is linear. For $v\in F'$ and $x\in E$,
>
> $$
> |(T'v)(x)|=|v(Tx)|\leq\|v\|\|Tx\|\leq\|v\|\|T\|\|x\|.
> $$
>
> Taking the supremum over $\|x\|\leq1$ gives $\|T'v\|\leq\|T\|\|v\|$. Taking the supremum over $\|v\|\leq1$ then gives $\|T'\|\leq\|T\|$.
>
> By the [norm formula](Proposition%2005%20%28Norm%20Formula%20Using%20the%20Dual%29.md),
>
> $$
> \|Tx\|=\sup\bigl\{|v(Tx)|:v\in F',\ \|v\|\leq1\bigr\}.
> $$
>
> Hence
>
> $$
> \begin{aligned}
> \|T\|&=\sup_{\substack{x\in E\\\|x\|\leq1}}\|Tx\|\\
> &=\sup_{\substack{x\in E\\\|x\|\leq1}}\sup_{\substack{v\in F'\\\|v\|\leq1}}|(T'v)(x)|\\
> &=\sup_{\substack{v\in F'\\\|v\|\leq1}}\|T'v\|=\|T'\|.
> \end{aligned}
> $$
>
> This proves the equality. $\blacksquare$

###### Dependencies.
- [Definition 11 (Adjoint of an Operator)](Definition%2011%20%28Adjoint%20of%20an%20Operator%29.md)
- [Proposition 05 (Norm Formula Using the Dual)](Proposition%2005%20%28Norm%20Formula%20Using%20the%20Dual%29.md)
- [Theorem 06 (Operator Norm Formulas)](Theorem%2006%20%28Operator%20Norm%20Formulas%29.md)

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied lower-board photograph proving boundedness of the adjoint.  
[3] Supplied continuation photograph proving the adjoint norm equality.

#mathematics #functional-analysis #proposition
