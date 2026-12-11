
> [!thm] [Theorem 69 (Heawood’s Coloring Bound)](Theorem%2069%20%28Heawood%E2%80%99s%20Coloring%20Bound%29.md): If $G$ embeds in the orientable surface $S_{\gamma}$ with $\gamma>0$, then $\chi(G)\leq\left\lfloor\frac{7+\sqrt{1+48\gamma}}{2}\right\rfloor$.

> [!rem] The proof uses $\gamma>0$. Its final comparison does not apply to genus zero.

###### Proof.
> [!pf] *Proof.* Put $h=(7+\sqrt{1+48\gamma})/2$, so $h=7+12(\gamma-1)/h$. Let $H$ be a maximum core of $G$, of order $n$. If $n\leq h$, its coloring extends to $G$ using at most $n$ colors. If $n>h$, the degeneracy bound and [source Lemma 5.56](Lemma%2019%20%28Genus%20Bound%20for%20Monocore%20Graphs%29.md) give $\chi(G)\leq1+D(H)\leq7+12(\gamma-1)/n\leq7+12(\gamma-1)/h=h$. Since the chromatic number is an integer, take the floor. $\blacksquare$

###### Dependencies.
- [Lemma 19 (Genus Bound for Monocore Graphs)](Lemma%2019%20%28Genus%20Bound%20for%20Monocore%20Graphs%29.md)
- [Theorem 35 (Degeneracy Coloring Bound)](../Chapter%204/Theorem%2035%20%28Degeneracy%20Coloring%20Bound%29.md)
- [Definition 62 (Cores and Core Numbers)](../Chapter%203/Definition%2062%20%28Cores%20and%20Core%20Numbers%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 157 (174)). Source theorem 5.57.

![Original textbook passage, printed page 157](../_attachments/bickle-source-5-57-p174.png)

#mathematics #graph-theory #theorem
