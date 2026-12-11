
> [!thm] [Theorem 52 (Kuratowski’s Theorem)](Theorem%2052%20%28Kuratowski%E2%80%99s%20Theorem%29.md): A graph is planar if and only if it contains no subdivision of $K_{5}$ or $K_{3,3}$.

> [!rem] The final case analysis depends on the four source drawings, retained with this note.

###### Examples.
> [!eg] Ex. 1: The Petersen graph contains a subdivision of $K_{3,3}$ and is nonplanar. It contains no subdivision of $K_{5}$ because its maximum degree is $3$.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) Apply [source Lemma 5.17](Lemma%2013%20%28Forbidden%20Planar%20Subdivisions%29.md). ($\Leftarrow$) Let $G$ be a minimum-size counterexample. By [source Lemma 5.19](Lemma%2015%20%28Connectivity%20of%20a%20Minimal%20Obstruction%29.md) it is $3$-connected. Delete $e=uv$, obtaining a planar $2$-connected graph $H$. Choose a cycle through $u,v$ whose interior contains as many regions as possible. In the exterior there must be a path joining the two open $u$–$v$ arcs of the cycle. Otherwise the deleted edge could be inserted. Its exterior component cannot be moved inside. The four configurations in the source diagram exhaust the possible interior obstructions. Three give a subdivision of $K_{3,3}$ and the fourth gives a subdivision of $K_{5}$ after restoring $uv$. Each contradicts the choice of $G$. $\blacksquare$

###### Dependencies.
- [Lemma 13 (Forbidden Planar Subdivisions)](Lemma%2013%20%28Forbidden%20Planar%20Subdivisions%29.md)
- [Lemma 15 (Connectivity of a Minimal Obstruction)](Lemma%2015%20%28Connectivity%20of%20a%20Minimal%20Obstruction%29.md)
- [Theorem 18 (Dirac’s Cycle Theorem)](../Chapter%202/Theorem%2018%20%28Dirac%E2%80%99s%20Cycle%20Theorem%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 139 (156), 140 (157), 141 (158)). Source theorem 5.20.

![Original textbook passage, printed page 139](../_attachments/bickle-source-5-20-p156.png)

![Original textbook passage, printed page 140](../_attachments/bickle-source-5-20-p157.png)

![Original textbook passage, printed page 141](../_attachments/bickle-source-5-20-p158.png)

#mathematics #graph-theory #theorem
