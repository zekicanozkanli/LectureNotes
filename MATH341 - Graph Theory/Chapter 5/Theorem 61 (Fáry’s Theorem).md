
> [!thm] [Theorem 61 (Fáry’s Theorem)](Theorem%2061%20%28F%C3%A1ry%E2%80%99s%20Theorem%29.md): Every planar graph has a plane drawing with straight-line edges.

###### Proof.
> [!pf] *Proof.* Extend $G$ to a maximal planar graph $H$ and induct on its order. The result is immediate for order at most $4$. A larger $H$ has an interior vertex $v$ of degree at most $5$, since it has at least four such vertices and only three exterior vertices. Delete $v$ and triangulate the resulting hole. By induction the smaller maximal planar graph has a straight-line drawing. Remove the temporary diagonals, leaving a polygon with at most five sides. Source [Lemma 5.41](Lemma%2018%20%28Visibility%20in%20Small%20Polygons%29.md) supplies an interior point visible from all its boundary vertices. Place $v$ there and restore its incident edges by straight segments. Finally remove edges not belonging to $G$. $\blacksquare$

###### Dependencies.
- [Corollary T51.03 (Degeneracy of Planar Graphs)](Corollary%20T51.03%20%28Degeneracy%20of%20Planar%20Graphs%29.md)
- [Lemma 18 (Visibility in Small Polygons)](Lemma%2018%20%28Visibility%20in%20Small%20Polygons%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 150 (167)). Source theorem 5.42.

![Original textbook passage, printed page 150](../_attachments/bickle-source-5-42-p167.png)

#mathematics #graph-theory #theorem
