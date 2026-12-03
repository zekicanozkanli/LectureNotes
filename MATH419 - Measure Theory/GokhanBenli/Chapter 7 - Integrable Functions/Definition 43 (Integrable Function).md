
> [!def] [Definition 43 (Integrable Function)](Definition%2043%20%28Integrable%20Function%29.md): A measurable real-valued function $f:X\to\mathbb{R}$ is **integrable** if both $\int f^+\,d\mu$ and $\int f^-\,d\mu$ are finite. The class is **$L(X,\mathcal{A},\mu)$**, or **$L(X)$**. Its **integral** is $\int f\,d\mu=\int f^+\,d\mu-\int f^-\,d\mu$, and for measurable $E$, $\int_Ef\,d\mu=\int_Ef^+\,d\mu-\int_Ef^-\,d\mu$. On $(\mathbb{R},\mathcal{L}(\mathbb{R}),m)$ this is the **Lebesgue integral**.

> [!rem] Recall $f=f^+-f^-$ and $|f|=f^++f^-$. A function is measurable if and only if its two parts are measurable. The lecture states the absolute-integral criterion as [Exercise 43 (The Absolute-Integral Criterion)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2043%20%28The%20Absolute-Integral%20Criterion%29.md).

###### Motivation.
The nonnegative integral can be infinite. This section chooses real-valued functions with finite integrals of both parts to define a real-valued signed integral.

###### Examples.
> [!eg] Ex. 1: Integrability is equivalent to finiteness of the absolute integral. (see [Exercise 43 (The Absolute-Integral Criterion)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2043%20%28The%20Absolute-Integral%20Criterion%29.md)).

> [!eg] Ex. 2: {unresolved: the source requests a counterexample but supplies no example or solution.} (see [Exercise 46 (Nonintegrable Uniform Limit)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2046%20%28Nonintegrable%20Uniform%20Limit%29.md)).

> [!eg] Ex. 3: A measurable real-valued function that is zero almost everywhere is integrable with integral zero. (see [Exercise 49 (Integrability of Almost-Everywhere Zero Functions)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2049%20%28Integrability%20of%20Almost-Everywhere%20Zero%20Functions%29.md)).

> [!eg] Ex. 4: Integrable functions can be approximated in absolute integral by measurable simple functions. (see [Exercise 50 (Simple Approximation in Integral)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2050%20%28Simple%20Approximation%20in%20Integral%29.md)).

> [!eg] Ex. 5: Integration with counting measure is summation of an absolutely convergent real series. (see [Exercise 51 (Integrable Sequences and Absolute Convergence)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2051%20%28Integrable%20Sequences%20and%20Absolute%20Convergence%29.md)).

> [!eg] Ex. 6: Uniform limits preserve integrability and integral convergence on finite measure spaces. (see [Exercise 52 (Uniform Convergence on Finite Spaces)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2052%20%28Uniform%20Convergence%20on%20Finite%20Spaces%29.md)).

###### Dependencies.
- [Definition 31 (Positive and Negative Parts)](../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md)
- [Definition 41 (Integral of A Nonnegative Function)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2041%20%28Integral%20of%20A%20Nonnegative%20Function%29.md)
- [Definition 11 (Measure Space)](../Chapter%203%20-%20Measure%20Theory/Definition%2011%20%28Measure%20Space%29.md)
- [Exercise 43 (The Absolute-Integral Criterion)](../Exercises/Chapter%207%20-%20Integrable%20Functions/Exercise%2043%20%28The%20Absolute-Integral%20Criterion%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 51 (51)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 51 (51)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Definition 7.1.

#mathematics #measure-theory #definition
