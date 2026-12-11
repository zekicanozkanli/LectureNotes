
> [!thm] [Theorem 70 (Heawood Map Coloring Theorem)](Theorem%2070%20%28Heawood%20Map%20Coloring%20Theorem%29.md): For $\gamma>0$, the maximum chromatic number of graphs embedding in $S_{\gamma}$ is $\chi(S_{\gamma})=\left\lfloor\frac{7+\sqrt{1+48\gamma}}{2}\right\rfloor$.

> [!rem] Graphs embedding in a fixed surface form a minor-closed class, so they have finitely many forbidden minors. The source discusses the much larger obstruction sets for the torus and the difficulty of determining genus.

###### Proof.
> [!pf] *Proof.* Let $n=\lfloor(7+\sqrt{1+48\gamma})/2\rfloor$. The inequality defining $n$ implies $\gamma\geq(n-3)(n-4)/12$, hence $\gamma\geq\lceil(n-3)(n-4)/12\rceil=\gamma(K_{n})$. Thus $K_{n}$ embeds in $S_{\gamma}$ and requires $n$ colors. Heawood’s upper bound gives equality. $\blacksquare$

###### Dependencies.
- [Theorem 68 (Ringel–Youngs Theorem)](Theorem%2068%20%28Ringel%E2%80%93Youngs%20Theorem%29.md)
- [Theorem 69 (Heawood’s Coloring Bound)](Theorem%2069%20%28Heawood%E2%80%99s%20Coloring%20Bound%29.md)
- [Theorem 56 (Graph Minor Theorem)](Theorem%2056%20%28Graph%20Minor%20Theorem%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 157 (174)). Source theorem 5.58.

![Original textbook passage, printed page 157](../_attachments/bickle-source-5-58-p174.png)

#mathematics #graph-theory #theorem
