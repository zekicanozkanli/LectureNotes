
> [!thm] [Theorem 57 (First Countability of Metric Spaces)](Theorem%2057%20%28First%20Countability%20of%20Metric%20Spaces%29.md): If $(X,d)$ is a metric space, then $(X,\mathcal{T}_d)$ is first countable.

###### Proof.
> [!pf] *Proof.* Let $x\in X$. Recall that $\mathcal{B}=\{B_d(z,\varepsilon)\mid z\in X,\ \varepsilon>0\}$ is a basis for $\mathcal{T}_d$. Let $N$ be a neighbourhood of $x$. There is an open $U$ with $x\in U\subseteq N$, and some $\varepsilon>0$ satisfies $x\in B_d(x,\varepsilon)\subseteq U\subseteq N$. Choose $n\in\mathbb{Z}^{+}$ with $1/n<\varepsilon$. Then $B_d(x,1/n)\subseteq B_d(x,\varepsilon)\subseteq N$. Thus $\mathfrak{m}(x)=\{B_d(x,1/n)\mid n\in\mathbb{Z}^{+}\}$ is a countable neighbourhood base at $x$. Hence $(X,\mathcal{T}_d)$ is first countable.$\blacksquare$

###### Dependencies.
- [Definition 24 (Metric Space)](Definition%2024%20%28Metric%20Space%29.md)
- [Definition 25 (Open Ball)](Definition%2025%20%28Open%20Ball%29.md)
- [Theorem 19 (Topology Induced by a Metric)](Theorem%2019%20%28Topology%20Induced%20by%20a%20Metric%29.md)
- [Theorem 20 (Open Balls Form a Basis)](Theorem%2020%20%28Open%20Balls%20Form%20a%20Basis%29.md)
- [Definition 22 (Neighbourhoods and Neighbourhood Systems)](Definition%2022%20%28Neighbourhoods%20and%20Neighbourhood%20Systems%29.md)
- [Definition 47 (First and Second Countability)](Definition%2047%20%28First%20and%20Second%20Countability%29.md)
- Neighbourhood Bases {unresolved}
- Countable Sets {unresolved}

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 3 blackboard photograph](_attachments/420-Week%2011-Lecture%203/WhatsApp%20Image%202026-12-10%20at%2014.30.07.jpeg).

#mathematics #point-set-topology #theorem
