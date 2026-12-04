
> [!ex] [Exercise 47 (Measurability under Null Modifications)](Exercise%2047%20%28Measurability%20under%20Null%20Modifications%29.md): For functions $f,g:\mathbb{R}\to\mathbb{R}$, suppose $g$ is Lebesgue measurable and $f=g$ almost everywhere. Show that $f$ is measurable. Hint: use [Theorem 18 (Measurability of Null Sets)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2018%20%28Measurability%20of%20Null%20Sets%29.md), since subsets of null sets are measurable. The statement need not hold for arbitrary measures.


*Remark.* Note that this proof might fail in an *incomplete* space, such as Lebesgue measure restricted to the Borel algebra.
###### Proof.
> [!pf] *Proof.* By [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md), there is a measurable set $Z$ with $m(Z)=0$ such that $f(x)=g(x)$ for every $x \not\in Z.$ Let $N=\{x\in\mathbb{R}:f(x)\ne g(x)\}$. Thus $N\subseteq Z$ ($Z$ may contain points where $f=g$), and by completeness (see, [[Theorem 18 (Measurability of Null Sets)]]) $N$ is measurable. For any $a\in\mathbb{R}$, since $f=g$ on $\mathbb{R}\setminus N$, we have
> $$
> \{f>a\}=(\{g>a\}\setminus N)\cup(\{f>a\}\cap N).
> $$
Thus $\{f>a\}$ is a union of measurable sets, hence is measurable for every $a\in\mathbb{R}$. Therefore, $f$ is measurable by [Definition 29 (Measurable Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md).$\blacksquare$

###### Dependencies.
- [Definition 29 (Measurable Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md)
- [Theorem 18 (Measurability of Null Sets)](../../Chapter%203%20-%20Measure%20Theory/Theorem%2018%20%28Measurability%20of%20Null%20Sets%29.md)
- [Definition 42 (Almost Everywhere)](../../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 56 (56), 58 (58)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 56 (56), 58 (58)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 7.10: measurability exercise; Exercises 7.12(11).

#mathematics #measure-theory #exercise
