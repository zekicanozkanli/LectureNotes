
> [!prop] [Proposition 24 (Coloring Interval Graphs)](Proposition%2024%20%28Coloring%20Interval%20Graphs%29.md): If $G$ is an interval graph, then $\chi(G)=\omega(G)$.

###### Proof.
> [!pf] *Proof.* Order the intervals by left endpoint and greedily assign colors. A new color is required only when intervals using all existing colors contain the new left endpoint. Those intervals together with the new interval form a clique. Thus at most $\omega(G)$ colors are used, and the clique lower bound gives equality. $\blacksquare$

###### Dependencies.
- [Definition 79 (Interval Graphs)](Definition%2079%20%28Interval%20Graphs%29.md)
- [Corollary P19.01 (Clique Lower Bound)](Corollary%20P19.01%20%28Clique%20Lower%20Bound%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 115 (132)). Source proposition 4.29.

![Original textbook passage, printed page 115](../_attachments/bickle-source-4-29-p132.png)

#mathematics #graph-theory #proposition
