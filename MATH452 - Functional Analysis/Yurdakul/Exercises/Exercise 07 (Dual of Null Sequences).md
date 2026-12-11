
> [!ex] [Exercise 07 (Dual of Null Sequences)](Exercise%2007%20%28Dual%20of%20Null%20Sequences%29.md) — Show that the dual of $c_{0}$ is isometrically isomorphic to $\ell_{1}$, where $c_{0}=\{(a_{n}):a_{n}\to0\}$ has norm $\|(a_{n})\|_{\infty}=\sup_{n}|a_{n}|$.

###### Proof.
> [!pf] *Proof.* Define $T\colon c_{0}'\to\ell_{1}$ by $T(u)=(u(e_{n}))_{n\in\mathbb{N}}$, where $e_{n}$ has $1$ in its $n$th position and $0$ elsewhere. For each $i$, choose $\alpha_{i}\in\mathbb{K}$ such that $|\alpha_{i}|=1$ and $\alpha_{i}u(e_{i})=|u(e_{i})|$. The sequence $\sum_{i=1}^{k}\alpha_{i}e_{i}$ belongs to $c_{0}$ and has supremum norm $1$. Therefore
>
> $$
> \begin{aligned}
> \sum_{i=1}^{k}|u(e_{i})|
> &=\sum_{i=1}^{k}\alpha_{i}u(e_{i})
> =u\left(\sum_{i=1}^{k}\alpha_{i}e_{i}\right)\\
> &\leq\left|u\left(\sum_{i=1}^{k}\alpha_{i}e_{i}\right)\right|
> \leq\|u\|\left\|\sum_{i=1}^{k}\alpha_{i}e_{i}\right\|_{\infty}
> =\|u\|.
> \end{aligned}
> $$
>
> Letting $k\to\infty$ gives $T(u)\in\ell_{1}$ and $\|T(u)\|_{1}\leq\|u\|$.
>
> To show that $T$ is onto and preserves norms, let $\xi=(\xi_{i})\in\ell_{1}$ and define $u\colon c_{0}\to\mathbb{K}$ by
>
> $$
> u(x)=\sum_{i=1}^{\infty}x_{i}\xi_{i},\qquad x=(x_{i})\in c_{0}.
> $$
>
> The functional $u$ is linear and $u(e_{n})=\xi_{n}$. Moreover,
>
> $$
> \begin{aligned}
> |u(x)|&=\left|\sum_{i=1}^{\infty}x_{i}\xi_{i}\right|\\
> &\leq\sum_{i=1}^{\infty}|\xi_{i}||x_{i}|\\
> &\leq\left(\sup_{i}|x_{i}|\right)\sum_{i=1}^{\infty}|\xi_{i}|
> =\|x\|_{\infty}\|\xi\|_{1}.
> \end{aligned}
> $$
>
> Thus $\|u\|\leq\|\xi\|_{1}=\|T(u)\|_{1}$. Together with the first estimate, this gives $\|T(u)\|_{1}=\|u\|$. $\blacksquare$

###### Dependencies.
- [Definition 13 (Isometric Isomorphism)](../Definition%2013%20%28Isometric%20Isomorphism%29.md)
- [Definition 07 (Continuous Dual Space)](../Definition%2007%20%28Continuous%20Dual%20Space%29.md)
- [Definition 03 (Absolutely Summable Sequences)](../Definition%2003%20%28Absolutely%20Summable%20Sequences%29.md)
- [Definition 02 (Normed Subspace)](../Definition%2002%20%28Normed%20Subspace%29.md)
- [Theorem 06 (Operator Norm Formulas)](../Theorem%2006%20%28Operator%20Norm%20Formulas%29.md)

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photograph 2.

#mathematics #functional-analysis #exercise
