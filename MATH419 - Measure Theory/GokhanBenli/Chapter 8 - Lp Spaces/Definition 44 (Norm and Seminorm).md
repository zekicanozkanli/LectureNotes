
> [!def] [Definition 44 (Norm and Seminorm)](Definition%2044%20%28Norm%20and%20Seminorm%29.md): On a real vector space $V$, a **norm** is a function $N:V\to[0,\infty)$ satisfying  
> i. $N(v)=0$ if and only if $v=0$.  
> ii. $N(cv)=|c|N(v)$ for every real $c$ and $v\in V$.  
> iii. $N(u+v)\le N(u)+N(v)$ for $u,v\in V$.  
> A function satisfying only ii and iii is a **seminorm**. A vector space with a norm is a **normed linear space**.

###### Examples.
> [!eg] Ex. 1: An inner product induces the norm $N(u)=\sqrt{\langle u,u\rangle}$.

> [!eg] Ex. 2: On $\mathbb{R}^n$, the functions $N_1(x)=\sum_i|x_i|$, $N_p(x)=(\sum_i|x_i|^p)^{1/p}$ for $p\ge1$, and $N_\infty(x)=\max_i|x_i|$ are norms. The source refers to the later inequality for the triangle inequality when $p>1$.

> [!eg] Ex. 3: The real sequence space $\ell^p=\{(a_n):\sum_n|a_n|^p<\infty\}$ has norm $N_p((a_n))=(\sum_n|a_n|^p)^{1/p}$; in particular $\ell^1$ has the absolute-sum norm. Operations are coordinatewise.

> [!eg] Ex. 4: For bounded real functions $B(X)$, $N(f)=\sup_{x\in X}|f(x)|$ is a norm. Continuous real functions on a closed bounded interval form a normed space under this supremum norm.

> [!eg] Ex. 5: On continuously differentiable functions on $[a,b]$, $N(f)=\sup_{x\in[a,b]}|f'(x)|$ is a seminorm, and it vanishes exactly for constant functions.

> [!eg] Ex. 6: {unresolved: the exercise gives the inner-product setup but no further question.} (see [Exercise 56 (The Inner-Product Norm)](../Exercises/Chapter%208%20-%20Lp%20Spaces/Exercise%2056%20%28The%20Inner-Product%20Norm%29.md)).

> [!eg] Ex. 7: A norm induces a metric by $d(u,v)=N(u-v)$. (see [Exercise 60 (Metric Induced by A Norm)](../Exercises/Chapter%208%20-%20Lp%20Spaces/Exercise%2060%20%28Metric%20Induced%20by%20A%20Norm%29.md)).

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 59 (59)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 59 (59)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Definition 8.1.

#mathematics #measure-theory #definition
