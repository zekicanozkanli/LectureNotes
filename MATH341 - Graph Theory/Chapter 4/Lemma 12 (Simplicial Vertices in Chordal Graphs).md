
> [!lem] [Lemma 12 (Simplicial Vertices in Chordal Graphs)](Lemma%2012%20%28Simplicial%20Vertices%20in%20Chordal%20Graphs%29.md): Every chordal graph is complete or has at least two nonadjacent simplicial vertices.

> [!rem] Successively deleting simplicial vertices gives a perfect elimination order. Reversing the deletions constructs the graph by adding simplicial vertices.

###### Proof.
> [!pf] *Proof.* Induct on the order. Split a noncomplete chordal graph into smaller chordal graphs $G_{1},G_{2}$ sharing a clique cutset $S$. By induction, each side is complete or has two nonadjacent simplicial vertices. A complete side has a simplicial vertex outside $S$, while the two nonadjacent vertices of a noncomplete side cannot both lie in $S$. Thus each side has a simplicial vertex outside $S$. Such vertices remain simplicial in $G$ and are nonadjacent to each other. $\blacksquare$

###### Dependencies.
- [Theorem 43 (Constructing Chordal Graphs)](Theorem%2043%20%28Constructing%20Chordal%20Graphs%29.md)
- [Definition 82 (Chordal Graphs and Simplicial Vertices)](Definition%2082%20%28Chordal%20Graphs%20and%20Simplicial%20Vertices%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 117 (134)). Source lemma 4.36.

![Original textbook passage, printed page 117](../_attachments/bickle-source-4-36-p134.png)

#mathematics #graph-theory #lemma
