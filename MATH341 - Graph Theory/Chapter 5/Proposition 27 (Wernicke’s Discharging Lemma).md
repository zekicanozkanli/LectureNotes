
> [!prop] [Proposition 27 (Wernicke’s Discharging Lemma)](Proposition%2027%20%28Wernicke%E2%80%99s%20Discharging%20Lemma%29.md): Every maximal planar graph with minimum degree $5$ has a degree-$5$ vertex adjacent to a degree-$5$ or degree-$6$ vertex.

###### Proof.
> [!pf] *Proof.* Give each vertex charge $6-d(v)$, whose total is $12$ by the planar degree identity. Suppose every degree-$5$ vertex has only neighbors of degree at least $7$. Move $1/5$ of its charge to each neighbor, leaving it charge zero. Around a vertex of degree greater than $6$, degree-$5$ neighbors cannot be consecutive because consecutive neighbors are adjacent in a triangulation. Thus its new charge is at most $6-d(v)+d(v)/10=6-9d(v)/10<0$. Degree-$6$ vertices receive no charge and retain zero. All charges are nonpositive, contradicting their unchanged positive total. $\blacksquare$

###### Dependencies.
- [Corollary T51.02 (Planar Degree Identity)](Corollary%20T51.02%20%28Planar%20Degree%20Identity%29.md)
- [Definition 87 (Maximal Planar Graphs and Triangulations)](Definition%2087%20%28Maximal%20Planar%20Graphs%20and%20Triangulations%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 138 (155)). Source proposition 5.15.

![Original textbook passage, printed page 138](../_attachments/bickle-source-5-15-p155.png)

#mathematics #graph-theory #proposition
