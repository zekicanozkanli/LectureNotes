
> [!ex] [Exercise 90 (Metrizability of Metric Products)](Exercise%2090%20%28Metrizability%20of%20Metric%20Products%29.md): Let $(X,d)$ and $(X',d')$ be metric spaces. Show that the product of their induced topological spaces is metrizable.

> [!rem] The source supplies the metrics and asserts their equivalence and induced topology; the metric-axiom and topology verifications are not supplied.

###### Proof.
> [!pf] *Proof.* We shall construct a metric $\rho$ on $X\times X'$ such that $\mathcal{T}_\rho=\mathcal{T}_d\times\mathcal{T}_{d'}$. Define
>
> $$
> \rho((x,x'),(y,y'))=\max\{d(x,y),d'(x',y')\}.
> $$
>
> (i) Show that $\rho$ is a metric. Non-negativity, positive definiteness and symmetry follow immediately from the corresponding properties of $d$ and $d'$. For the triangle inequality,
>
> $$
> \begin{aligned}
> \rho((x,x'),(z,z'))
> &=\max\{d(x,z),d'(x',z')\}\\
> &\leq\max\{d(x,y)+d(y,z),d'(x',y')+d'(y',z')\}\\
> &\leq\max\{d(x,y),d'(x',y')\}+\max\{d(y,z),d'(y',z')\}\\
> &=\rho((x,x'),(y,y'))+\rho((y,y'),(z,z')).
> \end{aligned}
> $$
>
> Hence $\rho$ is a metric on $X\times X'$.
>
> (ii) Show that $\mathcal{T}_\rho=\mathcal{T}_d\times\mathcal{T}_{d'}$. Observe that for every $\varepsilon>0$,
>
> $$
> \begin{aligned}
> B_\rho((x,x'),\varepsilon)
> &=\{(y,y')\in X\times X'\mid\rho((x,x'),(y,y'))<\varepsilon\}\\
> &=\{(y,y')\in X\times X'\mid d(x,y)<\varepsilon,\ d'(x',y')<\varepsilon\}\\
> &=B_d(x,\varepsilon)\times B_{d'}(x',\varepsilon).
> \end{aligned}
> $$
>
> ($\subseteq$) By [Theorem 20 (Open Balls Form a Basis)](../Theorem%2020%20%28Open%20Balls%20Form%20a%20Basis%29.md), open balls form a basis for $\mathcal{T}_\rho$. Since every $\rho$-ball is a product of two open sets, it belongs to the product topology by [Theorem 33 (Product Topology)](../Theorem%2033%20%28Product%20Topology%29.md). Therefore $\mathcal{T}_\rho\subseteq\mathcal{T}_d\times\mathcal{T}_{d'}$.
>
> ($\supseteq$) Let $U\times V$ be a basic open set of the product topology and $(x,x')\in U\times V$. Since $U\in\mathcal{T}_d$ and $V\in\mathcal{T}_{d'}$, there exist $\varepsilon_1,\varepsilon_2>0$ such that
>
> $$
> B_d(x,\varepsilon_1)\subseteq U,\qquad B_{d'}(x',\varepsilon_2)\subseteq V.
> $$
>
> Choose $\varepsilon=\min\{\varepsilon_1,\varepsilon_2\}$. Then
>
> $$
> B_\rho((x,x'),\varepsilon)=B_d(x,\varepsilon)\times B_{d'}(x',\varepsilon)\subseteq U\times V.
> $$
>
> Thus $U\times V\in\mathcal{T}_\rho$. Since the basic open sets generate the product topology, $\mathcal{T}_d\times\mathcal{T}_{d'}\subseteq\mathcal{T}_\rho$. Consequently, $\mathcal{T}_\rho=\mathcal{T}_d\times\mathcal{T}_{d'}$. Hence the product space is metrizable.$\blacksquare$

###### Dependencies.
- [Definition 12 (Basis For A Topology)](../Definition%2012%20%28Basis%20For%20A%20Topology%29.md)
- [Definition 25 (Open Ball)](../Definition%2025%20%28Open%20Ball%29.md)
- [Proposition 06 (Local Characterization Of A Basis)](../Proposition%2006%20%28Local%20Characterization%20Of%20A%20Basis%29.md)
- [Definition 01 (Topological Space)](../Definition%2001%20%28Topological%20Space%29.md)
- [Definition 24 (Metric Space)](../Definition%2024%20%28Metric%20Space%29.md)
- [Theorem 19 (Topology Induced by a Metric)](../Theorem%2019%20%28Topology%20Induced%20by%20a%20Metric%29.md)
- [Definition 26 (Metrizability and Equivalent Metrics)](../Definition%2026%20%28Metrizability%20and%20Equivalent%20Metrics%29.md)
- [Theorem 20 (Open Balls Form a Basis)](../Theorem%2020%20%28Open%20Balls%20Form%20a%20Basis%29.md)
- [Theorem 33 (Product Topology)](../Theorem%2033%20%28Product%20Topology%29.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 8-Lecture 1.pdf](../_attachments/420-Week%208-Lecture%201.pdf) (pp. 187 (7), 188 (8), 189 (9)).

#mathematics #point-set-topology #exercise
