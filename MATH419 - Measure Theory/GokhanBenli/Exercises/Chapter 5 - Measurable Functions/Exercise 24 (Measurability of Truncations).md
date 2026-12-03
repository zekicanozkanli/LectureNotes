
> [!ex] [[MATH419 - Measure Theory/GokhanBenli/Exercises/Chapter 5 - Measurable Functions/Exercise 24 (Measurability of Truncations).md|Exercise 24 (Measurability of Truncations)]]: For $f\in M(X,\mathcal A)$ and each real $r>0$, define 
> $$
> f^r(x)=\begin{cases}f(x),&-r\le f(x)\le r,\\r,&f(x)>r,\\-r,&f(x)<-r.\end{cases}
> $$
>  Show that $f^r$ is measurable. The integer-height versions are the truncations used in [[Lemma 10 (Products of Extended Measurable Functions)]].

###### Proof.
> [!pf] *Proof.* Fix $r>0$. Since $-r\le f^r(x)\le r$ for every $x\in X$, the set $\{x\in X:f^r(x)>a\}$ is all of $X$ when $a<-r$ and is empty when $a\ge r$. If $-r\le a<r$, upper truncation replaces values above $r$ with $r>a$, and lower truncation replaces values below $-r$ with $-r\le a$. Hence $f^r(x)>a$ if and only if $f(x)>a$ in this case. Thus
>
> $$
> \{x\in X:f^r(x)>a\}
> =
> \begin{cases}
> X,&a<-r,\\
> \{x\in X:f(x)>a\},&-r\le a<r,\\
> \varnothing,&a\ge r.
> \end{cases}
> $$
>
> Since $X,\varnothing\in\mathcal A$ and $f$ is measurable, all three sets on the right belong to $\mathcal A$. Therefore $f^r$ is measurable by [Definition 32 (Measurable Extended Real-Valued Function)](../../Chapter%205%20-%20Measurable%20Functions/Definition%2032%20%28Measurable%20Extended%20Real-Valued%20Function%29.md).$\blacksquare$

###### Dependencies.
- [[Lemma 10 (Products of Extended Measurable Functions)]]
- [[Definition 32 (Measurable Extended Real-Valued Function)]]
- [[Lemma 6 (Equivalent Measurability Tests)]]

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 39 (39), 41 (41)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Lemma 5.12: truncation exercise; Exercises 5.15(2).

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 39 (39), 41 (41)). METU. [Source PDF](../../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Lemma 5.12: truncation exercise; Exercises 5.15(2).

#mathematics #measure-theory #exercise
