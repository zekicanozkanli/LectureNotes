
> [!lem] [Lemma 11 (Chordal Minimal Cutsets)](Lemma%2011%20%28Chordal%20Minimal%20Cutsets%29.md): Every minimal cutset of a chordal graph induces a clique.

###### Proof.
> [!pf] *Proof.* Let $S$ be a minimal cutset separating components $X,Y$. For $u,v\in S$, take shortest $u$–$v$ paths through $X$ and $Y$. Their union is a cycle whose only possible chord is $uv$. Chordality therefore forces $uv$. Since $u,v$ were arbitrary, $S$ induces a clique. $\blacksquare$

###### Dependencies.
- [Definition 82 (Chordal Graphs and Simplicial Vertices)](Definition%2082%20%28Chordal%20Graphs%20and%20Simplicial%20Vertices%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 116 (133)). Source lemma 4.34.

![Original textbook passage, printed page 116](../_attachments/bickle-source-4-34-p133.png)

#mathematics #graph-theory #lemma
