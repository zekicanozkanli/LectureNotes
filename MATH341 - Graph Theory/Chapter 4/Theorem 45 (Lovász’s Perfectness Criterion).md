
> [!thm] [Theorem 45 (Lovász’s Perfectness Criterion)](Theorem%2045%20%28Lov%C3%A1sz%E2%80%99s%20Perfectness%20Criterion%29.md): A graph $G$ is perfect if and only if every induced subgraph $H$ satisfies $\alpha(H)\omega(H)\geq n(H)$.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) Perfectness and the independence lower bound give $\alpha(H)\omega(H)=\alpha(H)\chi(H)\geq n(H)$. ($\Leftarrow$) Use the contrapositive. Choose a minimally imperfect induced subgraph $H$ and put $\alpha=\alpha(H)$, $\omega=\omega(H)$, $n=n(H)$. Take a maximum independent set $A_{0}$. For each $s\in A_{0}$ choose an $\omega$-coloring of $H-s$, giving $\alpha\omega$ additional independent sets $A_{1},\ldots,A_{\alpha\omega}$. For every $i$, choose an $\omega$-clique $B_{i}$ in $H-A_{i}$. Every maximum clique meets all but one of the listed independent sets. The independent-set versus vertex incidence matrix $A$ and clique versus vertex incidence matrix $B$ therefore satisfy $AB^{T}=J-I$. This square matrix of size $\alpha\omega+1$ is nonsingular, so its rank is at most the number $n$ of columns of $A$. Hence $n\geq\alpha\omega+1$, contrary to the stated inequality. $\blacksquare$

###### Dependencies.
- [Definition 80 (Perfect and Hereditary Graphs)](Definition%2080%20%28Perfect%20and%20Hereditary%20Graphs%29.md)
- [Proposition 20 (Independence Lower Bound)](Proposition%2020%20%28Independence%20Lower%20Bound%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 118 (135)). Source theorem 4.39.

![Original textbook passage, printed page 118](../_attachments/bickle-source-4-39-p135.png)

#mathematics #graph-theory #theorem
