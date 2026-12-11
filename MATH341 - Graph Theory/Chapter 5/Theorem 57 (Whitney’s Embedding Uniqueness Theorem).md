
> [!thm] [Theorem 57 (Whitney’s Embedding Uniqueness Theorem)](Theorem%2057%20%28Whitney%E2%80%99s%20Embedding%20Uniqueness%20Theorem%29.md): A $3$-connected planar graph has an essentially unique embedding on the sphere. In particular, its plane drawings have the same facial cycles.

> [!rem] A $3$-connected planar graph consequently has a unique dual up to isomorphism. The dual of a maximal planar graph of order at least $4$ is a $3$-connected cubic planar graph.

###### Proof.
> [!pf] *Proof.* The source argues contrapositively. If two drawings differ, choose a cycle facial in one but not the other. Split the remaining graph into pieces $F,H$ lying on opposite sides of that cycle. In a drawing with the cycle outside, list the attachment vertices of $F$. Attachments of $H$ lie between two consecutive such vertices, which then form a $2$-cut. This contradicts $3$-connectivity. The use of [source Lemma 5.32](Lemma%2017%20%28Region-Bounding%20Cycles%29.md) carries its stated convention issue {unresolved}. $\blacksquare$

###### Dependencies.
- [Lemma 17 (Region-Bounding Cycles)](Lemma%2017%20%28Region-Bounding%20Cycles%29.md)
- [Proposition 26 (Connectivity of Maximal Planar Graphs)](Proposition%2026%20%28Connectivity%20of%20Maximal%20Planar%20Graphs%29.md)
- [Definition 92 (Duals of Plane Drawings)](Definition%2092%20%28Duals%20of%20Plane%20Drawings%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 146 (163)). Source theorem 5.33.

![Original textbook passage, printed page 146](../_attachments/bickle-source-5-33-p163.png)

#mathematics #graph-theory #theorem
