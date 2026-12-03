
> [!prop] [Proposition 05 (Equality Almost Everywhere and Integrals)](Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md): For integrable $f,g$, the following are equivalent:  
> i. $f=g$ almost everywhere.  
> ii. $\int|f-g|\,d\mu=0$.  
> iii. $\int_Ef\,d\mu=\int_Eg\,d\mu$ for every measurable $E$.

> [!rem] The relation $f\sim g$ meaning equality almost everywhere is an equivalence relation on $L(X,\mathcal{A},\mu)$, and the integral is constant on its classes. The function $d(f,g)=\int|f-g|\,d\mu$ is symmetric and satisfies $d(f,g)\le d(f,h)+d(h,g)$ by the integral triangle inequality, but can vanish for distinct functions. It vanishes exactly when $f=g$ almost everywhere, and thus gives a metric on the quotient $L(X,\mathcal{A},\mu)/\sim$.

###### Examples.
> [!eg] Ex. 1: Equality almost everywhere is an equivalence relation. (see [Exercise 57 (Equality Almost Everywhere Is Equivalence)](../Exercises/Chapter%208%20-%20Lp%20Spaces/Exercise%2057%20%28Equality%20Almost%20Everywhere%20Is%20Equivalence%29.md)).

###### Proof.
> [!pf] *Proof.* By [Corollary L13.01 (Zero Integral Criterion)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md), $\int|f-g|=0$ is equivalent to $|f-g|=0$ almost everywhere, which is equivalent to $f=g$ almost everywhere. If the absolute difference has integral zero, [Theorem 28 (Absolute Integrability)](Theorem%2028%20%28Absolute%20Integrability%29.md) gives $|\int_Ef-\int_Eg|=|\int\chi_E(f-g)|\le\int\chi_E|f-g|=0$. Finally suppose equality almost everywhere fails. At least one of $(f-g)^+$ and $(f-g)^-$ is not zero almost everywhere. In the first case let $E=\{(f-g)^+>0\}$, which has positive measure. By [Corollary L13.01 (Zero Integral Criterion)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md), $\int_E(f-g)^+>0$, while $(f-g)^-=0$ on $E$. Therefore $\int_Ef-\int_Eg=\int_E(f-g)>0$, contradicting condition iii. The other case is similar.$\blacksquare$

###### Dependencies.
- [Corollary L13.01 (Zero Integral Criterion)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20L13.01%20%28Zero%20Integral%20Criterion%29.md)
- [Theorem 28 (Absolute Integrability)](Theorem%2028%20%28Absolute%20Integrability%29.md)
- [Proposition 04 (Linearity of The Integral)](Proposition%2004%20%28Linearity%20of%20The%20Integral%29.md)
- [Definition 31 (Positive and Negative Parts)](../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 53 (53), 54 (54)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 53 (53), 54 (54)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Proposition 7.7.

#mathematics #measure-theory #proposition
