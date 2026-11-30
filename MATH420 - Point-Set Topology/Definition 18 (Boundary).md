
> [!def] [[Definition 18 (Boundary)]]: Let $(X,\mathcal T)$ be a topological space and $A\subseteq X$. A **boundary point** of $A$ is a point $x\in X$ that is neither an interior point nor an exterior point of $A$. The set of all boundary points is the **boundary** of $A$, denoted $\partial A$ or $\operatorname{bdy}(A)$. Thus $\partial A=X\setminus(A^\circ\cup\operatorname{ext}(A))$.

> [!rem] The sets $A^\circ$, $\operatorname{ext}(A)$, and $\partial A$ are pairwise disjoint, and $A^\circ\cup\operatorname{ext}(A)\cup\partial A=X$. Since $A^\circ$ and $\operatorname{ext}(A)$ are open, $\partial A$ is closed. Also $\partial(X\setminus A)=\partial A$.

###### Examples.
> [!eg] Ex. 1: In the five-point example, $\partial A=\{b,e\}$ (see [[Exercise 62 (Boundary in a Five-Point Space)]]).

> [!eg] Ex. 2: In the four-point example, $\partial A=\{a,b,c\}$ while $\partial\overline A=\emptyset$ (see [[Exercise 64 (Closure in a Four-Point Space)]]).

> [!eg] Ex. 3: The requested formula for $\partial_Y(A)$ in a subspace is {unresolved} (see [Exercise 105 (Subspace Exterior Boundary and Neighbourhoods)](Exercises/Exercise%20105%20%28Subspace%20Exterior%20Boundary%20and%20Neighbourhoods%29.md)).

> [!eg] Ex. 4: For $A\subseteq X$ and $B\subseteq Y$ in a product space, $\partial(A\times B)=(\partial A\times\overline{B})\cup(\overline{A}\times\partial B)$ (see [Exercise 107 (Boundary of a Product)](Exercises/Exercise%20107%20%28Boundary%20of%20a%20Product%29.md)).

###### Proof.
> [!pf] *Proof.* For the complement identity, $\partial(X\setminus A)=X\setminus((X\setminus A)^\circ\cup\operatorname{ext}(X\setminus A))=X\setminus(\operatorname{ext}(A)\cup A^\circ)=\partial A$.$\blacksquare$

###### Dependencies.
- [[Definition 01 (Topological Space)]]
- [[Definition 02 (Closed Sets)]]
- [[Definition 16 (Interior)]]
- [[Definition 17 (Exterior)]]
- [[Theorem 09 (Interior as Largest Open Subset)]]

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [[_attachments/420-Week 4-Lecture 1.pdf]] (pp. 91 (11), 92 (12)).
[3] [[_attachments/420-Week 4-Lecture 2.pdf]] (pp. 92 (1), 94 (3)).
[4] [[_attachments/420-Week 4-Lecture 3.pdf]] (pp. 103 (5), 104 (6)).

[5] [420-Exercise Set 4.pdf](_attachments/420-Exercise%20Set%204.pdf) (pp. unnumbered (1)).

#mathematics #point-set-topology #definition
