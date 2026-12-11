
> [!prop] [Proposition 20 (Independence Lower Bound)](Proposition%2020%20%28Independence%20Lower%20Bound%29.md): For a graph $G$ of order $n$, $\chi(G)\geq n/\alpha(G)$.

###### Examples.
> [!eg] Ex. 1: The Moser spindle has $\omega=3$, $\alpha=2$, and $\chi=4$. The Petersen graph has $\omega=2$, $\alpha=4$, and $\chi=3$. Nonempty bipartite graphs have chromatic number $2$. Thus nontrivial trees and even cycles need two colors, whereas odd cycles need three.

###### Proof.
> [!pf] *Proof.* Let $k=\chi(G)$ and let $V_{1},\ldots,V_{k}$ be its color classes in a minimum coloring. Each has size at most $\alpha(G)$, so $n=\sum_{i=1}^{k}|V_{i}|\leq k\alpha(G)$. $\blacksquare$

###### Dependencies.
- [Definition 72 (Chromatic Number and Color Classes)](Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)
- [Definition 74 (Independence Number)](Definition%2074%20%28Independence%20Number%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 104 (121), 105 (122), 106 (123)). Source proposition 4.7.

![Original textbook passage, printed page 104](../_attachments/bickle-source-4-7-p121.png)

![Original textbook passage, printed page 105](../_attachments/bickle-source-4-7-p122.png)

![Original textbook passage, printed page 106](../_attachments/bickle-source-4-7-p123.png)

#mathematics #graph-theory #proposition
