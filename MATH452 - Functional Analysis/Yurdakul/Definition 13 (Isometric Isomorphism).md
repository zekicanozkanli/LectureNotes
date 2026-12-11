
> [!def] [Definition 13 (Isometric Isomorphism)](Definition%2013%20%28Isometric%20Isomorphism%29.md) — Let $E,F$ be Banach spaces and let $T\colon E\to F$ be an isomorphism. If $\|T(x)\|=\|x\|$ for every $x\in E$, then $T$ is called an **isometric isomorphism**.

###### Examples.
> [!eg] Ex. 1. $\ell_{1}'\simeq\ell_{\infty}$. Define $T\colon\ell_{1}'\to\ell_{\infty}$ by $T(u)=(u(e_{n}))_{n\in\mathbb{N}}$, where $e_{n}$ is the sequence with $1$ in its $n$th position and $0$ elsewhere. If $u\in\ell_{1}'$, then
>
> $$
> |u(e_{n})|\leq\|u\|\|e_{n}\|_{1}=\|u\|,
> $$
>
> so $\|T(u)\|_{\infty}=\sup_{n}|u(e_{n})|\leq\|u\|$.
>
> To show that $T$ is onto, let $\xi=(\xi_{n})\in\ell_{\infty}$. Define $u\colon\ell_{1}\to\mathbb{K}$ by
>
> $$
> u(x)=\sum_{i=1}^{\infty}\xi_{i}x_{i},\qquad x=(x_{i})\in\ell_{1}.
> $$
>
> Then $u(e_{n})=\xi_{n}$, and
>
> $$
> \begin{aligned}
> |u(x)|&=\left|\sum_{i=1}^{\infty}\xi_{i}x_{i}\right|\\
> &\leq\sum_{i=1}^{\infty}|\xi_{i}||x_{i}|\\
> &\leq\left(\sup_{i}|\xi_{i}|\right)\sum_{i=1}^{\infty}|x_{i}|=\|\xi\|_{\infty}\|x\|_{1}.
> \end{aligned}
> $$
>
> Thus $\|u\|\leq\|\xi\|_{\infty}=\|T(u)\|_{\infty}$. Together with the preceding bound, this gives $\|T(u)\|_{\infty}=\|u\|$.

> [!eg] Ex. 2. The dual of $c_{0}$ is isometrically isomorphic to $\ell_{1}$ (see [Exercise 07 (Dual of Null Sequences)](Exercises/Exercise%2007%20%28Dual%20of%20Null%20Sequences%29.md)).

###### Dependencies.
- [Proposition 01 (Criterion for Normed Isomorphisms)](Proposition%2001%20%28Criterion%20for%20Normed%20Isomorphisms%29.md)
- [Definition 07 (Continuous Dual Space)](Definition%2007%20%28Continuous%20Dual%20Space%29.md)
- [Definition 03 (Absolutely Summable Sequences)](Definition%2003%20%28Absolutely%20Summable%20Sequences%29.md)
- [Definition 01 (Norm and Induced Metric)](Definition%2001%20%28Norm%20and%20Induced%20Metric%29.md)
- [Exercise 07 (Dual of Null Sequences)](Exercises/Exercise%2007%20%28Dual%20of%20Null%20Sequences%29.md)

###### References.
[1] Yurdakul (2026 Fall) *Lecture*.  
[2] Supplied blackboard photographs 1, 2.

#mathematics #functional-analysis #definition
