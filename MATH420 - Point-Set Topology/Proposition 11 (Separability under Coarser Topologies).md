
> [!prop] [Proposition 11 (Separability under Coarser Topologies)](Proposition%2011%20%28Separability%20under%20Coarser%20Topologies%29.md): Let $\mathcal{T}\subseteq\mathcal{T}'$ be topologies on $X$. If $(X,\mathcal{T}')$ is separable, then $(X,\mathcal{T})$ is separable. The converse need not hold.

> [!rem] The density criterion in the source must quantify over nonempty open sets.

###### Examples.
> [!eg] Ex. 1: On $X=\mathbb{R}$, let $\mathcal{T}$ be the cofinite topology and $\mathcal{T}'$ the cocountable topology. Then $\mathcal{T}\subseteq\mathcal{T}'$, and $(X,\mathcal{T})$ is separable by [Exercise 116 (Separability of Cofinite Spaces)](Exercises/Exercise%20116%20%28Separability%20of%20Cofinite%20Spaces%29.md). A set $A\subseteq X$ is $\mathcal{T}'$-closed if and only if $X\setminus A\in\mathcal{T}'$, equivalently if and only if $X\setminus A=\emptyset$ or $A$ is countable. Thus the closed sets are $X$ and the countable subsets, and
>
> $$
> \operatorname{cl}_{\mathcal{T}'}(A)=\begin{cases}A,&\text{if }A\text{ is countable},\\ \mathbb{R},&\text{if }A\text{ is uncountable}.\end{cases}
> $$
>
> No countable subset can therefore be dense in the uncountable set $\mathbb{R}$. Hence $(\mathbb{R},\mathcal{T}')$ is not separable.

###### Proof.
> [!pf] *Proof.* Suppose that $(X,\mathcal{T}')$ is separable. There is a countable $A\subseteq X$ with $\operatorname{cl}_{\mathcal{T}'}(A)=X$. To show $\operatorname{cl}_{\mathcal{T}}(A)=X$, it suffices to show that every nonempty $\mathcal{T}$-open set meets $A$. Let $U\in\mathcal{T}$ be nonempty. Since $\mathcal{T}\subseteq\mathcal{T}'$, we have $U\in\mathcal{T}'$. Density of $A$ in the finer topology gives $U\cap A\ne\emptyset$. Hence $\operatorname{cl}_{\mathcal{T}}(A)=X$, and $(X,\mathcal{T})$ is separable.$\blacksquare$

###### Dependencies.
- [Definition 46 (Separable Spaces)](Definition%2046%20%28Separable%20Spaces%29.md)
- [Definition 04 (Coarser And Finer Topologies)](Definition%2004%20%28Coarser%20And%20Finer%20Topologies%29.md)
- [Definition 19 (Closure)](Definition%2019%20%28Closure%29.md)
- [Definition 20 (Dense Subsets)](Definition%2020%20%28Dense%20Subsets%29.md)
- [Proposition 08 (Density via a Basis)](Proposition%2008%20%28Density%20via%20a%20Basis%29.md)
- [Exercise 116 (Separability of Cofinite Spaces)](Exercises/Exercise%20116%20%28Separability%20of%20Cofinite%20Spaces%29.md)
- [Exercise 35 (Cocountable Topology and Closed Sets)](Exercises/Exercise%2035%20%28Cocountable%20Topology%20and%20Closed%20Sets%29.md)
- Countable Sets {unresolved}

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 2.pdf](_attachments/420-Week%2011-Lecture%202.pdf) (pp. 282 (7), 283 (8)).

[3] [420-Week 11-Lecture 3 blackboard photograph](_attachments/420-Week%2011-Lecture%203/WhatsApp%20Image%202026-12-10%20at%2014.30.07%20%284%29.jpeg).
[4] [420-Week 11-Lecture 3 blackboard photograph](_attachments/420-Week%2011-Lecture%203/WhatsApp%20Image%202026-12-10%20at%2014.30.07%20%283%29.jpeg).

#mathematics #point-set-topology #proposition
