
> [!lem] [Lemma 09 (Lovász’s Coloring Order Lemma)](Lemma%2009%20%28Lov%C3%A1sz%E2%80%99s%20Coloring%20Order%20Lemma%29.md): Let $r\geq3$. An $r$-regular, $2$-connected, noncomplete graph $G$ has a vertex $v$ with nonadjacent neighbors $x,y$ such that $G-x-y$ is connected.

###### Proof.
> [!pf] *Proof.* If $G$ is $3$-connected, take a vertex with two nonadjacent neighbors and delete those neighbors. If $\kappa(G)=2$, choose a $2$-cut $\{u,v\}$. The graph $G-v$ has at least two end-blocks, and $v$ has neighbors in them. Choose such neighbors $x,y$ in distinct end-blocks. They are nonadjacent, and removing them leaves the remainder connected, using the absence of cut-vertices within blocks and $r\geq3$. $\blacksquare$

###### Dependencies.
- [Definition 41 (Cut-Vertices Bridges and Blocks)](../Chapter%202/Definition%2041%20%28Cut-Vertices%20Bridges%20and%20Blocks%29.md)
- [Definition 43 (Vertex and Edge Connectivity)](../Chapter%202/Definition%2043%20%28Vertex%20and%20Edge%20Connectivity%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 107 (124), 108 (125)). Source lemma 4.10.

![Original textbook passage, printed page 107](../_attachments/bickle-source-4-10-p124.png)

![Original textbook passage, printed page 108](../_attachments/bickle-source-4-10-p125.png)

#mathematics #graph-theory #lemma
