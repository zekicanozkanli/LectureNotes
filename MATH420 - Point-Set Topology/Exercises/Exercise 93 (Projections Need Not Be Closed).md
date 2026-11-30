
> [!ex] [Exercise 93 (Projections Need Not Be Closed)](Exercise%2093%20%28Projections%20Need%20Not%20Be%20Closed%29.md): Are product projections always closed functions? Consider the first projection $p_1:\mathbb{R}^2\to\mathbb{R}$ in the usual topologies.

> [!rem] **Closed-set proof technique.** To show that $K=\{x\in X\mid F(x)=c\}$ is closed, check whether $F:X\to Y$ is continuous and $\{c\}$ is closed in $Y$. Then $K=F^{-1}(\{c\})$ is closed in $X$ by [Theorem 02 (Continuity via Closed Sets)](../Theorem%2002%20%28Continuity%20via%20Closed%20Sets%29.md).

###### Proof.
> [!pf] *Proof.* Consider the graph
>
> $$
> K=\left\{\left(x,\ln\frac{x}{1-x}\right)\mid x\in(0,1)\right\}.
> $$
>
> To show that $K$ is closed in $\mathbb{R}^2$, observe that
>
> $$
> \begin{aligned}
> y=\ln\frac{x}{1-x}
> &\iff e^y=\frac{x}{1-x}\\
> &\iff x=\frac{e^y}{1+e^y}.
> \end{aligned}
> $$
>
> Define the continuous function $F:\mathbb{R}^2\to\mathbb{R}$ by $F(x,y)=x-e^y/(1+e^y)$. Since $e^y/(1+e^y)\in(0,1)$ for every $y\in\mathbb{R}$,
>
> $$
> K=\{(x,y)\in\mathbb{R}^2\mid F(x,y)=0\}=F^{-1}(\{0\}).
> $$
>
> As $\{0\}$ is closed in $\mathbb{R}$, $K$ is closed in $\mathbb{R}^2$ by [Theorem 02 (Continuity via Closed Sets)](../Theorem%2002%20%28Continuity%20via%20Closed%20Sets%29.md). However, $p_1(K)=(0,1)$ is not closed in $\mathbb{R}$. Therefore $p_1$ is not a closed function.
> **Alternative counterexample.** Let $L=\{(x,y)\in\mathbb{R}^2\mid xy=1\}$ and define $G:\mathbb{R}^2\to\mathbb{R}$ by $G(x,y)=xy$. Since $G$ is continuous and $L=G^{-1}(\{1\})$, where $\{1\}$ is closed in $\mathbb{R}$, $L$ is closed in $\mathbb{R}^2$. But $p_1(L)=\mathbb{R}\setminus\{0\}$ is not closed in $\mathbb{R}$. Hence $p_1$ is not a closed function.$\blacksquare$
> ![Supplied lecture diagram](../_attachments/figures/W8L3-03.png)



###### Dependencies.
- [Definition 01 (Topological Space)](../Definition%2001%20%28Topological%20Space%29.md)
- [Definition 02 (Closed Sets)](../Definition%2002%20%28Closed%20Sets%29.md)
- [Definition 05 (Continuous Functions)](../Definition%2005%20%28Continuous%20Functions%29.md)
- [Definition 06 (Open And Closed Functions)](../Definition%2006%20%28Open%20And%20Closed%20Functions%29.md)
- [Theorem 02 (Continuity via Closed Sets)](../Theorem%2002%20%28Continuity%20via%20Closed%20Sets%29.md)
- [Theorem 33 (Product Topology)](../Theorem%2033%20%28Product%20Topology%29.md)
- [Theorem 36 (Product Projections and Initial Topology)](../Theorem%2036%20%28Product%20Projections%20and%20Initial%20Topology%29.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 8-Lecture 3.pdf](../_attachments/420-Week%208-Lecture%203.pdf) (pp. 200 (2), 201 (3), 202 (4)).

#mathematics #point-set-topology #exercise
