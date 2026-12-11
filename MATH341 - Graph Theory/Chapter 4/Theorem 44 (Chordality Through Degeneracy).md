
> [!thm] [Theorem 44 (Chordality Through Degeneracy)](Theorem%2044%20%28Chordality%20Through%20Degeneracy%29.md): A graph $G$ is chordal if and only if every induced subgraph $H$ satisfies $\omega(H)=1+D(H)$.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) Induct on order and delete a simplicial vertex. Its neighbors form a clique. Adding it back either leaves the maximum clique and degeneracy unchanged or raises both by one, giving the equality. Apply this to every induced subgraph, which remains chordal. ($\Leftarrow$) If $G$ is not chordal, it has an induced cycle $C_{n}$ with $n\geq4$. For this induced subgraph, $\omega(C_{n})=2<3=1+D(C_{n})$, contradicting the hypothesis. $\blacksquare$

###### Dependencies.
- [Definition 82 (Chordal Graphs and Simplicial Vertices)](Definition%2082%20%28Chordal%20Graphs%20and%20Simplicial%20Vertices%29.md)
- [Lemma 12 (Simplicial Vertices in Chordal Graphs)](Lemma%2012%20%28Simplicial%20Vertices%20in%20Chordal%20Graphs%29.md)
- [Definition 63 (Degeneracy and Deletion Sequences)](../Chapter%203/Definition%2063%20%28Degeneracy%20and%20Deletion%20Sequences%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 117 (134)). Source theorem 4.37.

![Original textbook passage, printed page 117](../_attachments/bickle-source-4-37-p134.png)

#mathematics #graph-theory #theorem
