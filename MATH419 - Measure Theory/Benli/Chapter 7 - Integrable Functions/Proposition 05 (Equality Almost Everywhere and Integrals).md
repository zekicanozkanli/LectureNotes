
> [!prop] [Proposition 05 (Equality Almost Everywhere and Integrals)](Proposition%2005%20%28Equality%20Almost%20Everywhere%20and%20Integrals%29.md): For integrable $f,g$, the following are equivalent:  
> i. $f=g$ almost everywhere.  
> ii. $\int|f-g|\,d\mu=0$.  
> iii. $\int_Ef\,d\mu=\int_Eg\,d\mu$ for every measurable $E$.

> [!rem] The relation $f\sim g$ meaning equality almost everywhere is an equivalence relation on $L(X,\mathcal{A},\mu)$, and the integral is constant on its classes. The function $d(f,g)=\int|f-g|\,d\mu$ is symmetric and satisfies $d(f,g)\le d(f,h)+d(h,g)$ by the integral triangle inequality, but can vanish for distinct functions. It vanishes exactly when $f=g$ almost everywhere, and thus gives a metric on the quotient $L(X,\mathcal{A},\mu)/\sim$.

> [!rem] Almost-everywhere equality for a Dirac measure. Let $X=[0,1]$ with its Borel $\sigma$-algebra, and let $f(x)=x^2$ and $g(x)=x^3$. The Dirac measure at $0$ is given by
>
> $$
> \delta_0(E)=
> \begin{cases}
> 1,&0\in E,\\
> 0,&0\notin E
> \end{cases}
> $$
>
> for every Borel set $E\subseteq X$. Both functions are continuous and bounded by $1$, hence integrable with respect to $\delta_0$. Since $x^2=x^3$ exactly when $x^2(1-x)=0$, their disagreement set is $(0,1)$. Therefore
>
> $$
> \delta_0(\{x\in X:f(x)\ne g(x)\})=\delta_0((0,1))=0,
> $$
>
> so $f=g$ $\delta_0$-almost everywhere.

###### Examples.
> [!eg] Ex. 1: Equality almost everywhere is an equivalence relation. (see [Exercise 8.13(2) (Equality Almost Everywhere Is Equivalence)](../Chapter%208%20-%20Lp%20Spaces/Exercises/Exercise%208.13%282%29%20%28Equality%20Almost%20Everywhere%20Is%20Equivalence%29.md)).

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
