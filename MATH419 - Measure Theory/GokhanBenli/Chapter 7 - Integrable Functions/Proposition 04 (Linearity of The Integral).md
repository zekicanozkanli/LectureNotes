
> [!prop] [Proposition 04 (Linearity of The Integral)](Proposition%2004%20%28Linearity%20of%20The%20Integral%29.md): If $f,g\in L(X,\mathcal{A},\mu)$ and $c\in\mathbb{R}$, then $cf,f+g\in L(X,\mathcal{A},\mu)$, $\int cf\,d\mu=c\int f\,d\mu$, and $\int(f+g)\,d\mu=\int f\,d\mu+\int g\,d\mu$.

> [!rem] Thus $L(X,\mathcal{A},\mu)$ is a real vector space and integration is a linear functional.

###### Examples.
> [!eg] Ex. 1: The positive-minus-negative parts of a sum equal the sum of the corresponding differences. (see [Exercise 44 (Parts of A Sum)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2044%20%28Parts%20of%20A%20Sum%29.md)).

###### Proof.
> [!pf] *Proof.* Since $|cf|=|c||f|$, finiteness of $\int|f|$ gives finiteness of $\int|cf|=|c|\int|f|$. For $c\ge0$, $(cf)^+=cf^+$ and $(cf)^-=cf^-$; for $c<0$, $(cf)^+=-cf^-$ and $(cf)^-=-cf^+$. In either case the integral scales by $c$. Since $|f+g|\le|f|+|g|$, monotonicity gives $\int|f+g|\,d\mu\le\int|f|\,d\mu+\int|g|\,d\mu<\infty$. The identity $(f+g)^+-(f+g)^-=f^+-f^-+g^+-g^-$, assigned as [Exercise 44 (Parts of A Sum)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2044%20%28Parts%20of%20A%20Sum%29.md), yields $(f+g)^++f^-+g^-=f^++(f+g)^-+g^+$. Integrate using nonnegative additivity and rearrange the finite terms to obtain $\int(f+g)=\int f+\int g$.$\blacksquare$

###### Dependencies.
- [Exercise 43 (The Absolute-Integral Criterion)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2043%20%28The%20Absolute-Integral%20Criterion%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Lemma 12 (Monotonicity of The Integral)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)
- [Definition 31 (Positive and Negative Parts)](../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md)
- [Exercise 44 (Parts of A Sum)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2044%20%28Parts%20of%20A%20Sum%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 51 (51), 52 (52)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 51 (51), 52 (52)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Proposition 7.3.

#mathematics #measure-theory #proposition
