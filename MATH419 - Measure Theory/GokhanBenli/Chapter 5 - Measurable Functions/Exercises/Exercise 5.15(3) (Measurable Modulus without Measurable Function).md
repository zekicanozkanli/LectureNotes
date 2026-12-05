
> [!ex] [[Exercise 5.15(3) (Measurable Modulus without Measurable Function)]]: Give an example of function $f:X\to\mathbb{R}$ which is not measurable but $|f|,f^2$ are measurable.

###### Proof.
> [!pf] *Proof.* Take $X=\{1,2\}$ with the $\sigma$-algebra $\mathcal A=\{\varnothing,X\}$. Define $f(1)=1$ and $f(2)=-1$. By [Definition 29 (Measurable Real-Valued Function)](../Definition%2029%20%28Measurable%20Real-Valued%20Function%29.md), $f$ is not measurable because $\{x\in X:f(x)>0\}=\{1\}\notin\mathcal A$. Since $|f|=f^2=1$ everywhere, both functions are measurable. For either function, the superlevel set at $a\in\mathbb{R}$ is $X$ if $a<1$ and $\varnothing$ if $a\ge1$.$\blacksquare$

###### Dependencies.
- [[Theorem 25 (Algebra of Real Measurable Functions)]]
- [[Definition 29 (Measurable Real-Valued Function)]]

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 42 (42)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Exercises 5.15(3).

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 42 (42)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Exercises 5.15(3).

#mathematics #measure-theory #exercise
