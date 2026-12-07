
> [!def] [Definition 49 (Modes of Function Convergence)](Definition%2049%20%28Modes%20of%20Function%20Convergence%29.md): A sequence $(f_n)$ **converges pointwise** to $f$ if for every $\epsilon>0$ and every $x$ there is $N=N(x,\epsilon)$ such that $|f_n(x)-f(x)|\le\epsilon$ for $n\ge N$. It **converges uniformly** if for every $\epsilon>0$ one $N=N(\epsilon)$ works for all $x$. It **converges almost everywhere** if the pointwise condition holds outside a measurable null set. It **converges in $L^p$** if $f_n,f\in L^p$ and for every $\epsilon>0$ there is $N$ with $\|f_n-f\|_p<\epsilon$ for $n\ge N$.

> [!rem] Uniform convergence implies pointwise convergence, which implies almost-everywhere convergence. The examples show that the reverse implications fail and that uniform convergence and $L^p$ convergence do not imply one another on arbitrary measure spaces.

###### Examples.
> [!eg] Ex. 1: On $\mathbb{R}$ with Lebesgue measure, $f_n=\chi_{(n,n+1)}$ converges pointwise to zero but not uniformly; see [Exercise 6.14(4) (Translating Indicator Functions)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Exercises/Exercise%206.14%284%29%20%28Translating%20Indicator%20Functions%29.md).

> [!eg] Ex. 2: The functions $g_n=n\chi_{[0,1/n]}$ satisfy $g_n(0)=n$, while $g_n(x)\to0$ for every $x\ne0$. Thus they converge almost everywhere to zero but not pointwise everywhere.

> [!eg] Ex. 3: For $1\le p<\infty$, $k_n=n^{-1/p}\chi_{[0,n]}$ converges uniformly to zero: choose $N>\epsilon^{-p}$. But $\|k_n\|_p=1$ for every $n$, so there is no convergence to zero in $L^p$.

> [!eg] Ex. 4: Write $n=2^k+j$ with $0\le j<2^k$, and put $E_n=[j/2^k,(j+1)/2^k]$, $h_n=\chi_{E_n}$. The first blocks are $[0,1]$; $[0,1/2],[1/2,1]$; then the four quarter intervals. Since $\int|h_n|^p\,dm=2^{-k}$, $h_n\to0$ in $L^p$. For each $x\in[0,1]$, however, the values are zero infinitely often and one infinitely often, so there is no almost-everywhere convergence. The source’s block bound includes $n=2^{k+1}$ as an endpoint, although the chosen representation uses $n<2^{k+1}$.

###### Dependencies.
- [Definition 42 (Almost Everywhere)](../Chapter%206%20-%20The%20Lebesgue%20Integral/Definition%2042%20%28Almost%20Everywhere%29.md)
- [Definition 46 (The Lp Spaces)](../Chapter%208%20-%20Lp%20Spaces/Definition%2046%20%28The%20Lp%20Spaces%29.md)
- [Definition 48 (Essentially Bounded Functions)](../Chapter%208%20-%20Lp%20Spaces/Definition%2048%20%28Essentially%20Bounded%20Functions%29.md)

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 66 (66), 67 (67)).

[2] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 66 (66), 67 (67)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Section 9: convergence definitions; Example 9.1.

#mathematics #measure-theory #definition
