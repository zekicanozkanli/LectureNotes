
> [!thm] [Theorem 36 (Brooks’ Theorem)](Theorem%2036%20%28Brooks%E2%80%99%20Theorem%29.md): For a connected graph $G$, $\chi(G)=1+\Delta(G)$ if and only if $G$ is complete or an odd cycle.

###### Proof.
> [!pf] *Proof.* ($\Leftarrow$) Complete graphs and odd cycles attain the bound. ($\Rightarrow$) Equality in the degree bound forces regularity by [source Proposition 3.31](../Chapter%203/Proposition%2018%20%28Degeneracy%20and%20Regularity%29.md) and the degeneracy bound. The cases of degree at most $2$ follow directly. Let the common degree be $r\geq3$. If there is a cut-vertex, color its blocks with at most $r$ colors and permute colors to agree at the shared vertices. Otherwise $G$ is $2$-connected. If it is noncomplete, [source Lemma 4.10](Lemma%2009%20%28Lov%C3%A1sz%E2%80%99s%20Coloring%20Order%20Lemma%29.md) supplies $v,x,y$. Choose a deletion order starting with $v$ and ending with $x,y$, so every intermediate vertex has a neighbor already deleted. Reverse it and greedily color. Give $x,y$ the same color. Every intermediate vertex has at most $r-1$ colored neighbors, and the final vertex $v$ sees at most $r-1$ colors. Thus $r$ colors suffice, contradicting equality. $\blacksquare$

###### Dependencies.
- [Proposition 18 (Degeneracy and Regularity)](../Chapter%203/Proposition%2018%20%28Degeneracy%20and%20Regularity%29.md)
- [Theorem 35 (Degeneracy Coloring Bound)](Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md)
- [Lemma 09 (Lovász’s Coloring Order Lemma)](Lemma%2009%20%28Lov%C3%A1sz%E2%80%99s%20Coloring%20Order%20Lemma%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 108 (125)). Source theorem 4.11.

![Original textbook passage, printed page 108](../_attachments/bickle-source-4-11-p125.png)

#mathematics #graph-theory #theorem
