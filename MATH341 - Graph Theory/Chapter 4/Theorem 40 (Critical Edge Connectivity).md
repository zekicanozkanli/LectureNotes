
> [!thm] [Theorem 40 (Critical Edge Connectivity)](Theorem%2040%20%28Critical%20Edge%20Connectivity%29.md): A $k$-critical graph, $k\geq2$, is $(k-1)$-edge-connected.

###### Proof.
> [!pf] *Proof.* The result is immediate for $k=2,3$. Suppose $k\geq4$ and a cut of at most $k-2$ edges separates vertex sets $V_{1},V_{2}$. Both induced subgraphs have $(k-1)$-colorings. Let $U_{1},\ldots,U_{t}$ be the color classes on the first side incident with cut edges, and let $k_{i}\geq1$ count the cut edges incident with $U_{i}$. Then $\sum k_{i}\leq k-2$. Assign a new color to each $U_{i}$, avoiding its at most $k_{i}$ forbidden colors and the $i-1$ already assigned colors. Since $k_{i}+i-1\leq\sum k_{j}\leq k-2$, one of the $k-1$ colors is always available. Assign the remaining colors bijectively to the other classes on that side. This yields a $(k-1)$-coloring of $G$, contradicting criticality. $\blacksquare$

###### Dependencies.
- [Definition 76 (Color-Critical Graphs)](Definition%2076%20%28Color-Critical%20Graphs%29.md)
- [Corollary T35.01 (Critical Minimum Degree)](Corollary%20T35.01%20%28Critical%20Minimum%20Degree%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 112 (129), 113 (130)). Source theorem 4.22.

![Original textbook passage, printed page 112](../_attachments/bickle-source-4-22-p129.png)

![Original textbook passage, printed page 113](../_attachments/bickle-source-4-22-p130.png)

#mathematics #graph-theory #theorem
