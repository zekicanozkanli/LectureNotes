
> [!thm] [Theorem 13 (Hahn-Banach for Seminorms)](Theorem%2013%20%28Hahn-Banach%20for%20Seminorms%29.md) — Let $E$ be a vector space over $\mathbb{K}\in\{\mathbb{R},\mathbb{C}\}$, let $G$ be a linear subspace of $E$, and let $p$ be a seminorm on $E$. If $f\colon G\to\mathbb{K}$ is linear and $|f(x)|\leq p(x)$ for every $x\in G$, then there exists a linear functional $F\colon E\to\mathbb{K}$ such that $F|_{G}=f$ and $|F(x)|\leq p(x)$ for every $x\in E$.

###### Proof.
> [!pf] *Proof.* (Case I ($\mathbb{K}=\mathbb{R}$)) Since $f(x)\leq|f(x)|\leq p(x)$ on $G$, the [Real Hahn-Banach Theorem](Theorem%2012%20%28Real%20Hahn-Banach%20Theorem%29.md) gives a real-linear extension $F\colon E\to\mathbb{R}$ with $F(x)\leq p(x)$ for all $x\in E$. Applying this inequality to $-x$ and using the seminorm identity $p(-x)=p(x)$ yields $-F(x)=F(-x)\leq p(x)$. Thus $|F(x)|\leq p(x)$ for every $x\in E$.
>
> (Case II ($\mathbb{K}=\mathbb{C}$)) Regard $E$ and $G$ as real vector spaces. Define $u\colon G\to\mathbb{R}$ by $u(x)=\operatorname{Re}f(x)$. Then $u$ is real-linear and $|u(x)|\leq|f(x)|\leq p(x)$ for every $x\in G$. Write $f(x)=u(x)+iv(x)$, where $v(x)=\operatorname{Im}f(x)$. Complex linearity of $f$ gives
>
> $$
> f(ix)=if(x)=i\bigl(u(x)+iv(x)\bigr)=-v(x)+iu(x),
> $$
>
> so $u(ix)=-v(x)$ and consequently $f(x)=u(x)-iu(ix)$ for $x\in G$.
>
> By the real case, $u$ has a real-linear extension $U\colon E\to\mathbb{R}$ satisfying $|U(x)|\leq p(x)$ for every $x\in E$. Define
>
> $$
> F(x)=U(x)-iU(ix),\qquad x\in E.
> $$
>
> This map is real-linear. Moreover,
>
> $$
> \begin{aligned}
> F(ix)&=U(ix)-iU(i^{2}x)\\
> &=U(ix)+iU(x)\\
> &=i\bigl(U(x)-iU(ix)\bigr)=iF(x).
> \end{aligned}
> $$
>
> $F$ is $\mathbb{C}$-linear. Also $F|_{G}=f$.
>
> $$
> \mu=\frac{|F(x)|}{F(x)}.
> $$
>
> $\forall x\in E$, $\mu\in\mathbb{C}$ (fixed) $\Rightarrow$
>
> $$
> |F(x)|=\mu F(x)=F(\mu x)=\operatorname{Re}F(\mu x)
> =U(\mu x)\leq p(\mu x)=|\mu|p(x),\qquad x\in G.
> $$
>
> $\blacksquare$

###### Dependencies.
- [Definition 09 (Seminorm)](Definition%2009%20%28Seminorm%29.md)
- [Theorem 12 (Real Hahn-Banach Theorem)](Theorem%2012%20%28Real%20Hahn-Banach%20Theorem%29.md)
- Real and Complex Linear Maps {unresolved}
- Real and Imaginary Parts {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph stating the seminorm version of Hahn-Banach and proving the real case.  
[3] Supplied clearer photograph of the complex-case construction.  
[4] Supplied continuation photograph. The final $x\in G$ was confirmed by the user.

#mathematics #functional-analysis #theorem
