
> [!thm] [Theorem 60 (Art Gallery Theorem)](Theorem%2060%20%28Art%20Gallery%20Theorem%29.md): An art gallery shaped as a simple $n$-sided polygon can be guarded by at most $\lfloor n/3\rfloor$ guards placed at its vertices, so that every interior point is visible to a guard.

###### Proof.
> [!pf] *Proof.* Triangulate the polygon. Its graph is maximal outerplanar and has a proper $3$-coloring. Every triangle has all three colors on its corners, so any one color class sees every triangle. Choose the smallest class, whose size is at most $\lfloor n/3\rfloor$. $\blacksquare$

###### Dependencies.
- [Theorem 59 (Degeneracy of Outerplanar Graphs)](Theorem%2059%20%28Degeneracy%20of%20Outerplanar%20Graphs%29.md)
- [Theorem 35 (Degeneracy Coloring Bound)](../Chapter%204/Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 149 (166), 150 (167)). Source theorem 5.40.

![Original textbook passage, printed page 149](../_attachments/bickle-source-5-40-p166.png)

![Original textbook passage, printed page 150](../_attachments/bickle-source-5-40-p167.png)

#mathematics #graph-theory #theorem
