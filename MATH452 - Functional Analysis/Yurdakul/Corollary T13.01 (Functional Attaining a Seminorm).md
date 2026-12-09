
> [!cor] [Corollary T13.01 (Functional Attaining a Seminorm)](Corollary%20T13.01%20%28Functional%20Attaining%20a%20Seminorm%29.md) — Let $E$ be a vector space over $\mathbb{K}$, $p$ be seminorm on $E$, $z\in E$. Then $\exists$ a linear form $F\colon E\to\mathbb{K}$ s.t. $|F(x)|\leq p(x)$, $\forall x\in E$, and $F(z)=p(z)$.

> [!rem] Let $(E,\|\cdot\|)$ be a normed space and let $z\ne0$ in $E$. Then there exists a linear functional $F\colon E\to\mathbb{K}$ such that $|F(x)|\leq\|x\|$ for every $x\in E$ and $F(z)=\|z\|$. The norm $\|\cdot\|$ is a seminorm, so this follows from the corollary.

###### Proof.
> [!pf] *Proof.* Let $G=\operatorname{span}\{z\}=\mathbb{K}z$, define $f\colon G\to\mathbb{K}$ by
>
> $$
> f(\lambda z)=\lambda p(z),\qquad\forall\lambda\in\mathbb{K}.
> $$
>
> $f$ is linear,
>
> $$
> |f(\lambda z)|=|\lambda|p(z)=p(\lambda z).
> $$
>
> By [Hahn-Banach thm](Theorem%2013%20%28Hahn-Banach%20for%20Seminorms%29.md),
>
> $$
> \exists F\colon E\to\mathbb{K}\text{ with }|F(x)|\leq p(x),\ x\in E,\quad F|_{G}=f,
> $$
>
> i.e. $F(\lambda z)=f(\lambda z)=\lambda p(z)$. $\lambda=1\Rightarrow F(z)=p(z)$. $\blacksquare$

###### Dependencies.
- [Theorem 13 (Hahn-Banach for Seminorms)](Theorem%2013%20%28Hahn-Banach%20for%20Seminorms%29.md)
- [Definition 09 (Seminorm)](Definition%2009%20%28Seminorm%29.md)

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied upper-board photograph containing the corollary and its proof.  
[3] Supplied lower-board photograph and its clearer version, containing the normed-space remark. The annotation “follow from corollary” was clarified by the user.

#mathematics #functional-analysis #corollary
