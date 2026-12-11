
> [!thm] [Theorem 43 (Constructing Chordal Graphs)](Theorem%2043%20%28Constructing%20Chordal%20Graphs%29.md): A graph is chordal if and only if it is complete or can be formed by identifying cliques of two smaller chordal graphs.

###### Proof.
> [!pf] *Proof.* ($\Leftarrow$) Complete graphs are chordal, and gluing along cliques creates no induced chordless cycle. ($\Rightarrow$) If a chordal graph is not complete, choose a minimal cutset $S$, which is a clique. One $S$-lobe and the union of the other $S$-lobes are smaller induced chordal graphs and overlap exactly in $S$. Identifying these copies of $S$ recovers $G$. $\blacksquare$

###### Dependencies.
- [Definition 82 (Chordal Graphs and Simplicial Vertices)](Definition%2082%20%28Chordal%20Graphs%20and%20Simplicial%20Vertices%29.md)
- [Lemma 11 (Chordal Minimal Cutsets)](Lemma%2011%20%28Chordal%20Minimal%20Cutsets%29.md)
- [Definition 68 (Lobes of Vertex Cuts)](../Chapter%203/Definition%2068%20%28Lobes%20of%20Vertex%20Cuts%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 117 (134)). Source theorem 4.35.

![Original textbook passage, printed page 117](../_attachments/bickle-source-4-35-p134.png)

#mathematics #graph-theory #theorem
