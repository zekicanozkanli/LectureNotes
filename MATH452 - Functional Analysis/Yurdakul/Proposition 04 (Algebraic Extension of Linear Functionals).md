
> [!prop] [Proposition 04 (Algebraic Extension of Linear Functionals)](Proposition%2004%20%28Algebraic%20Extension%20of%20Linear%20Functionals%29.md) — Let $G$ be a linear subspace of a vector space $E$ over $\mathbb{K}\in\{\mathbb{R},\mathbb{C}\}$. Every linear functional $f\colon G\to\mathbb{K}$ has a linear extension $\widetilde{f}\colon E\to\mathbb{K}$.

###### Motivation.
The lecture asks how to extend a linear functional from a subspace to the whole space. An *algebraic extension* is obtained using a complementary subspace and a projection. The further question is how to obtain a *continuous extension* in the normed-space setting.

###### Proof.
> [!pf] *Proof.* Choose an algebraic complement $H$ of $G$ in $E$, so $E=G\oplus H$, and let $P\colon E\to G$ be the projection onto $G$ along $H$. Thus $P(g+h)=g$ for $g\in G$ and $h\in H$. The composition
>
> $$
> E\xrightarrow{P}G\xrightarrow{f}\mathbb{K},\qquad \widetilde{f}=f\circ P,
> $$
>
> is linear and satisfies $\widetilde{f}|_{G}=f$, since $P(g)=g$ for every $g\in G$. $\blacksquare$

###### Dependencies.
- Linear Functional {unresolved}
- Algebraic Complement {unresolved}
- Projection Along a Complement {unresolved}

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph 1. The projection diagram and scalar field were confirmed by the user.

#mathematics #functional-analysis #proposition
