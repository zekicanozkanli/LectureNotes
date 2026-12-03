
> [!lem] [Lemma 01 (One-Dimensional Dominated Extension)](Lemma%2001%20%28One-Dimensional%20Dominated%20Extension%29.md) — Let $E$ be a real vector space, let $p\colon E\to\mathbb{R}^{+}$ be a [sublinear functional](Definition%2010%20%28Sublinear%20Functional%29.md), and let $G$ be a linear subspace of $E$. Suppose $f\colon G\to\mathbb{R}$ is linear and $f(x)\leq p(x)$ for every $x\in G$. For any $z\in E\setminus G$, there exists a linear functional $F\colon H\to\mathbb{R}$, where $H=\operatorname{span}(G\cup\{z\})$, such that $F|_{G}=f$ and $F(x)\leq p(x)$ for every $x\in H$.

###### Proof.
> [!pf] *Proof.* Let $x,y\in G$. Linearity of $f$, the domination hypothesis, and subadditivity of $p$ give
>
> $$
> \begin{aligned}
> f(x)+f(y)&=f(x+y)\\
> &\leq p(x+y)\\
> &=p\bigl((x+z)+(y-z)\bigr)\\
> &\leq p(x+z)+p(y-z).
> \end{aligned}
> $$
>
> Rearranging yields
>
> $$
> f(y)-p(y-z)\leq p(x+z)-f(x).
> $$
>
> Consequently the finite real numbers
>
> $$
> m=\sup_{y\in G}\bigl(f(y)-p(y-z)\bigr),\qquad
> M=\inf_{x\in G}\bigl(p(x+z)-f(x)\bigr)
> $$
>
> satisfy $m\leq M$. Finiteness follows by setting $x=0$ or $y=0$ in the preceding inequality. Choose $a\in[m,M]$ and define
>
> $$
> F(x+\lambda z)=f(x)+\lambda a,\qquad x\in G,\ \lambda\in\mathbb{R}.
> $$
>
> Since $z\notin G$, each vector of $H$ has a unique representation $x+\lambda z$. Thus $F$ is well-defined, linear, and satisfies $F|_{G}=f$.
>
> (Case I ($\lambda>0$)) Since $a\leq M$, using $x/\lambda\in G$ in the definition of $M$ gives
>
> $$
> \begin{aligned}
> F(x+\lambda z)&=f(x)+\lambda a\\
> &\leq f(x)+\lambda M\\
> &\leq f(x)+\lambda\left[p\left(\frac{x}{\lambda}+z\right)-f\left(\frac{x}{\lambda}\right)\right]\\
> &=p(x+\lambda z).
> \end{aligned}
> $$
>
> (Case II ($\lambda<0$)) Since $a\geq m$ and multiplication by $\lambda$ reverses inequalities, using $-x/\lambda\in G$ in the definition of $m$ gives
>
> $$
> \begin{aligned}
> F(x+\lambda z)&=f(x)+\lambda a\\
> &\leq f(x)+\lambda m\\
> &\leq f(x)+\lambda\left[f\left(-\frac{x}{\lambda}\right)-p\left(-\frac{x}{\lambda}-z\right)\right]\\
> &=p(x+\lambda z).
> \end{aligned}
> $$
>
> In the last equality, positive homogeneity applies because $-\lambda>0$ and $(-\lambda)(-x/\lambda-z)=x+\lambda z$. (Case III ($\lambda=0$)) The required inequality is the original bound $f(x)\leq p(x)$. Therefore $F(u)\leq p(u)$ for every $u\in H$. $\blacksquare$

###### Dependencies.
- [Definition 10 (Sublinear Functional)](Definition%2010%20%28Sublinear%20Functional%29.md)
- Linear Functional {unresolved}
- Linear Span {unresolved}
- Least Upper Bound Property {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph 2.  
[3] Supplied continuation photograph.

#mathematics #functional-analysis #lemma
