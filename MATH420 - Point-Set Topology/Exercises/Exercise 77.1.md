
> [!ex] [[Exercise 77.1]]: Let $X=\mathbb R$. For each $x\in X$, define
> $$
> \eta(x)=
> \begin{cases}
> \{N\subseteq X\mid\exists\varepsilon>0,\ (x-\varepsilon,x+\varepsilon)\cap\mathbb Q\subseteq N\},&x\in\mathbb Q,\\
> \{N\subseteq X\mid\exists\varepsilon>0,\ (x-\varepsilon,x+\varepsilon)\subseteq N\},&x\notin\mathbb Q.
> \end{cases}
> $$
> (a) Show that the classes $\eta(x)$ satisfy the four neighbourhood system properties.
>
> (b) Construct the topology $\mathcal T$ determined by these neighbourhood systems.
>
> (c) Consider the topology
> $$
> \mathcal T'=\{G\setminus(F\setminus\mathbb Q)\mid G\text{ is usual open},\ F\text{ is usual closed}\}.
> $$
> Prove that $\mathcal T=\mathcal T'$.
>
> (d) Determine whether $\mathcal T$ is strictly finer than the usual topology on $\mathbb R$. Justify your answer.

###### Solution.
> [!pf] *Solution.*
> (a) Write $I_\varepsilon(x)=(x-\varepsilon,x+\varepsilon)$ and let
> $$
> B_\varepsilon(x)=
> \begin{cases}
> I_\varepsilon(x)\cap\mathbb Q,&x\in\mathbb Q,\\
> I_\varepsilon(x),&x\notin\mathbb Q.
> \end{cases}
> $$
> Then $\eta(x)=\{N\subseteq X\mid B_\varepsilon(x)\subseteq N\text{ for some }\varepsilon>0\}$. In particular, $X\in\eta(x)$.
>
> i. If $N\in\eta(x)$, choose $\varepsilon>0$ with $B_\varepsilon(x)\subseteq N$. Since $x\in B_\varepsilon(x)$, we get $x\in N$.
>
> ii. If $N_1,N_2\in\eta(x)$, choose $\varepsilon_i>0$ with $B_{\varepsilon_i}(x)\subseteq N_i$ for $i=1,2$. For $\varepsilon=\min\{\varepsilon_1,\varepsilon_2\}$, $B_\varepsilon(x)\subseteq N_1\cap N_2$, proving $N_1\cap N_2\in\eta(x)$.
>
> iii. If $N\in\eta(x)$ and $N\subseteq N'\subseteq X$, then some $B_\varepsilon(x)\subseteq N\subseteq N'$, so $N'\in\eta(x)$.
>
> iv. Let $N\in\eta(x)$ and choose $\varepsilon>0$ with $B_\varepsilon(x)\subseteq N$. Put $M=B_{\varepsilon/2}(x)\in\eta(x)$. If $y\in M$, then $|x-y|<\varepsilon/2$ and $I_{\varepsilon/2}(y)\subseteq I_\varepsilon(x)$. If $x\in\mathbb Q$, then $y\in\mathbb Q$, so $B_{\varepsilon/2}(y)\subseteq I_\varepsilon(x)\cap\mathbb Q=B_\varepsilon(x)$. If $x\notin\mathbb Q$, then $B_{\varepsilon/2}(y)\subseteq I_\varepsilon(x)=B_\varepsilon(x)$. In either case, $B_{\varepsilon/2}(y)\subseteq N$, so $N\in\eta(y)$.
>
> (b) By [[Theorem 17 (Topology from Neighbourhood Systems)]],
> $$
> \mathcal T=\{U\subseteq X\mid\forall x\in U,\ \exists\varepsilon>0:\ B_\varepsilon(x)\subseteq U\}.
> $$
> If $U\in\mathcal T$, choose for each $x\in U$ an open interval $I_x$ centered at $x$ such that $I_x\cap\mathbb Q\subseteq U$ for rational $x$ and $I_x\subseteq U$ for irrational $x$. Let
> $$
> G=\bigcup_{x\in U\cap\mathbb Q}I_x,\qquad H=\bigcup_{x\in U\setminus\mathbb Q}I_x.
> $$
> Both $G,H$ are usual open, and $U=H\cup(G\cap\mathbb Q)$. Conversely, for usual open $G,H$, every point of $H$ has an ordinary interval contained in $H$, and every rational point of $G$ has an interval whose rational part is contained in $G\cap\mathbb Q$. Hence $H\cup(G\cap\mathbb Q)\in\mathcal T$. Thus
> $$
> \mathcal T=\{H\cup(G\cap\mathbb Q)\mid G,H\text{ are usual open}\}.
> $$
>
> (c) If $U\in\mathcal T$, write $U=H\cup(G\cap\mathbb Q)$ as in (b). Since $G\cup H$ is usual open and $X\setminus H$ is usual closed,
> $$
> U=(G\cup H)\setminus\big((X\setminus H)\setminus\mathbb Q\big)\in\mathcal T'.
> $$
> Conversely, if $U=K\setminus(F\setminus\mathbb Q)\in\mathcal T'$, then
> $$
> U=(K\setminus F)\cup(K\cap\mathbb Q).
> $$
> Both $K\setminus F$ and $K$ are usual open, so $U\in\mathcal T$ by (b). Therefore $\mathcal T=\mathcal T'$.
>
> (d) Let $\mathcal U$ be the usual topology. Every $H\in\mathcal U$ belongs to $\mathcal T$ by (b), taking $G=\emptyset$. Moreover, $\mathbb Q\in\mathcal T$ by taking $H=\emptyset$ and $G=X$, but $\mathbb Q\notin\mathcal U$ since every nonempty open interval contains irrational points. Hence $\mathcal U\subsetneq\mathcal T$. $\blacksquare$

###### Dependencies.
- [[Definition 01 (Topological Space)]]
- [[Definition 04 (Coarser And Finer Topologies)]]
- [[Definition 22 (Neighbourhoods and Neighbourhood Systems)]]
- [[Theorem 16 (Neighbourhood System Properties)]]
- [[Theorem 17 (Topology from Neighbourhood Systems)]]

###### References.
[1] Original midterm practice problem (ChatGPT problem-solving session, 2026-11-28).

#mathematics #point-set-topology #exercise
