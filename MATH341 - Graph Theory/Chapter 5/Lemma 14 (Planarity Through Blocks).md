
> [!lem] [Lemma 14 (Planarity Through Blocks)](Lemma%2014%20%28Planarity%20Through%20Blocks%29.md): A graph is planar if and only if each block is planar.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) Every subgraph of a planar graph is planar. ($\Leftarrow$) Begin with a plane drawing of one block. Attach a block sharing a cut-vertex $v$ inside a region incident with $v$, choosing $v$ on the new block’s exterior boundary. Repeating this operation, and placing distinct components separately, constructs a plane drawing. $\blacksquare$

###### Dependencies.
- [Definition 86 (Plane Drawings and Regions)](Definition%2086%20%28Plane%20Drawings%20and%20Regions%29.md)
- [Definition 41 (Cut-Vertices Bridges and Blocks)](../Chapter%202/Definition%2041%20%28Cut-Vertices%20Bridges%20and%20Blocks%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 139 (156)). Source lemma 5.18.

![Original textbook passage, printed page 139](../_attachments/bickle-source-5-18-p156.png)

#mathematics #graph-theory #lemma
