
> [!thm] [Theorem 50 (Euler’s Polyhedron Formula)](Theorem%2050%20%28Euler%E2%80%99s%20Polyhedron%20Formula%29.md): For a connected planar graph with order $n$, size $m$, and $r$ regions, $n-m+r=2$.

> [!rem] The number of regions is independent of the plane drawing, although their lengths may vary.

###### Examples.
> [!eg] Ex. 1: The illustrated isomorphic plane graphs have region lengths $3,3,4,6$ and $3,3,5,5$.

> [!eg] Ex. 2: Suggested exercise. Final result {unresolved}. See [Exercise 65 (Euler’s Formula for Disconnected Graphs)](Exercises/Exercise%2065%20%28Euler%E2%80%99s%20Formula%20for%20Disconnected%20Graphs%29.md).

> [!eg] Ex. 3: Suggested exercise. Final result {unresolved}. See [Exercise 66 (Planar Size From Girth)](Exercises/Exercise%2066%20%28Planar%20Size%20From%20Girth%29.md).

###### Proof.
> [!pf] *Proof.* Induct on the size. A tree has $m=n-1$ and one region, giving the formula. Otherwise delete an edge on a cycle. The graph remains connected, and two incident regions merge, decreasing both $m$ and $r$ by one. By induction, $n-(m-1)+(r-1)=2$, which is the desired identity. $\blacksquare$

###### Dependencies.
- [Definition 86 (Plane Drawings and Regions)](Definition%2086%20%28Plane%20Drawings%20and%20Regions%29.md)
- [Corollary T05.01 (Size of a Forest)](../Chapter%202/Corollary%20T05.01%20%28Size%20of%20a%20Forest%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 136 (153)). Source theorem 5.8.

![Original textbook passage, printed page 136](../_attachments/bickle-source-5-8-p153.png)

#mathematics #graph-theory #theorem
