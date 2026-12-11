
> [!thm] [Theorem 35 (Degeneracy Coloring Bound)](Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md): For every graph $G$, $\chi(G)\leq 1+D(G)$.

> [!rem] Greedy Coloring, [source Algorithm 4.8](Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md), colors vertices in a specified order, assigning each the smallest color absent from its already colored neighbors. The result is proper, but its number of colors depends on the order. Since $D(G)\leq\Delta(G)$, this also gives $\chi(G)\leq1+\Delta(G)$. The degeneracy bound is exact for nontrivial trees, while the maximum-degree bound can be arbitrarily large. The bound can still be weak for $K_{r,r}$. The quantity $1+D(G)$ is also called the coloring number or Szekeres–Wilf number.

###### Motivation.
A useful coloring order is a construction sequence, obtained by reversing a deletion sequence.

###### Examples.
> [!eg] Ex. 1: For the six-vertex example, the indicated order yields three colors although two suffice. The nine-vertex construction-sequence example produces an optimal three-coloring, improving the four-color bound.

> [!eg] Ex. 2: Suggested exercise. Final result {unresolved}. See [Exercise 58 (An Optimal Greedy Order)](Exercises/Exercise%2058%20%28An%20Optimal%20Greedy%20Order%29.md).

###### Proof.
> [!pf] *Proof.* Greedily color a construction sequence of $G$. Each vertex has at most $D(G)$ previously colored neighbors, so at most $D(G)$ colors are forbidden. Consequently $1+D(G)$ colors suffice. $\blacksquare$

###### Dependencies.
- [Definition 63 (Degeneracy and Deletion Sequences)](../Chapter%203/Definition%2063%20%28Degeneracy%20and%20Deletion%20Sequences%29.md)
- [Corollary T26.01 (Degeneracy Equals Maximum Core Number)](../Chapter%203/Corollary%20T26.01%20%28Degeneracy%20Equals%20Maximum%20Core%20Number%29.md)
- [Theorem 35 (Degeneracy Coloring Bound)](Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 106 (123), 107 (124)). Source theorem 4.9. Includes Algorithm 4.8.

![Original textbook passage, printed page 106](../_attachments/bickle-source-4-9-p123.png)

![Original textbook passage, printed page 107](../_attachments/bickle-source-4-9-p124.png)

#mathematics #graph-theory #theorem
