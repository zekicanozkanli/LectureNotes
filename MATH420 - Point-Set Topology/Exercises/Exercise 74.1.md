
> [!ex] [[Exercise 74.1]]: Let $X=\mathbb R$ and consider the collection
> $$
> \mathcal T=\{U\subseteq X\mid U\subseteq\mathbb Q\ \text{or}\ (0\in U\ \text{and}\ \mathbb Q\setminus U\text{ is finite})\}.
> $$
> (a) Show that $\mathcal T$ is a topology on $X$.
>
> (b) Explicitly determine $\eta(0)$, $\eta(1)$, and $\eta(\sqrt 2)$.
>
> (c) Consider the subsets
> $$
> \begin{aligned}
> A&=(\mathbb Q\setminus\{1\})\cup\{\sqrt 2\},\\
> B&=(\mathbb Q\setminus\{0\})\cup\{\sqrt 2\},\\
> C&=(\mathbb R\setminus\mathbb Q)\cup\{0\}.
> \end{aligned}
> $$
> For each of $A,B,C$, determine all points $x\in X$ for which the given set is a neighbourhood of $x$.
>
> (d) Determine which of $A,B,C$ are open and which are closed.

###### Solution.
> [!pf] *Solution.*
> (a) Clearly $\emptyset,X\in\mathcal T$. Let $\{U_i\}_{i\in I}\subseteq\mathcal T$. If every $U_i\subseteq\mathbb Q$, then $\bigcup_{i\in I}U_i\subseteq\mathbb Q$. Otherwise, some $U_j$ contains $0$ and $\mathbb Q\setminus U_j$ is finite; hence $0\in\bigcup_{i\in I}U_i$ and $\mathbb Q\setminus\bigcup_{i\in I}U_i\subseteq\mathbb Q\setminus U_j$ is finite. Thus the union belongs to $\mathcal T$. For $U,V\in\mathcal T$, if either is contained in $\mathbb Q$, then $U\cap V\subseteq\mathbb Q$. Otherwise, $0\in U\cap V$ and
> $$
> \mathbb Q\setminus(U\cap V)=(\mathbb Q\setminus U)\cup(\mathbb Q\setminus V)
> $$
> is finite. Therefore $U\cap V\in\mathcal T$, so $\mathcal T$ is a topology.
>
> (b) For every $q\in\mathbb Q$, $\{q\}\in\mathcal T$, so $N\in\eta(q)$ iff $q\in N$. For $x\notin\mathbb Q$, any open $U$ satisfying $x\in U\subseteq N$ must contain $0$ and have finite $\mathbb Q\setminus U$. Hence $0\in N$ and $\mathbb Q\setminus N\subseteq\mathbb Q\setminus U$ is finite. Conversely, these conditions together with $x\in N$ imply that $N$ itself is open. In particular,
> $$
> \begin{aligned}
> \eta(0)&=\{N\subseteq\mathbb R\mid 0\in N\},\\
> \eta(1)&=\{N\subseteq\mathbb R\mid 1\in N\},\\
> \eta(\sqrt 2)&=\{N\subseteq\mathbb R\mid \{0,\sqrt 2\}\subseteq N,\ \mathbb Q\setminus N\text{ is finite}\}.
> \end{aligned}
> $$
>
> (c) For any $S\subseteq X$, $\{x\in X\mid S\in\eta(x)\}=S^\circ$. By (b),
> $$
> A^\circ=A,\qquad B^\circ=\mathbb Q\setminus\{0\},\qquad C^\circ=\{0\}.
> $$
> Indeed, $A$ satisfies the open-set condition for irrational points, whereas $B$ excludes $0$ and $\mathbb Q\setminus C$ is infinite.
>
> (d) By (c), only $A$ is open. The complements are
> $$
> \begin{aligned}
> X\setminus A&=((\mathbb R\setminus\mathbb Q)\setminus\{\sqrt 2\})\cup\{1\},\\
> X\setminus B&=((\mathbb R\setminus\mathbb Q)\setminus\{\sqrt 2\})\cup\{0\},\\
> X\setminus C&=\mathbb Q\setminus\{0\}.
> \end{aligned}
> $$
> The first is not open because it contains an irrational point but excludes $0$; the second is not open because it contains irrational points but its rational complement is infinite. The third is open since it is contained in $\mathbb Q$. Thus $A$ is open but not closed, $B$ is neither open nor closed, and $C$ is closed but not open. $\blacksquare$

###### Dependencies.
- [[Definition 01 (Topological Space)]]
- [[Definition 02 (Closed Sets)]]
- [[Definition 16 (Interior)]]
- [[Definition 22 (Neighbourhoods and Neighbourhood Systems)]]
- [[Theorem 15 (Openness via Neighbourhoods)]]

###### References.
[1] Original midterm practice problem (ChatGPT problem-solving session, 2026-11-28).

#mathematics #point-set-topology #exercise
