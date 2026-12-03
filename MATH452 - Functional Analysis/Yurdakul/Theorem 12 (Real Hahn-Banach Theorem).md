
> [!thm] [Theorem 12 (Real Hahn-Banach Theorem)](Theorem%2012%20%28Real%20Hahn-Banach%20Theorem%29.md) — Let $E$ be a real vector space, let $p\colon E\to\mathbb{R}^{+}$ be a [sublinear functional](Definition%2010%20%28Sublinear%20Functional%29.md), and let $F$ be a linear subspace of $E$. Suppose $f\colon F\to\mathbb{R}$ is linear and satisfies $f(x)\leq p(x)$ for every $x\in F$. Then there exists a linear functional $\widetilde{f}\colon E\to\mathbb{R}$ such that $\widetilde{f}|_{F}=f$ and $\widetilde{f}(x)\leq p(x)$ for every $x\in E$.

###### Proof.
> [!pf] *Proof.* Consider the set
>
> $$
> \mathcal{L}=\left\{(G,g):
> \begin{array}{l}
> F\subseteq G\subseteq E,\quad G\text{ is a linear subspace of }E,\\
> g\colon G\to\mathbb{R}\text{ is linear},\quad g|_{F}=f,\\
> g(x)\leq p(x)\text{ for every }x\in G
> \end{array}
> \right\}.
> $$
>
> Define a partial order on $\mathcal{L}$ by
>
> $$
> (G_{1},g_{1})\preceq(G_{2},g_{2})
> \quad\Longleftrightarrow\quad
> G_{1}\subseteq G_{2}\text{ and }g_{2}|_{G_{1}}=g_{1}.
> $$
>
> The set $\mathcal{L}$ is nonempty because $(F,f)\in\mathcal{L}$. Let $\mathcal{A}$ be a nonempty chain in $\mathcal{L}$ and define
>
> $$
> G_{0}=\bigcup_{(G,g)\in\mathcal{A}}G.
> $$
>
> The set $G_{0}$ is a linear subspace of $E$. Indeed, if $x,y\in G_{0}$, choose $(G_{1},g_{1}),(G_{2},g_{2})\in\mathcal{A}$ with $x\in G_{1}$ and $y\in G_{2}$. Since $\mathcal{A}$ is a chain, we may assume $(G_{1},g_{1})\preceq(G_{2},g_{2})$. Then $x,y\in G_{2}$, so $x+y\in G_{2}\subseteq G_{0}$. Likewise, if $x\in G_{0}$ and $\lambda\in\mathbb{R}$, choose a domain $G$ in the chain containing $x$. Then $\lambda x\in G\subseteq G_{0}$. Also $F\subseteq G_{0}$.
>
> Define $g_{0}\colon G_{0}\to\mathbb{R}$ by $g_{0}(x)=g(x)$ whenever $x\in G$ and $(G,g)\in\mathcal{A}$. This is well-defined because any two pairs in the chain are comparable and the functional on the larger domain restricts to the functional on the smaller domain.
>
> To check linearity, take $x,y\in G_{0}$ and choose $(G_{2},g_{2})\in\mathcal{A}$ with both $x,y\in G_{2}$, as above. For every $\lambda\in\mathbb{R}$,
>
> $$
> g_{0}(x+\lambda y)=g_{2}(x+\lambda y)
> =g_{2}(x)+\lambda g_{2}(y)
> =g_{0}(x)+\lambda g_{0}(y).
> $$
>
> Moreover, $g_{0}|_{F}=f$, and $g_{0}(x)\leq p(x)$ for every $x\in G_{0}$ because this inequality holds for each functional in the chain. Hence $(G_{0},g_{0})\in\mathcal{L}$.
>
> For every $(G,g)\in\mathcal{A}$, we have $G\subseteq G_{0}$ and $g_{0}|_{G}=g$. Thus $(G,g)\preceq(G_{0},g_{0})$, so $(G_{0},g_{0})$ is an upper bound for $\mathcal{A}$. The empty chain also has an upper bound, namely $(F,f)$.
>
> Therefore every chain in $\mathcal{L}$ has an upper bound in $\mathcal{L}$. By Zorn's lemma, $\mathcal{L}$ has a maximal element $(\widetilde{G},\widetilde{g})$.
>
> Suppose $\widetilde{G}\ne E$ and choose $z\in E\setminus\widetilde{G}$. By [Lemma 01 (One-Dimensional Dominated Extension)](Lemma%2001%20%28One-Dimensional%20Dominated%20Extension%29.md), $\widetilde{g}$ has a linear extension $\widehat{g}\colon\widehat{G}\to\mathbb{R}$, where $\widehat{G}=\operatorname{span}(\widetilde{G}\cup\{z\})$, such that $\widehat{g}(x)\leq p(x)$ for every $x\in\widehat{G}$. Hence $(\widehat{G},\widehat{g})\in\mathcal{L}$ and $(\widetilde{G},\widetilde{g})\prec(\widehat{G},\widehat{g})$, since $z\in\widehat{G}\setminus\widetilde{G}$. This contradicts maximality. Therefore $\widetilde{G}=E$, and $\widetilde{f}=\widetilde{g}$ is the desired extension. $\blacksquare$

###### Dependencies.
- [Definition 10 (Sublinear Functional)](Definition%2010%20%28Sublinear%20Functional%29.md)
- [Lemma 01 (One-Dimensional Dominated Extension)](Lemma%2001%20%28One-Dimensional%20Dominated%20Extension%29.md)
- Linear Functional {unresolved}
- Partially Ordered Set {unresolved}
- Chain {unresolved}
- Zorn's Lemma {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph of the real Hahn-Banach theorem and the beginning of its proof.  
[3] Supplied continuation photograph constructing the chain's upper bound and applying Zorn's lemma.  
[4] Supplied final photograph proving that the maximal domain equals $E$.

#mathematics #functional-analysis #theorem
