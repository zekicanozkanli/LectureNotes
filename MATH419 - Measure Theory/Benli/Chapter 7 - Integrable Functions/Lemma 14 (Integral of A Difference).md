
> [!lem] [Lemma 14 (Integral of A Difference)](Lemma%2014%20%28Integral%20of%20A%20Difference%29.md): If a measurable $f$ can be written $f=f_1-f_2$ with $f_1,f_2$ nonnegative measurable functions having finite integrals, then $\int f\,d\mu=\int f_1\,d\mu-\int f_2\,d\mu$.

###### Proof.
> [!pf] *Proof.* From $f_1-f_2=f^+-f^-$ obtain $f_1+f^-=f^++f_2$. Additivity for nonnegative functions gives $\int f_1\,d\mu+\int f^-\,d\mu=\int f^+\,d\mu+\int f_2\,d\mu$. Rearranging gives $\int f\,d\mu=\int f^+\,d\mu-\int f^-\,d\mu=\int f_1\,d\mu-\int f_2\,d\mu$.$\blacksquare$

###### Dependencies.
- [Definition 43 (Integrable Function)](Definition%2043%20%28Integrable%20Function%29.md)
- [Corollary T27.01 (Linearity and Nonnegative Series)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Corollary%20T27.01%20%28Linearity%20and%20Nonnegative%20Series%29.md)
- [Definition 31 (Positive and Negative Parts)](../Chapter%205%20-%20Measurable%20Functions/Definition%2031%20%28Positive%20and%20Negative%20Parts%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 51 (51)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 51 (51)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Lemma 7.2.

#mathematics #measure-theory #lemma
