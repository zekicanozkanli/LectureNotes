
> [!lem] [Lemma 11 (Properties of Simple-Function Integrals)](Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md): For nonnegative measurable simple functions $\varphi,\psi$ and $c\ge0$,  
> i. $\int c\varphi\,d\mu=c\int\varphi\,d\mu$ and $\int(\varphi+\psi)\,d\mu=\int\varphi\,d\mu+\int\psi\,d\mu$.  
> ii. $\lambda(E)=\int\varphi\chi_E\,d\mu$ defines a measure on $\mathcal{A}$.

###### Proof.
> [!pf] *Proof.* If $\varphi=\sum_i r_i\chi_{E_i}$, scalar multiplication gives $c\varphi=\sum_i cr_i\chi_{E_i}$ and the first identity from the definition. {The source calls this a standard representation also when $c=0$, although its coefficients then coincide.} For $\psi=\sum_j s_j\chi_{F_j}$, write $\varphi+\psi=\sum_{i,j}(r_i+s_j)\chi_{E_i\cap F_j}$. Repeated coefficient values and empty intersections can prevent this from being standard. List the distinct sums as $c_t$, group the nonempty intersections having coefficient $c_t$ into $G_t$, and obtain $\varphi+\psi=\sum_t c_t\chi_{G_t}$ with $\mu(G_t)=\sum_{(i,j)\in C_t}\mu(E_i\cap F_j)$. Thus $\int(\varphi+\psi)\,d\mu=\sum_{i,j}(r_i+s_j)\mu(E_i\cap F_j)=\sum_i r_i\sum_j\mu(E_i\cap F_j)+\sum_j s_j\sum_i\mu(E_i\cap F_j)=\sum_i r_i\mu(E_i)+\sum_j s_j\mu(F_j)$. Finally $\lambda(E)=\sum_i r_i\mu(E\cap E_i)$. Each $E\mapsto\mu(E\cap E_i)$ is a measure by [Exercise 3.1.1(9) (Restriction of A Measure)](../Chapter%203%20-%20Measure%20Theory/Exercises/Exercise%203.1.1%289%29%20%28Restriction%20of%20A%20Measure%29.md), so their nonnegative finite linear combination is a measure.$\blacksquare$

###### Dependencies.
- [Definition 40 (Integral of A Simple Function)](Definition%2040%20%28Integral%20of%20A%20Simple%20Function%29.md)
- [Definition 10 (Measure)](../Chapter%203%20-%20Measure%20Theory/Definition%2010%20%28Measure%29.md)
- [Exercise 3.1.1(9) (Restriction of A Measure)](../Chapter%203%20-%20Measure%20Theory/Exercises/Exercise%203.1.1%289%29%20%28Restriction%20of%20A%20Measure%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 43 (43), 44 (44)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 43 (43), 44 (44)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Lemma 6.3.

#mathematics #measure-theory #lemma
