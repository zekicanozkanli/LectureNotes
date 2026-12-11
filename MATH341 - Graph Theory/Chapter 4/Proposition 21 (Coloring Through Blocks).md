
> [!prop] [Proposition 21 (Coloring Through Blocks)](Proposition%2021%20%28Coloring%20Through%20Blocks%29.md): If the blocks of $G$ are $B_{i}$, then $\chi(G)=\max_{i}\chi(B_{i})$.

> [!rem] For a disjoint union, $\chi(G\cup H)=\max\{\chi(G),\chi(H)\}$. More generally, a graph’s chromatic number is the maximum over its components.

###### Examples.
> [!eg] Ex. 1: Suggested exercise. Final result {unresolved}. See [Exercise 60 (Clique Number Through Blocks)](Exercises/Exercise%2060%20%28Clique%20Number%20Through%20Blocks%29.md).

###### Proof.
> [!pf] *Proof.* Each block is a subgraph, giving the lower bound. For the upper bound, attach one block at a time and permute the colors in each new block to agree at the cut-vertex it shares with the previously assembled graph. This uses at most the maximum block chromatic number. $\blacksquare$

###### Dependencies.
- [Proposition 19 (Coloring Subgraphs)](Proposition%2019%20%28Coloring%20Subgraphs%29.md)
- [Definition 41 (Cut-Vertices Bridges and Blocks)](../Chapter%202/Definition%2041%20%28Cut-Vertices%20Bridges%20and%20Blocks%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 109 (126)). Source proposition 4.14.

![Original textbook passage, printed page 109](../_attachments/bickle-source-4-14-p126.png)

#mathematics #graph-theory #proposition
