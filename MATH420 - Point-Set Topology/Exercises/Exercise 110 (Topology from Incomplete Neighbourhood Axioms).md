
> [!ex] [Exercise 110 (Topology from Incomplete Neighbourhood Axioms)](Exercise%20110%20%28Topology%20from%20Incomplete%20Neighbourhood%20Axioms%29.md): Midterm II, Problem 1 (10 points, suggested time 15 minutes). Let $X=\mathbb{N}\cup\{a,b\}$, where $\mathbb{N}=\{1,2,3,\ldots\}$ and $a,b\notin\mathbb{N}$ are distinct points. Let $E=\{2,4,6,\ldots\}$ and $O=\{1,3,5,\ldots\}$. For each $x\in X$, define
>
> $$
> \eta(x)=
> \begin{cases}
> \{N\subseteq X\mid x\in N\}, & x\in\mathbb{N},\\
> \{N\subseteq X\mid \{a,b\}\subseteq N,\ E\setminus N\text{ is finite}\}, & x=a,\\
> \{N\subseteq X\mid b\in N,\ O\setminus N\text{ is finite}\}, & x=b.
> \end{cases}
> $$
>
> **(a) [3 points]** Determine which of the four neighbourhood system axioms $N_1,N_2,N_3,N_4$ are satisfied by these families. If an axiom fails, provide an explicit counterexample.
>
> **(b) [3 points]** Regardless of your answer to part (a), define
>
> $$
> \mathcal{T}=\{U\subseteq X\mid U\in\eta(x)\text{ for every }x\in U\}.
> $$
>
> Show that $\mathcal{T}$ is a topology on $X$ and express it explicitly in set-builder notation without referring to $\eta$.
>
> **(c) [2 points]** Let $\eta_{\mathcal{T}}(x)$ denote the actual neighbourhood system of $x$ in $(X,\mathcal{T})$. Determine $\eta_{\mathcal{T}}(a)$ and $\eta_{\mathcal{T}}(b)$, and decide whether $\eta_{\mathcal{T}}(x)=\eta(x)$ holds for every $x\in X$.
>
> **(d) [2 points]** Let $A=E\cup\{a\}$ and $B=O\cup\{a\}$. Explicitly determine the interior, exterior, closure, and boundary of each set with respect to $\mathcal{T}$. Justify your answers briefly.

###### Proof.
> [!pf] *Proof.* **(a)** The defining conditions imply $x\in N$ whenever $N\in\eta(x)$, so $N_1$ holds. For $N_2$, let $N_1',N_2'\in\eta(x)$. Their intersection retains every required point. For $x=a$ use $P=E$, and for $x=b$ use $P=O$. In either case the intersection misses finitely many points of $P$, since
>
> $$
> P\setminus(N_1'\cap N_2')=(P\setminus N_1')\cup(P\setminus N_2').
> $$
>
> For $N_3$, any superset of $N\in\eta(x)$ retains its required points and can only decrease the set of omitted points of $E$ or $O$.
>
> Axiom $N_4$ holds at each $x\in\mathbb{N}$ by taking $M=\{x\}$ for any $N\in\eta(x)$. At $b$, for each $N\in\eta(b)$, take $M=\{b\}\cup(O\cap N)$. Then $M\in\eta(b)$ because $O\setminus M=O\setminus N$. If $y=b$, then $N\in\eta(y)$ by assumption. If $y\in O\cap N$, then $y\in N$ and $y\in\mathbb{N}$, so $N\in\eta(y)$.
>
> At $a$, take $N=E\cup\{a,b\}\in\eta(a)$. Every $M\in\eta(a)$ contains $b$, but $N\notin\eta(b)$ because $O\setminus N=O$ is infinite. Hence $N_4$ fails at $a$.
>
> **(b)** The empty set belongs to $\mathcal{T}$ vacuously, and $X\in\mathcal{T}$ since $X\in\eta(x)$ for all $x\in X$. Let $(U_i)_{i\in I}$ be a family in $\mathcal{T}$. If $x\in\bigcup_{i\in I}U_i$, then $x\in U_j$ for some $j\in I$. Thus $U_j\in\eta(x)$ and $N_3$ gives $\bigcup_{i\in I}U_i\in\eta(x)$. For $U,V\in\mathcal{T}$ and $x\in U\cap V$, both $U,V$ belong to $\eta(x)$, so $N_2$ gives $U\cap V\in\eta(x)$. This proves closure under binary intersections and hence under all finite intersections. Therefore $\mathcal{T}$ is a topology.
>
> The condition $U\in\eta(x)$ is automatic for $x\in U\cap\mathbb{N}$. Applying the defining conditions at $a$ and $b$ gives
>
> $$
> \mathcal{T}=
> \left\{U\subseteq X\,\middle|\,
> \begin{array}{l}
> a\in U\ \Longrightarrow\ b\in U\text{ and }E\setminus U\text{ is finite},\\
> b\in U\ \Longrightarrow\ O\setminus U\text{ is finite}
> \end{array}
> \right\}.
> $$
>
> The two implications describe exactly the sets in $\mathcal T$.$\blacksquare$

###### Solution.
> [!sol] *Solution.* **(c)** An open set containing $a$ must contain $b$ and all but finitely many natural numbers. Every superset of such an open set inherits these properties. Conversely, any set with these properties is itself open. Therefore
>
> $$
> \eta_{\mathcal{T}}(a)=\{N\subseteq X\mid \{a,b\}\subseteq N,\ \mathbb{N}\setminus N\text{ is finite}\}.
> $$
>
> An open set containing $b$ contains all but finitely many odd numbers. Conversely, if $b\in N$ and $O\setminus N$ is finite, then $N\setminus\{a\}$ is an open set containing $b$ and contained in $N$. Hence
>
> $$
> \eta_{\mathcal{T}}(b)=\{N\subseteq X\mid b\in N,\ O\setminus N\text{ is finite}\}=\eta(b).
> $$
>
> Each natural number has an open singleton, so $\eta_{\mathcal{T}}(n)=\eta(n)$ for all $n\in\mathbb{N}$. Equality fails exactly at $a$, since $E\cup\{a,b\}\in\eta(a)$ but $E\cup\{a,b\}\notin\eta_{\mathcal{T}}(a)$.
>
> **(d)** Every natural number in $A$ or $B$ is an interior point, and neither set contains $b$, which every neighbourhood of $a$ must contain. Thus $\operatorname{int}(A)=E$ and $\operatorname{int}(B)=O$. Since $X\setminus A=O\cup\{b\}$ is open, $\operatorname{ext}(A)=O\cup\{b\}$. The complement $X\setminus B=E\cup\{b\}$ contains no odd numbers, so $b$ is outside its interior and $\operatorname{ext}(B)=E$. Using $\overline{S}=X\setminus\operatorname{ext}(S)$ and $\partial S=\overline{S}\setminus\operatorname{int}(S)$ gives the remaining entries.
>
> | Set | Interior | Exterior | Closure | Boundary |
> |---|---|---|---|---|
> | $A$ | $E$ | $O\cup\{b\}$ | $E\cup\{a\}$ | $\{a\}$ |
> | $B$ | $O$ | $E$ | $O\cup\{a,b\}$ | $\{a,b\}$ |
>
> These are the four set operations in $(X,\mathcal{T})$.$\blacksquare$

###### Dependencies.
- [Definition 01 (Topological Space)](../Definition%2001%20%28Topological%20Space%29.md)
- [Definition 16 (Interior)](../Definition%2016%20%28Interior%29.md)
- [Definition 17 (Exterior)](../Definition%2017%20%28Exterior%29.md)
- [Definition 18 (Boundary)](../Definition%2018%20%28Boundary%29.md)
- [Definition 19 (Closure)](../Definition%2019%20%28Closure%29.md)
- [Definition 22 (Neighbourhoods and Neighbourhood Systems)](../Definition%2022%20%28Neighbourhoods%20and%20Neighbourhood%20Systems%29.md)
- [Theorem 16 (Neighbourhood System Properties)](../Theorem%2016%20%28Neighbourhood%20System%20Properties%29.md)
- [Theorem 17 (Topology from Neighbourhood Systems)](../Theorem%2017%20%28Topology%20from%20Neighbourhood%20Systems%29.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.  
[2] Original Midterm II practice problem (ChatGPT problem-solving session, 2026-12-01).

#mathematics #point-set-topology #exercise
