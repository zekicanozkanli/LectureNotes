
> [!prop] [Proposition 03 (Norm Induced by Seminorm)](Proposition%2003%20%28Norm%20Induced%20by%20Seminorm%29.md) — Let $p$ be a seminorm on a vector space $E$ and put $F=\ker p$. Then
>
> $$
> \|x+F\|=p(x),\qquad x\in E,
> $$
>
> defines a norm on the quotient vector space $E/F$.

###### Proof.
> [!pf] *Proof.* If $x+F=y+F$, then $x-y\in F$, so $p(x-y)=0$. Subadditivity gives $p(x)\leq p(x-y)+p(y)=p(y)$. Interchanging $x$ and $y$ gives $p(y)\leq p(x)$, hence $p(x)=p(y)$. Thus the formula is independent of the representative. {Absolute homogeneity and the triangle inequality pass to the quotient from the corresponding properties of $p$. Moreover, $\|x+F\|=0$ holds if and only if $x\in\ker p=F$, equivalently $x+F=F$. Therefore the induced map is a norm.} $\blacksquare$

###### Dependencies.
- [Definition 09 (Seminorm)](Definition%2009%20%28Seminorm%29.md)
- [Proposition 02 (Kernel of a Seminorm)](Proposition%2002%20%28Kernel%20of%20a%20Seminorm%29.md)
- [Definition 01 (Norm and Induced Metric)](Definition%2001%20%28Norm%20and%20Induced%20Metric%29.md)
- Quotient Vector Space {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph 3.

#mathematics #functional-analysis #proposition
