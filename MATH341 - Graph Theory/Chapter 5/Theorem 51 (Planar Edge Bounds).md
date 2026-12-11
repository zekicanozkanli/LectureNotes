
> [!thm] [Theorem 51 (Planar Edge Bounds)](Theorem%2051%20%28Planar%20Edge%20Bounds%29.md): A planar graph of order $n\geq3$ satisfies $m\leq3n-6$. If it is triangle-free, $m\leq2n-4$.

> [!rem] The face-length argument requires treating forests and disconnected graphs separately; this reduction is left implicit in the textbook {unresolved}.

###### Examples.
> [!eg] Ex. 1: $K_{5}$ has $10>3\cdot5-6=9$ edges, so it is nonplanar. The triangle-free graph $K_{3,3}$ has $9>2\cdot6-4=8$ edges, so it is nonplanar.

###### Proof.
> [!pf] *Proof.* In the source’s connected cyclic setting, sum boundary lengths to obtain $3r\leq2m$. With Euler’s formula, $6=3n-3m+3r\leq3n-m$, giving $m\leq3n-6$. In the triangle-free case use $4r\leq2m$ to obtain $m\leq2n-4$. The source passage gives the face-counting argument. $\blacksquare$

###### Dependencies.
- [Theorem 50 (Euler’s Polyhedron Formula)](Theorem%2050%20%28Euler%E2%80%99s%20Polyhedron%20Formula%29.md)
- [Definition 86 (Plane Drawings and Regions)](Definition%2086%20%28Plane%20Drawings%20and%20Regions%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 136 (153)). Source theorem 5.9.

![Original textbook passage, printed page 136](../_attachments/bickle-source-5-9-p153.png)

#mathematics #graph-theory #theorem
