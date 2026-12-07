
> [!ex] [Exercise 7.12(7) (Simple Approximation in Integral)](Exercise%207.12%287%29%20%28Simple%20Approximation%20in%20Integral%29.md): Let $f\in L(X,\mathcal{A},\mu)$ and $\epsilon>0$. Then there is a measurable simple function $\varphi$ such that
>
> $$
> \int|f-\varphi|\,d\mu<\epsilon.
> $$

###### Proof.
> [!pf] *Proof.* Let $\epsilon>0$ and write $f=f^+-f^-$. By [Definition 31 (Positive and Negative Parts)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md) and [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md), both parts are nonnegative measurable functions with finite integrals.
>
> For either $u=f^+$ or $u=f^-$, consider
>
> $$
> A_u=\left\{\int_X\psi\,d\mu:\psi\text{ is measurable and simple},\ 0\le\psi\le u\right\}.
> $$
>
> The zero function gives $0\in A_u$. By [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md), $A_u\subseteq[0,\int_Xu\,d\mu]$. Completeness of $\mathbb{R}$ gives a least upper bound $S_u=\sup A_u$, which equals $\int_Xu\,d\mu$ by [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md). Since $S_u-\epsilon/2<S_u$, it cannot be an upper bound for $A_u$. Thus some element of $A_u$ exceeds $S_u-\epsilon/2$. By the definition of $A_u$, that element is the integral of a measurable simple function $\psi$ with $0\le\psi\le u$.
>
> Applying this choice to $f^+$ and $f^-$ gives $\varphi_+$ and $\varphi_-$. For each sign, $f^\pm=\varphi_\pm+(f^\pm-\varphi_\pm)$ is a sum of nonnegative measurable functions. By [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md),
>
> $$
> \int_X|f^\pm-\varphi_\pm|\,d\mu
> =\int_X f^\pm\,d\mu-\int_X\varphi_\pm\,d\mu
> <\frac{\epsilon}{2}.
> $$
>
> Set $\varphi=\varphi_+-\varphi_-$. It is measurable by [Theorem 25 (Algebra of Real Measurable Functions)](../../Chapter%205%20-%20Measurable%20Functions/Theorem%2025%20%28Algebra%20of%20Real%20Measurable%20Functions%29.md) and simple because there are only finitely many differences of values taken by $\varphi_+$ and $\varphi_-$. The pointwise triangle inequality gives $|f-\varphi|\le |f^+-\varphi_+|+|f^--\varphi_-|$. By monotonicity and additivity of the nonnegative integral,
>
> $$
> \int_X|f-\varphi|\,d\mu
> \le \int_X|f^+-\varphi_+|\,d\mu+\int_X|f^--\varphi_-|\,d\mu
> <\epsilon.
> $$
>
> Thus $\varphi$ has the required approximation property.$\blacksquare$

###### Dependencies.
- [Definition 31 (Positive and Negative Parts)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)
- [Lemma 12 (Monotonicity of The Integral)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Theorem 25 (Algebra of Real Measurable Functions)](../../Chapter%205%20-%20Measurable%20Functions/Theorem%2025%20%28Algebra%20of%20Real%20Measurable%20Functions%29.md)
- [Definition 43 (Integrable Function)](../Definition%2043%20%28Integrable%20Function%29.md)
- [Definition 39 (Simple Function)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2039%20%28Simple%20Function%29.md)
- [Theorem 26 (Approximation by Nonnegative Simple Functions)](../../Chapter%205%20-%20Measurable%20Functions/Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 7.12(7).

#mathematics #measure-theory #exercise
