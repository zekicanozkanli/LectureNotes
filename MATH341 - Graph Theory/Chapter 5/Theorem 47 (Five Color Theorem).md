
> [!thm] [Theorem 47 (Five Color Theorem)](Theorem%2047%20%28Five%20Color%20Theorem%29.md): Every planar graph is $5$-colorable.

> [!rem] A path alternating between two colors is a Kempe chain. Kempe’s attempted four-color proof used two recolorings whose interactions need not preserve properness. The source drawings show how intertwined chains cause this failure.

###### Proof.
> [!pf] *Proof.* Use a construction sequence, since planar graphs are $5$-degenerate. Only a vertex $v$ with five already colored neighbors using five distinct colors needs attention. List these neighbors $u_{1},\ldots,u_{5}$ in their cyclic order, with colors $1,\ldots,5$. In $G-v$, let $G_{ij}$ be induced by colors $i,j$. There cannot simultaneously be a $u_{1}$–$u_{3}$ path in $G_{13}$ and a $u_{2}$–$u_{5}$ path in $G_{25}$, since these disjoint color sets would give crossing paths. For one of these pairs, the endpoints lie in distinct components. Interchange its two colors in the component of one endpoint, freeing a color for $v$. Repeating the extension yields a $5$-coloring. $\blacksquare$

###### Dependencies.
- [Theorem 35 (Degeneracy Coloring Bound)](../Chapter%204/Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md)
- [Corollary T51.03 (Degeneracy of Planar Graphs)](Corollary%20T51.03%20%28Degeneracy%20of%20Planar%20Graphs%29.md)
- [Theorem 49 (Jordan Curve Theorem)](Theorem%2049%20%28Jordan%20Curve%20Theorem%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 132 (149), 133 (150)). Source theorem 5.3.

![Original textbook passage, printed page 132](../_attachments/bickle-source-5-3-p149.png)

![Original textbook passage, printed page 133](../_attachments/bickle-source-5-3-p150.png)

#mathematics #graph-theory #theorem
