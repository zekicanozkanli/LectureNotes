
> [!thm] [Theorem 27 (Monotone Convergence Theorem)](Theorem%2027%20%28Monotone%20Convergence%20Theorem%29.md): Let $(f_n)$ be an increasing sequence in $M^+(X,\mathcal{A})$, and set $f=\lim_n f_n=\sup_n f_n$. Then $f\in M^+(X,\mathcal{A})$ and $\lim_n\int f_n\,d\mu=\int f\,d\mu$.

> [!rem] Pointwise Limits and Tail Bounds
>
> Fix $x\in X$. If $f_n(x)\to f(x)$, the tail infima increase to $f(x)$ and the tail suprema decrease to $f(x)$.
>
> $$
> \sup_{k\ge1}\inf_{n\ge k}f_n(x)
> = f(x)
> = \inf_{k\ge1}\sup_{n\ge k}f_n(x).
> $$
>
> In this theorem, $f_n(x)$ is increasing, so $\inf_{n\ge k}f_n(x)=f_k(x)$ and every tail has the same supremum as the whole sequence. Both formulas therefore give $f(x)=\sup_n f_n(x)$. For a decreasing sequence the limit is $\inf_n f_n(x)$. In general, the limit can lie strictly between the infimum and supremum of the whole sequence, as it does for $1+(-1)^n/n$.

###### Motivation.
The theorem, attributed to Beppo Levi (1906), gives a condition for *interchanging limits and integrals*. It allows one to evaluate a nonnegative integral using any increasing sequence of simple functions converging to the function, whose existence follows from [Theorem 26 (Approximation by Nonnegative Simple Functions)](../Chapter%205%20-%20Measurable%20Functions/Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md), rather than a supremum over the entire family of simple minorants. Together with Fatou’s lemma and dominated convergence, it is a fundamental integration result.

###### Examples.
> [!eg] Ex. 1: Translating interval indicators converge pointwise to zero but not uniformly, and their integrals do not converge to the integral of the pointwise limit. (see [Exercise 37 (Translating Indicator Functions)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2037%20%28Translating%20Indicator%20Functions%29.md)).

> [!eg] Ex. 2: A decreasing, uniformly null sequence can fail to have convergent integrals. (see [Exercise 38 (Decreasing Uniform Convergence Counterexample)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2038%20%28Decreasing%20Uniform%20Convergence%20Counterexample%29.md)).

> [!eg] Ex. 3: The expanding-support sequence is uniformly null, but its integrals do not tend to zero. (see [Exercise 39 (Uniform Convergence with Expanding Support)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2039%20%28Uniform%20Convergence%20with%20Expanding%20Support%29.md)).

> [!eg] Ex. 4: A decreasing sequence satisfies integral convergence when its first integral is finite. (see [Exercise 42 (Decreasing Monotone Convergence)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2042%20%28Decreasing%20Monotone%20Convergence%29.md)).

###### Proof.
> [!pf] *Proof.* Monotonicity gives $\lim_n\int f_n\,d\mu\le\int f\,d\mu$. Fix $0<\alpha<1$ and a nonnegative measurable simple $\varphi\le f$. Let $A_n=\{x:f_n(x)\ge\alpha\varphi(x)\}=(f_n-\alpha\varphi)^{-1}([0,\infty])$. The sets are measurable, increase, and have union $X$. By [Lemma 11 (Properties of Simple-Function Integrals)](Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md), $\lambda(E)=\int_E\varphi\,d\mu$ is a measure. Continuity from below yields $\int\varphi\,d\mu=\lambda(X)=\lim_n\lambda(A_n)=\lim_n\int_{A_n}\varphi\,d\mu$. Monotonicity gives $\alpha\int_{A_n}\varphi\,d\mu=\int_{A_n}\alpha\varphi\,d\mu\le\int_{A_n}f_n\,d\mu\le\int f_n\,d\mu$. Passing to limits and then letting $\alpha$ tend to one gives $\int\varphi\,d\mu\le\lim_n\int f_n\,d\mu$. Taking the supremum over such $\varphi$ proves the reverse inequality.$\blacksquare$

###### Dependencies.
- [Lemma 12 (Monotonicity of The Integral)](Lemma%2012%20%28Monotonicity%20of%20The%20Integral%29.md)
- [Lemma 11 (Properties of Simple-Function Integrals)](Lemma%2011%20%28Properties%20of%20Simple-Function%20Integrals%29.md)
- [Lemma 2 (Continuity of Measures)](../Chapter%203%20-%20Measure%20Theory/Lemma%202%20%28Continuity%20of%20Measures%29.md)
- [Theorem 26 (Approximation by Nonnegative Simple Functions)](../Chapter%205%20-%20Measurable%20Functions/Theorem%2026%20%28Approximation%20by%20Nonnegative%20Simple%20Functions%29.md)
- [Corollary L9.1 (Measurability of Pointwise Limits)](../Chapter%205%20-%20Measurable%20Functions/Corollary%20L9.1%20%28Measurability%20of%20Pointwise%20Limits%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 45 (45), 46 (46)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 45 (45), 46 (46)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 6.6.

#mathematics #measure-theory #theorem
