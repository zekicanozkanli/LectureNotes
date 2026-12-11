
> [!thm] [Theorem 37 (Brigham–Dutton Coloring Bound)](Theorem%2037%20%28Brigham%E2%80%93Dutton%20Coloring%20Bound%29.md): For a graph $G$ of order $n$, $\chi(G)\leq\frac{\omega(G)+n+1-\alpha(G)}{2}$.

> [!rem] Source [Algorithm 4.12](Theorem%2037%20%28Brigham%E2%80%93Dutton%20Coloring%20Bound%29.md) repeatedly finds a maximum independent set, gives it one color, deletes it, and repeats. Replacing maximum by maximal makes the search easier. Different choices can give different numbers of colors, and a minimum coloring need not contain a maximum independent set as a color class.

###### Proof.
> [!pf] *Proof.* Induct on $n$. The bound holds for edgeless graphs. Let $S$ be a maximum independent set and put $H=G-S$. If $H$ is complete, the source uses $\chi(G)=\omega(G)$ for this split graph and $\omega(G)\leq n+1-\alpha(G)$, giving the stated bound. Otherwise $\alpha(H)\geq2$, and induction gives $\chi(G)\leq\chi(H)+1\leq\frac{\omega(H)+n-\alpha(G)+1-\alpha(H)}{2}+1\leq\frac{\omega(G)+n+1-\alpha(G)}{2}$. $\blacksquare$

###### Dependencies.
- [Definition 73 (Clique Number)](Definition%2073%20%28Clique%20Number%29.md)
- [Definition 74 (Independence Number)](Definition%2074%20%28Independence%20Number%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 108 (125), 109 (126)). Source theorem 4.13. Includes Algorithm 4.12.

![Original textbook passage, printed page 108](../_attachments/bickle-source-4-13-p125.png)

![Original textbook passage, printed page 109](../_attachments/bickle-source-4-13-p126.png)

#mathematics #graph-theory #theorem
