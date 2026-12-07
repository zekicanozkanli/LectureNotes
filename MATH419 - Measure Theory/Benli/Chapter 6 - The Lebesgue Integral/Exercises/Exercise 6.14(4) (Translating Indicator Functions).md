
> [!ex] [Exercise 6.14(4) (Translating Indicator Functions)](Exercise%206.14%284%29%20%28Translating%20Indicator%20Functions%29.md): In exercises 4,5,6 and 7 let $X=\mathbb{R}$, $\mathcal{A}=\mathcal{L}(\mathbb{R})$ and $\mu=m$ (Lebesgue measure on $\mathbb{R}$).
>
> Let $f_n=\chi_{(n,n+1)}$. Show that $\lim_{n\to\infty}\int f_n\,dm\ne\int\lim_{n\to\infty}f_n\,dm$.

###### Proof.
> [!pf] *Proof.* Fix $n$ and put $I_n=(n,n+1)$. The simple function $f_n$ has the standard representation $f_n=0\chi_{\mathbb{R}\setminus I_n}+1\chi_{I_n}$. By [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md) and [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md), the left-hand side is
>
> $$
> \begin{aligned}
> \lim_{n\to\infty}\int_{\mathbb{R}} f_n\,dm
> &=\lim_{n\to\infty}\left[0\cdot m(\mathbb{R}\setminus I_n)+1\cdot m(I_n)\right]\\
> &=\lim_{n\to\infty}\bigl[0+((n+1)-n)\bigr]
> =1.
> \end{aligned}
> $$
>
> The zero term uses the convention $0\cdot\infty=0$.
>
> For the right-hand side, fix $x\in\mathbb{R}$ and choose an integer $N>x$. For every $n\ge N$, we have $x<n$, so $x\notin I_n$ and $f_n(x)=0$. Hence $\lim_{n\to\infty}f_n(x)=0$ for every $x$, and
>
> $$
> \int_{\mathbb{R}}\left(\lim_{n\to\infty}f_n(x)\right)\,dm(x)
> =\int_{\mathbb{R}}0\,dm(x)=0.
> $$
>
> Thus the two sides are unequal. The increasing-sequence hypothesis of [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md) fails because $f_1(3/2)=1>0=f_2(3/2)$.$\blacksquare$

###### Dependencies.
- [Definition 40 (Integral of A Simple Function)](../Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Theorem 12 (Measurability of Cells)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2012%20%28Measurability%20of%20Cells%29.md)
- [Theorem 27 (Monotone Convergence Theorem)](../Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 49 (49), 66 (66)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 49 (49), 66 (66)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 6.14(4); Example 9.1(1).

#mathematics #measure-theory #exercise
