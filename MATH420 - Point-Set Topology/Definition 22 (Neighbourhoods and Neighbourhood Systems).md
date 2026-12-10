
> [!def] [Definition 22 (Neighbourhoods and Neighbourhood Systems)](Definition%2022%20%28Neighbourhoods%20and%20Neighbourhood%20Systems%29.md): Let $(X,\mathcal{T})$ be a topological space and $A,N\subseteq X$. The set $N$ is a **neighbourhood** of $A$ if there exists $U\in\mathcal{T}$ such that $A\subseteq U\subseteq N$. The class of all neighbourhoods of $A$ is its **neighbourhood system**, denoted $\eta(A)$, so
>
> $$
> \eta(A)=\{N\subseteq X\mid A\subseteq U\subseteq N\text{ for some }U\in\mathcal{T}\}.
> $$
>

> [!rem] For a point $x\in X$, write $\eta(x)=\eta(\{x\})=\{N\subseteq X\mid x\in U\subseteq N\text{ for some }U\in\mathcal{T}\}$. Thus $N\in\eta(x)$ if and only if $x\in N^\circ$.

Also, when the topology is not defined, we cant use the formulation $N^* = int(N)$. Instead, 
![[Pasted image 20261201182659.png]]
###### Examples.
> [!eg] Ex. 3: For the five-point example, $\eta(c)=\{\{a,c,d\},\{a,b,c,d\},\{a,c,d,e\},X\}$ and $\eta(e)=\{\{a,b,e\},\{a,b,c,e\},\{a,b,d,e\},X\}$ (see [Exercise 72 (Neighbourhoods in a Five-Point Space)](Exercises/Exercise%2072%20%28Neighbourhoods%20in%20a%20Five-Point%20Space%29.md)).

Ex. 0: Örneğin \(\mathbb R\)’de \(|t|\le 1\) koşulunu sağlayan noktalar \([-1,1]\) kümesini oluşturur. Bu küme \(0\)’ın bir neighborhood’ıdır, çünkü \(0\in(-1,1)\subseteq[-1,1]\).

> [!eg] Ex. 1: In an indiscrete space, $\eta(x)=\{X\}$ (see [Exercise 73 (Neighbourhoods in Indiscrete Spaces)](Exercises/Exercise%2073%20%28Neighbourhoods%20in%20Indiscrete%20Spaces%29.md)).

> [!eg] Ex. 2: In a discrete space, $\eta(x)=\{N\subseteq X\mid x\in N\}$ (see [Exercise 74 (Neighbourhoods in Discrete Spaces)](Exercises/Exercise%2074%20%28Neighbourhoods%20in%20Discrete%20Spaces%29.md)).

> [!eg] Ex. 4: In the cofinite topology, the neighbourhoods of $x$ are exactly the cofinite open sets containing $x$ (see [Exercise 77 (Neighbourhoods in Cofinite Spaces)](Exercises/Exercise%2077%20%28Neighbourhoods%20in%20Cofinite%20Spaces%29.md)).

> [!eg] Ex. 5: For the particular point topology on $\mathbb{R}$ with included point $0$, the requested descriptions of $\eta(0)$ and $\eta(x)$ for $x\ne0$ are {unresolved} (see [Exercise 103 (Neighbourhoods in Particular Point Topology)](Exercises/Exercise%20103%20%28Neighbourhoods%20in%20Particular%20Point%20Topology%29.md)).

> [!eg] Ex. 6: For the usual real topology, membership of $(0,2]$, $(0,1]$, $[1,2)$, and $(1,3]$ in $\eta(1)$ is {unresolved} (see [Exercise 104 (Interval Neighbourhoods of One)](Exercises/Exercise%20104%20%28Interval%20Neighbourhoods%20of%20One%29.md)).

> [!eg] Ex. 7: For $x\in Y\subseteq X$ with the subspace topology, $\eta_Y(x)=\{N\cap Y\mid N\in\eta_X(x)\}$ (see [Exercise 105 (Subspace Exterior Boundary and Neighbourhoods)](Exercises/Exercise%20105%20%28Subspace%20Exterior%20Boundary%20and%20Neighbourhoods%29.md)).

> [!eg] Ex. 8: For every $x$, the open members of $\eta(x)$ form a neighbourhood base at $x$ (see [Exercise 112 (Open Neighbourhoods Form Local Bases)](Exercises/Exercise%20112%20%28Open%20Neighbourhoods%20Form%20Local%20Bases%29.md)).

> [!eg] Ex. 9: In a discrete space, $\{\{x\}\}$ is a neighbourhood base at each $x$ (see [Exercise 113 (Singleton Bases in Discrete Spaces)](Exercises/Exercise%20113%20%28Singleton%20Bases%20in%20Discrete%20Spaces%29.md)).

> [!eg] Ex. 10: In the usual real line, $\{(x-\varepsilon,x+\varepsilon)\mid\varepsilon>0\}$ is a neighbourhood base at $x$ (see [Exercise 114 (Interval Local Bases on Reals)](Exercises/Exercise%20114%20%28Interval%20Local%20Bases%20on%20Reals%29.md)).

> [!eg] Ex. 11: For $\mathcal{B}\subseteq\mathcal{T}$, the families $\{M\in\mathcal{B}\mid x\in M\}$ are neighbourhood bases at every point if and only if $\mathcal{B}$ is a basis (see [Exercise 115 (Bases from Local Bases)](Exercises/Exercise%20115%20%28Bases%20from%20Local%20Bases%29.md)).

###### Dependencies.
- [Definition 01 (Topological Space)](Definition%2001%20(Topological%20Space).md)
- [Definition 16 (Interior)](Definition%2016%20%28Interior%29.md)
- Neighbourhood Bases {unresolved}

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 5-Lecture 1.pdf](_attachments/420-Week%205-Lecture%201.pdf) (pp. 122 (15)).
[3] [420-Week 6-Lecture 1.pdf](_attachments/420-Week%206-Lecture%201.pdf) (pp. 122 (1), 123 (2)).
[4] [420-Week 6-Lecture 2.pdf](_attachments/420-Week%206-Lecture%202.pdf) (pp. 131 (1), 132 (2), 133 (3), 136 (6)).

[5] [420-Exercise Set 4.pdf](_attachments/420-Exercise%20Set%204.pdf) (pp. unnumbered (1)).

[6] [420-Week 11-Lecture 2.pdf](_attachments/420-Week%2011-Lecture%202.pdf) (pp. 276 (1), 277 (2)).

#mathematics #point-set-topology #definition
