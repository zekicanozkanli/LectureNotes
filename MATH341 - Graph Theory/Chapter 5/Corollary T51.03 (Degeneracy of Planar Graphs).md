
> [!cor] [Corollary T51.03 (Degeneracy of Planar Graphs)](Corollary%20T51.03%20%28Degeneracy%20of%20Planar%20Graphs%29.md): Every planar graph is $5$-degenerate. Every planar graph of order at least $4$ has at least four vertices of degree at most $5$.

> [!rem] Together with the degeneracy coloring bound, this immediately implies that planar graphs are $6$-colorable.

###### Proof.
> [!pf] *Proof.* Extend the graph to a maximal planar graph. Its degree identity gives $3n_{3}+2n_{4}+n_{5}\geq12$, so at least four vertices have degree at most $5$. Their degrees cannot increase when added edges are removed. Since every subgraph of a planar graph is planar, every subgraph has minimum degree at most $5$, proving degeneracy at most $5$. $\blacksquare$

###### Dependencies.
- [Corollary T51.02 (Planar Degree Identity)](Corollary%20T51.02%20%28Planar%20Degree%20Identity%29.md)
- [Definition 63 (Degeneracy and Deletion Sequences)](../Chapter%203/Definition%2063%20%28Degeneracy%20and%20Deletion%20Sequences%29.md)
- [Theorem 35 (Degeneracy Coloring Bound)](../Chapter%204/Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 138 (155)). Source corollary 5.14.

![Original textbook passage, printed page 138](../_attachments/bickle-source-5-14-p155.png)

#mathematics #graph-theory #corollary
