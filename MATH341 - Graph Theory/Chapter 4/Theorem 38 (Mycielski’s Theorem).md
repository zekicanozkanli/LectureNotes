
> [!thm] [Theorem 38 (Mycielski’s Theorem)](Theorem%2038%20%28Mycielski%E2%80%99s%20Theorem%29.md): If $\chi(G)=k$, then $\chi(M(G))=k+1$. If $G$ is triangle-free, then so is $M(G)$.

> [!rem] Repeated Mycielski constructions produce triangle-free graphs with arbitrarily large chromatic number.

###### Proof.
> [!pf] *Proof.* A triangle involving $u_{i}$ would give a triangle through $v_{i}$ in $G$, and no triangle contains $w$, whose neighbors are independent. For the upper bound, give $u_{i}$ the color of $v_{i}$ and give $w$ one new color. Conversely, suppose $M(G)$ has a $k$-coloring with $w$ colored $k$. No $u_{i}$ has color $k$. Recolor each original vertex of color $k$ with the color of its corresponding $u_{i}$. These vertices were independent, and each $u_{i}$ has the original neighbors of $v_{i}$, so this produces a proper $(k-1)$-coloring of $G$, a contradiction. $\blacksquare$

###### Dependencies.
- [Definition 75 (Mycielskians)](Definition%2075%20%28Mycielskians%29.md)
- [Definition 72 (Chromatic Number and Color Classes)](Definition%2072%20%28Chromatic%20Number%20and%20Color%20Classes%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 110 (127), 111 (128)). Source theorem 4.18.

![Original textbook passage, printed page 110](../_attachments/bickle-source-4-18-p127.png)

![Original textbook passage, printed page 111](../_attachments/bickle-source-4-18-p128.png)

#mathematics #graph-theory #theorem
