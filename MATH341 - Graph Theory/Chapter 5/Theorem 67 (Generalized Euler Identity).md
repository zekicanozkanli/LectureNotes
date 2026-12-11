
> [!thm] [Theorem 67 (Generalized Euler Identity)](Theorem%2067%20%28Generalized%20Euler%20Identity%29.md): For a connected multigraph with a $2$-cell embedding in the orientable surface of genus $\gamma$, with $r$ regions, $n-m+r=2-2\gamma$.

> [!rem] The textbook’s statement omits “$2$-cell”; its proof explicitly assumes a $2$-cell embedding.

###### Examples.
> [!eg] Ex. 1: Suggested exercise. Final result {unresolved}. See [Exercise 74 (Genus Bound for Triangle-Free Graphs)](Exercises/Exercise%2074%20%28Genus%20Bound%20for%20Triangle-Free%20Graphs%29.md).

###### Proof.
> [!pf] *Proof.* Induct on $\gamma$, using Euler’s planar identity as the base case. Cut a handle and cap the two boundary circles. If $l$ edges cross the cut, add vertices at their cut ends and a boundary cycle on each cap. Relative to the original embedding, this increases order by $2l$, size by $2l$, and the number of faces by $2$, while reducing genus by one. Apply induction to obtain $(n+2l)-(m+2l)+(r+2)=2-2(\gamma-1)$, hence the desired identity. $\blacksquare$

###### Dependencies.
- [Theorem 50 (Euler’s Polyhedron Formula)](Theorem%2050%20%28Euler%E2%80%99s%20Polyhedron%20Formula%29.md)
- [Definition 100 (Genus and Cellular Embeddings)](Definition%20100%20%28Genus%20and%20Cellular%20Embeddings%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 155 (172), 156 (173)). Source theorem 5.53.

![Original textbook passage, printed page 155](../_attachments/bickle-source-5-53-p172.png)

![Original textbook passage, printed page 156](../_attachments/bickle-source-5-53-p173.png)

#mathematics #graph-theory #theorem
