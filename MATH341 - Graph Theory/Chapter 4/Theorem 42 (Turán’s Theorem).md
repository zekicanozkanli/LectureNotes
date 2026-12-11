
> [!thm] [Theorem 42 (Turán’s Theorem)](Theorem%2042%20%28Tur%C3%A1n%E2%80%99s%20Theorem%29.md): Among $K_{k+1}$-free graphs of order $n$, $T_{n,k}$ uniquely has maximum size, up to isomorphism.

###### Proof.
> [!pf] *Proof.* Induct on $k$. The case $k=1$ is edgeless. Let $v$ have maximum degree $\Delta$, and let $G'=G[N(v)]$. This graph is $K_{k}$-free. By induction replace it, without decreasing its size, by a complete $(k-1)$-partite graph $H'$. Put $H=H'+(n-\Delta)K_{1}$. The edges of $G$ not wholly in $N(v)$ number at most $\Delta(n-\Delta)$, so $m(G)\leq m(G')+\Delta(n-\Delta)\leq m(H')+\Delta(n-\Delta)=m(H)$. Equality forces the complete multipartite structure. Apply [source Lemma 4.25](Lemma%2010%20%28Balancing%20Partite%20Sets%29.md) to balance its parts. $\blacksquare$

###### Dependencies.
- [Definition 77 (Turán Graphs)](Definition%2077%20%28Tur%C3%A1n%20Graphs%29.md)
- [Lemma 10 (Balancing Partite Sets)](Lemma%2010%20%28Balancing%20Partite%20Sets%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 113 (130), 114 (131)). Source theorem 4.26.

![Original textbook passage, printed page 113](../_attachments/bickle-source-4-26-p130.png)

![Original textbook passage, printed page 114](../_attachments/bickle-source-4-26-p131.png)

#mathematics #graph-theory #theorem
