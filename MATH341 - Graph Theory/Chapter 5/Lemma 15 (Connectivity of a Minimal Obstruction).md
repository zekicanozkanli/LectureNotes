
> [!lem] [Lemma 15 (Connectivity of a Minimal Obstruction)](Lemma%2015%20%28Connectivity%20of%20a%20Minimal%20Obstruction%29.md): A minimum-size nonplanar graph containing no subdivision of $K_{5}$ or $K_{3,3}$ is $3$-connected.

> [!rem] The assumed graph does not exist; this lemma is part of a minimum-counterexample argument.

###### Proof.
> [!pf] *Proof.* Planarity through blocks first reduces to a $2$-connected graph. Suppose a $2$-cut $\{x,y\}$ exists, and let $G_{i}$ be its lobes. If $xy$ is present, planar drawings of all lobes can be glued along the exterior edge $xy$; otherwise a smaller nonplanar lobe already contains a forbidden subdivision. If $xy$ is absent, add it to each lobe, obtaining $H_{i}$. Not all $H_{i}$ can be planar, or their drawings could be glued. A nonplanar $H_{i}$ contains a forbidden subdivision by minimality. If that subdivision uses $xy$, replace this edge by an $x$–$y$ path through another lobe. In either case $G$ contains the forbidden subdivision, a contradiction. $\blacksquare$

###### Dependencies.
- [Lemma 14 (Planarity Through Blocks)](Lemma%2014%20%28Planarity%20Through%20Blocks%29.md)
- [Definition 68 (Lobes of Vertex Cuts)](../Chapter%203/Definition%2068%20%28Lobes%20of%20Vertex%20Cuts%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 139 (156)). Source lemma 5.19.

![Original textbook passage, printed page 139](../_attachments/bickle-source-5-19-p156.png)

#mathematics #graph-theory #lemma
