
> [!thm] [Theorem 47 (Closed Relations and Hausdorff Quotients)](Theorem%2047%20%28Closed%20Relations%20and%20Hausdorff%20Quotients%29.md): Let $(X,\mathcal{T})$ be a topological space, let $E$ be an equivalence relation on $X$, and let $\pi:X\to X/E$, $\pi(x)=[x]$, be the natural function. If $\pi$ is open and $E\subseteq X\times X$ is closed in the product topology, then $X/E$ with the quotient topology is Hausdorff.

###### Examples.
> [!eg] Ex. 1: Let $X=\{a,b,c\}$, $\mathcal{T}=\{\emptyset,\{a\},\{b,c\},X\}$, and $E=\{(a,a),(b,b),(c,c),(b,c),(c,b)\}$. The classes are $\pi(a)=[a]=\{a\}=A$ and $\pi(b)=\pi(c)=\{b,c\}=B$, so $X/E=\{A,B\}$. The inverse images are
>
> $$
> \begin{aligned}
> \pi^{-1}(\emptyset)&=\emptyset\in\mathcal{T},&\pi^{-1}(\{A\})&=\{a\}\in\mathcal{T},\\
> \pi^{-1}(\{B\})&=\{b,c\}\in\mathcal{T},&\pi^{-1}(X/E)&=X\in\mathcal{T}.
> \end{aligned}
> $$
>
> Thus the quotient topology is $\mathcal{V}=\{\emptyset,\{A\},\{B\},X/E\}$, the discrete topology. Moreover, $\pi(\emptyset)=\emptyset$, $\pi(\{a\})=\{A\}$, $\pi(\{b,c\})=\{B\}$, and $\pi(X)=X/E$ are all open, so $\pi$ is open. The sets $\{(a,b),(a,c)\}=\{a\}\times\{b,c\}$ and $\{(b,a),(c,a)\}=\{b,c\}\times\{a\}$ belong to the rectangular basis. Hence
>
> $$
> (X\times X)\setminus E=\{(a,b),(b,a),(a,c),(c,a)\}=(\{a\}\times\{b,c\})\cup(\{b,c\}\times\{a\})
> $$
>
> is open in the product topology, so $E$ is closed. The theorem therefore shows that the quotient is Hausdorff.

###### Proof.
> [!pf] *Proof.* Let $[x],[y]\in X/E$ be distinct equivalence classes. Then $(x,y)\notin E$. Since $E$ is closed in $X\times X$, choose open sets $U,V\in\mathcal{T}$ such that $(x,y)\in U\times V$ and $(U\times V)\cap E=\emptyset$. Because $\pi$ is open, $\pi(U)$ and $\pi(V)$ are open in the quotient and contain $[x]$ and $[y]$, respectively. It remains to show that they are disjoint. Suppose $[z]\in\pi(U)\cap\pi(V)$. There exist $u\in U$ and $v\in V$ with $[z]=[u]=[v]$. Thus $(u,v)\in E$ and $(u,v)\in U\times V$, contradicting $(U\times V)\cap E=\emptyset$. Hence $\pi(U)\cap\pi(V)=\emptyset$, so $X/E$ is Hausdorff.$\blacksquare$

###### Dependencies.
- [Definition 01 (Topological Space)](Definition%2001%20%28Topological%20Space%29.md)
- [Definition 02 (Closed Sets)](Definition%2002%20%28Closed%20Sets%29.md)
- [Definition 31 (Equivalence Relations and Classes)](Definition%2031%20%28Equivalence%20Relations%20and%20Classes%29.md)
- [Definition 33 (Quotient Set and Canonical Projection)](Definition%2033%20%28Quotient%20Set%20and%20Canonical%20Projection%29.md)
- [Definition 34 (Quotient and Identification Topologies)](Definition%2034%20%28Quotient%20and%20Identification%20Topologies%29.md)
- [Definition 06 (Open And Closed Functions)](Definition%2006%20%28Open%20And%20Closed%20Functions%29.md)
- [Theorem 33 (Product Topology)](Theorem%2033%20%28Product%20Topology%29.md)
- [Definition 42 (Hausdorff Spaces)](Definition%2042%20%28Hausdorff%20Spaces%29.md)

- [Definition 12 (Basis For A Topology)](Definition%2012%20%28Basis%20For%20A%20Topology%29.md)
- [0-Preliminaries](0-Preliminaries.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 9-Lecture 3 photograph](_attachments/420-Week%209-Lecture%203/WhatsApp%20Image%202026-11-26%20at%2019.25.14%20%282%29.jpeg) (p. 252).

[3] [420-Week 10-Lecture 1.pdf](_attachments/420-Week%2010-Lecture%201.pdf) (pp. 252 (6), 253 (7), 254 (8), 255 (9)).

#mathematics #point-set-topology #theorem
