
> [!thm] [Theorem 66 (Laman’s Theorem)](Theorem%2066%20%28Laman%E2%80%99s%20Theorem%29.md): A graph has a Henneberg construction if and only if it is a Laman graph.

> [!rem] The source leaves implicit the justification that some neighbor pair can be selected without violating any tight-subgraph constraint {unresolved}. In three dimensions the analogous edge counts are necessary but are not sufficient for rigidity.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) $K_{2}$ is Laman. Both operations increase order by one and size by two while preserving the sparsity inequalities. ($\Leftarrow$) Induct on order. A Laman graph has a vertex of degree at most $3$, and no vertex of degree at most $1$. Deleting a degree-$2$ vertex leaves a smaller Laman graph. If $v$ has degree $3$, delete it and add an edge between a suitable pair of its neighbors. In the remaining graph, maximal tight subgraphs on $t$ vertices have $2t-3$ edges and meet in at most one vertex. The three neighbors of $v$ cannot lie in one tight subgraph, since restoring $v$ would violate sparsity. The source chooses two neighbors in distinct tight subgraphs and adds their edge to recover a Laman graph. Induction then reverses the appropriate Henneberg operation. $\blacksquare$

###### Dependencies.
- [Definition 98 (Rigidity and Laman Graphs)](Definition%2098%20%28Rigidity%20and%20Laman%20Graphs%29.md)
- [Theorem 65 (Henneberg’s Construction Theorem)](Theorem%2065%20%28Henneberg%E2%80%99s%20Construction%20Theorem%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 153 (170), 154 (171)). Source theorem 5.50.

![Original textbook passage, printed page 153](../_attachments/bickle-source-5-50-p170.png)

![Original textbook passage, printed page 154](../_attachments/bickle-source-5-50-p171.png)

#mathematics #graph-theory #theorem
