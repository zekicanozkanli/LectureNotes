
> [!ex] [Exercise 115 (Bases from Local Bases)](Exercise%20115%20%28Bases%20from%20Local%20Bases%29.md): Let $(X,\mathcal{T})$ be a topological space. If $\mathcal{B}\subseteq\mathcal{T}$ is a basis, show that $\mathfrak{m}(x)=\{M\in\mathcal{B}\mid x\in M\}$ is a neighbourhood base at every $x\in X$. Conversely, if $\mathcal{B}\subseteq\mathcal{T}$ and these families are neighbourhood bases at every point, show that $\mathcal{B}$ is a basis for $\mathcal{T}$.

###### Proof.
> [!pf] *Proof.* ($\Rightarrow$) Each $M\in\mathfrak{m}(x)$ is open and contains $x$, so $\mathfrak{m}(x)\subseteq\eta(x)$. Let $N\in\eta(x)$. There is an open $U$ with $x\in U\subseteq N$. Since $\mathcal{B}$ is a basis, there is $M\in\mathcal{B}$ with $x\in M\subseteq U$. Thus $M\in\mathfrak{m}(x)$ and $M\subseteq N$, proving that $\mathfrak{m}(x)$ is a neighbourhood base. ($\Leftarrow$) Let $U\in\mathcal{T}$ and $x\in U$. Then $U\in\eta(x)$. Since $\mathfrak{m}(x)$ is a neighbourhood base, there is $M\in\mathfrak{m}(x)$ with $M\subseteq U$. By definition, $x\in M\in\mathcal{B}$. Thus every open $U$ and every $x\in U$ admit $M\in\mathcal{B}$ with $x\in M\subseteq U$. By [Proposition 06 (Local Characterization Of A Basis)](../Proposition%2006%20%28Local%20Characterization%20Of%20A%20Basis%29.md), $\mathcal{B}$ is a basis.$\blacksquare$

###### Dependencies.
- [Definition 01 (Topological Space)](../Definition%2001%20%28Topological%20Space%29.md)
- [Definition 22 (Neighbourhoods and Neighbourhood Systems)](../Definition%2022%20%28Neighbourhoods%20and%20Neighbourhood%20Systems%29.md)
- Neighbourhood Bases {unresolved}
- [Definition 12 (Basis For A Topology)](../Definition%2012%20%28Basis%20For%20A%20Topology%29.md)
- [Proposition 06 (Local Characterization Of A Basis)](../Proposition%2006%20%28Local%20Characterization%20Of%20A%20Basis%29.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.
[2] [420-Week 11-Lecture 2.pdf](../_attachments/420-Week%2011-Lecture%202.pdf) (pp. 277 (2)).

#mathematics #point-set-topology #exercise
