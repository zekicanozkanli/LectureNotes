
> [!lem] [Lemma 19 (Genus Bound for Monocore Graphs)](Lemma%2019%20%28Genus%20Bound%20for%20Monocore%20Graphs%29.md): For a monocore graph $G$ of order $n\geq3$ and genus $\gamma$, $D(G)\leq6+\frac{12(\gamma-1)}{n}$.

> [!rem] The condition $n\geq3$ is inherited from the edge bound used in the proof and is implicit in the source. This gives degeneracy at most $5$ for planar monocore graphs and at most $6$ for toroidal monocore graphs.

###### Proof.
> [!pf] *Proof.* Since $G$ is monocore, $D(G)=\delta(G)$, which is at most the average degree $2m/n$. The genus edge bound yields $2m/n\leq6(n-2+2\gamma)/n=6+12(\gamma-1)/n$. $\blacksquare$

###### Dependencies.
- [Definition 64 (Monocore Graphs)](../Chapter%203/Definition%2064%20%28Monocore%20Graphs%29.md)
- [Corollary T67.01 (Size and Genus Bounds)](Corollary%20T67.01%20%28Size%20and%20Genus%20Bounds%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 156 (173)). Source lemma 5.56.

![Original textbook passage, printed page 156](../_attachments/bickle-source-5-56-p173.png)

#mathematics #graph-theory #lemma
