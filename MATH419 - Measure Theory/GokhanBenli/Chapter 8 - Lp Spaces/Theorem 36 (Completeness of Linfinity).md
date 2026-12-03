
> [!thm] [Theorem 36 (Completeness of Linfinity)](Theorem%2036%20%28Completeness%20of%20Linfinity%29.md): $L^\infty(X)$ is a complete normed linear space with norm $\|\cdot\|_\infty$.

###### Proof.
> [!pf] *Proof.* Equality almost everywhere preserves essential boundedness, so the norm is well defined and nonnegative. Its value at zero and absolute homogeneity are immediate. If $\|f\|_\infty=0$, choose null $N_k$ with $|f|\le1/k$ off $N_k$. Outside their null union, $f=0$. For $f,g$, choose null $N,M$ outside which their respective norm bounds hold. Off $N\cup M$, $|f+g|\le\|f\|_\infty+\|g\|_\infty$, giving the triangle inequality.
>
> Let $(f_n)$ be Cauchy in $L^\infty$. Choose one null set $N$ outside which all bounds $|f_n|\le\|f_n\|_\infty$ hold, and a null set $M$ outside which every pairwise bound $|f_n-f_m|\le\|f_n-f_m\|_\infty$ holds. Put $K=N\cup M$. For $x\notin K$, $(f_n(x))$ is a real Cauchy sequence and converges, say to $f(x)$; convergence is uniform on $X\setminus K$. Define $f=0$ on $K$, giving a measurable function. The source concludes $\|f_n-f\|_\infty\le\epsilon$ for sufficiently large $n$. {unresolved: its last displayed pointwise estimate is printed for $x\in K$ instead of the set $X\setminus K$ used in the argument; the proof does not separately expand essential boundedness of the limit.}$\blacksquare$

###### Dependencies.
- [Definition 48 (Essentially Bounded Functions)](Definition%2048%20%28Essentially%20Bounded%20Functions%29.md)
- [Definition 47 (Cauchy Sequences and Completeness)](Definition%2047%20%28Cauchy%20Sequences%20and%20Completeness%29.md)
- [Exercise 64 (Properties of Essential Bounds)](../Exercises/Chapter%208%20-%20Lp%20Spaces/Exercise%2064%20%28Properties%20of%20Essential%20Bounds%29.md)
- [Corollary L9.1 (Measurability of Pointwise Limits)](../Chapter%205%20-%20Measurable%20Functions/Corollary%20L9.1%20%28Measurability%20of%20Pointwise%20Limits%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 64 (64)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 64 (64)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 8.12.

#mathematics #measure-theory #theorem
