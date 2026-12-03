
> [!def] [Definition 39 (Simple Function)](Definition%2039%20%28Simple%20Function%29.md): A function $\varphi:X\to\overline{\mathbb{R}}$ is **simple** if its image is a finite subset of $\mathbb{R}$. If its distinct values are $r_1<\cdots<r_k$, its **standard representation** is $\varphi=\sum_{i=1}^k r_i\chi_{E_i}$, where the nonempty sets $E_i$ partition $X$ and correspond to those values.

> [!rem] The source chooses $E_1=\varphi^{-1}((-\infty,r_2))$, $E_2=\varphi^{-1}((r_1,r_3))$, and so on through $E_k=\varphi^{-1}((r_{k-1},\infty))$. {unresolved: this displayed recipe uses neighboring range values and does not separately state the case of a one-value range.} The standard representation is unique, as requested in [Exercise 34 (Uniqueness of Standard Representation)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2034%20%28Uniqueness%20of%20Standard%20Representation%29.md). If coefficients repeat or sets overlap, representations need not be unique. For a measurable simple function the sets $E_i$ are measurable.

###### Examples.
> [!eg] Ex. 1: The standard representation of a simple function is unique. (see [Exercise 34 (Uniqueness of Standard Representation)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2034%20%28Uniqueness%20of%20Standard%20Representation%29.md)).

> [!eg] Ex. 2: Sums and products of simple functions have finite range. (see [Exercise 35 (Algebra of Simple Functions)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2035%20%28Algebra%20of%20Simple%20Functions%29.md)).

###### Dependencies.
- [Definition 30 (Characteristic Function)](../Chapter%205%20-%20Measurable%20Functions/Definition%2030%20%28Characteristic%20Function%29.md)
- [Definition 29 (Measurable Real-Valued Function)](../Chapter%205%20-%20Measurable%20Functions/Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md)
- [Exercise 34 (Uniqueness of Standard Representation)](../Exercises/Chapter%206%20-%20The%20Lebesgue%20Integral/Exercise%2034%20%28Uniqueness%20of%20Standard%20Representation%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 43 (43)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 43 (43)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Definition 6.1.

#mathematics #measure-theory #definition
