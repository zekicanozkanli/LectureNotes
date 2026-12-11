
> [!prop] [Proposition 23 (Coloring Cartesian Products)](Proposition%2023%20%28Coloring%20Cartesian%20Products%29.md): For graphs $G,H$, $\chi(G\square H)=\max\{\chi(G),\chi(H)\}$.

###### Proof.
> [!pf] *Proof.* Both factors occur as subgraphs, giving the lower bound. Let $g,h$ be minimum colorings and put $k=\max\{\chi(G),\chi(H)\}$. Use residues modulo $k$ as colors and set $f(u,v)=g(u)+h(v)\pmod{k}$. Along an edge in either coordinate, one summand changes and the other remains fixed, so adjacent vertices have distinct colors. This gives the upper bound. $\blacksquare$

###### Dependencies.
- [Proposition 19 (Coloring Subgraphs)](Proposition%2019%20%28Coloring%20Subgraphs%29.md)
- [Definition 72 (Chromatic Number and Color Classes)](Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 109 (126), 110 (127)). Source proposition 4.16.

![Original textbook passage, printed page 109](../_attachments/bickle-source-4-16-p126.png)

![Original textbook passage, printed page 110](../_attachments/bickle-source-4-16-p127.png)

#mathematics #graph-theory #proposition
