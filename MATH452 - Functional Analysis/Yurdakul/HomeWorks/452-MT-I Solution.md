
### **I)**

###### Recall.

- **Fixed point.** A point $x^*\in X$ is a fixed point of $T:X\to X$ if $T(x^*)=x^*$.
- **Contraction.** A map $T:X\to X$ on a metric space $(X,d)$ is a contraction if there is a single constant $q\in[0,1)$ such that $d(T(x),T(y))\leq q\,d(x,y)$ for all $x,y\in X$.
- **Completeness of closed intervals.** Every closed interval in $\mathbb{R}$ is complete with respect to $d(x,y)=|x-y|$.
- **Trigonometric facts.** For real $t$, $|\cos t|\leq1$ and $(\cos t)'=-\sin t$. Cosine is decreasing on $[0,\pi/2]$, has $\cos 0=1$, and is positive on $(-\pi/2,\pi/2)$. Sine is increasing on $[0,\pi/2]$, with $\sin 0=0$ and $\sin(\pi/2)=1$.
- **Mean Value Theorem.** If $f$ is continuous on $[x,y]$ and differentiable on $(x,y)$, then $f(y)-f(x)=f'(c)(y-x)$ for some $c\in(x,y)$.
- [Banach Fixed-Point Theorem](../Theorem%2001%20%28Banach%20Fixed-Point%20Theorem%29.md). A contraction $T:X\to X$ with constant $q<1$ on a nonempty complete metric space $(X,d)$ has a unique fixed point $x^*$. For any $x_{0}\in X$, the successive approximations $x_{n+1}=T(x_{n})$ converge to $x^*$ and satisfy

  $$
  d(x_{n},x^*)\leq\frac{q^{n}}{1-q}\,d(x_{1},x_{0}).
  $$

- **Geometric decay.** If $0\leq q<1$, then $q^{n}\to0$ as $n\to\infty$.

###### Proof.
Let $T: [0,1] \to [0,1]$ be defined by $T(x)=\cos x.$ Since $\cos(x)$ is decreasing on $[0,\pi/2]$, we have
$0=\cos(\pi/2)<\cos 1\leq T(x)\leq\cos 0=1.$ Thus $T$ is a self-map of the complete metric space $[0,1].$ with the usual distance. Since sine is increasing on $[0,\pi/2]$, for each $t\in[0,1]$ we have $|T'(t)|=\sin t\leq\sin 1<1$. For $x<y$ in $[0,1]$, the Mean Value Theorem gives some $c\in(x,y)$ with

$$
|T(y)-T(x)|=|T'(c)|\,|y-x|\leq(\sin 1)|y-x|.
$$

The inequality is symmetric in $x$ and $y$ and holds with equality when $x=y$. Hence the same constant $q=\sin 1<1$ works for every pair in $[0,1]$, so $T$ is a contraction. The [Banach Fixed-Point Theorem](../Theorem%2001%20%28Banach%20Fixed-Point%20Theorem%29.md) gives a unique $x^*\in[0,1]$ with $T(x^*)=x^*$. Since $[0,1]\subseteq[0,\pi/2]$, the solution lies in the required interval.

**Check uniqueness over $\mathbb{R}$.** If $x=\cos x$, then $|x|=|\cos x|\leq1$. Since $[-1,1]\subset(-\pi/2,\pi/2)$, we have $\cos x>0$, and the equation gives $x>0$. Thus every real solution belongs to $[0,1]$, where the fixed point is unique.

**Approximate the solution.** Take $x_{0}=1$ and compute $x_{n+1}=\cos x_{n}$ for $n\geq0$. The first iterates are $x_{1}\approx0.540302$, $x_{2}\approx0.857553$, and $x_{3}\approx0.654290$. By Banach’s theorem the iterates converge, and substituting $q=\sin 1$ and $|x_{1}-x_{0}|=1-\cos 1$ gives

$$
|x_{n}-x^*|\leq\frac{(\sin 1)^{n}}{1-\sin 1}(1-\cos 1).
$$

The right-hand side tends to zero because $\sin 1<1$. For any prescribed tolerance, choose $n$ so that this bound is below it and use $x_{n}$ as the approximation. For example, $x_{160}\approx0.739085133215$ and the bound at $n=160$ is less than $3\times10^{-12}$. Thus $x^*\approx0.7390851332$. $\blacksquare$

### **II)**

###### Recall.

- **Supremum norm and uniform convergence.** For $u\in C[0,1]$, $\|u\|_{\infty}=\sup_{t\in[0,1]}|u(t)|$. A family is uniformly bounded if one constant $M$ bounds $|u(t)|$ for every function in the family and every $t$. Uniform convergence to $u$ is equivalent to convergence to $u$ in this norm.
- **Continuity and equicontinuity.** A function $u$ is continuous at $x$ if for each $\varepsilon>0$ there is $\delta>0$ such that $|x-y|<\delta$ implies $|u(x)-u(y)|<\varepsilon$. A family is equicontinuous if, for each $x$ and $\varepsilon>0$, the same $\delta$ works for every function in the family. A choice of $\delta$ independent of both $u$ and $x$ gives uniform equicontinuity.
- **Integral properties.** Continuous functions on closed bounded intervals are Riemann integrable. For $a\leq b\leq c$, $\int_{a}^{c}f=\int_{a}^{b}f+\int_{b}^{c}f$. If $|f(t)|\leq M$ on $[a,b]$, then $\left|\int_{a}^{b}f(t)\,dt\right|\leq\int_{a}^{b}|f(t)|\,dt\leq M(b-a)$.
- **Heine–Borel Theorem.** The interval $[0,1]$ is compact.
- **Arzelà–Ascoli Theorem.** A uniformly bounded and equicontinuous sequence of continuous functions on a compact metric space has a subsequence that converges uniformly to a continuous function.

###### Proof.

Since $(f_{n})$ is bounded in the supremum norm, choose $M>0$ such that $|f_{n}(t)|\leq M$ for every $n$ and every $t\in[0,1]$.

**Uniform boundedness.** For all $n$ and $x\in[0,1]$, the integral estimate gives

$$
|g_{n}(x)|
=\left|\int_{0}^{x}f_{n}(t)\,dt\right|
\leq\int_{0}^{x}|f_{n}(t)|\,dt
\leq Mx\leq M.
$$

This bound is independent of both $n$ and $x$.

**Continuity and equicontinuity.** For $0\leq x\leq y\leq1$, additivity of the integral gives $g_{n}(y)-g_{n}(x)=\int_{x}^{y}f_{n}(t)\,dt$. Thus

$$
|g_{n}(y)-g_{n}(x)|
=\left|\int_{x}^{y}f_{n}(t)\,dt\right|
\leq M(y-x).
$$

By symmetry, $|g_{n}(y)-g_{n}(x)|\leq M|y-x|$ for all $x,y$. Given $\varepsilon>0$, take $\delta=\varepsilon/M$. If $|y-x|<\delta$, the bound is less than $\varepsilon$ for every $n$. This proves continuity of each $g_{n}$ and equicontinuity of the family because the same $\delta$ works for every $n$.

Since $[0,1]$ is compact, Arzelà–Ascoli now gives strictly increasing indices $(n_{k})$ and a continuous function $h$ on $[0,1]$ such that $g_{n_{k}}\to h$ uniformly. $\blacksquare$

### **III)**

###### Recall.

- **Bounded extension.** An extension $\widetilde g$ of $g:A\to\mathbb{R}$ satisfies $\widetilde g(a)=g(a)$ for every $a\in A$. It is bounded if its whole range is contained in some finite interval.
- **Heine–Borel Theorem.** A closed and bounded subset of Euclidean space is compact.
- **Closed balls and products.** Closed balls in Euclidean space are closed and bounded. If $K$ and $A$ are closed and bounded, then so is $K\times A$ in the product Euclidean space.
- **Extreme Value Theorem.** A continuous real-valued function on a nonempty compact set attains its minimum and maximum.
- **Distance and continuity.** The distance from $x$ to a nonempty set $A$ is $\inf_{a\in A}\|x-a\|$. The Euclidean norm satisfies the triangle inequality and is continuous because $|\|u\|-\|v\||\leq\|u-v\|$. Sums and products of continuous functions are continuous, as are quotients with nonzero denominator and compositions with the square root on its domain.
- **Heine–Cantor Theorem.** Every continuous function on a compact metric space is uniformly continuous.
- **Squeeze Theorem.** If the two bounds of a real-valued function tend to the same limit, then the function tends to that limit.

###### Proof.

If $A=\varnothing$, the zero function on $\mathbb{R}^{n}$ is a bounded continuous extension. Assume $A\neq\varnothing$. Since $A$ is closed and bounded, Heine–Borel gives compactness. By the Extreme Value Theorem, $g$ attains its minimum $m$ and maximum $M$ on $A$. For each $x\in\mathbb R^{n}$, the same theorem applied to $a\mapsto\|x-a\|$ gives a point $a_{x}\in A$ with

$$
d(x):=\min_{a\in A}\|x-a\|=\|x-a_{x}\|.
$$

For $x,y\in\mathbb R^{n}$, the triangle inequality gives

$$
d(x)\leq\|x-a_{y}\|\leq\|x-y\|+\|y-a_{y}\|
=\|x-y\|+d(y).
$$

Exchanging $x$ and $y$ gives $|d(x)-d(y)|\leq\|x-y\|$, so $d$ is continuous. If $x\in A$, we can choose $a=x$ in the minimum to get $d(x)=0$. Conversely, if $d(x)=0$, then $\|x-a_{x}\|=0$, so $x=a_{x}\in A$.

**Construct the extension.** For $x\notin A$ and $a\in A$, define

$$
\Phi(x,a)=g(a)+\frac{\|x-a\|-d(x)}{\sqrt{d(x)}}.
$$

The added term is nonnegative and vanishes at a closest point $a_{x}$. For each fixed $x\notin A$, the function $a\mapsto\Phi(x,a)$ is continuous on $A$, so it attains its minimum at some $b_{x}\in A$. Define

$$
\widetilde g(x)=
\begin{cases}
g(x), & x\in A,\\[2pt]
\displaystyle\min_{a\in A}\Phi(x,a), & x\notin A.
\end{cases}
$$

**Verify boundedness.** For $x\notin A$, the added term at $b_{x}$ is nonnegative, and evaluating at $a_{x}$ gives an upper bound for the minimum. Hence

$$
m\leq g(b_{x})\leq\Phi(x,b_{x})=\widetilde g(x)
\leq\Phi(x,a_{x})=g(a_{x})\leq M.
$$

On $A$, the bounds $m\leq\widetilde g(x)\leq M$ follow from $\widetilde g(x)=g(x)$. Thus $\widetilde g$ is bounded on $\mathbb{R}^{n}$.

**Verify continuity outside $A$.** Fix $x_{0}\notin A$ and let $K$ be the closed ball centered at $x_{0}$ of radius $d(x_{0})/2$. If $x\in K$, then $d(x)\geq d(x_{0})-\|x-x_{0}\|\geq d(x_{0})/2>0$. The set $K\times A$ is closed and bounded in $\mathbb R^{2n}$, hence compact by Heine–Borel. All terms in $\Phi$ are continuous there and the denominator is positive. By Heine–Cantor, for each $\varepsilon>0$ and for $x\in K$ sufficiently close to $x_{0}$ we have $|\Phi(x,a)-\Phi(x_{0},a)|<\varepsilon$ for every $a\in A$. In particular,

$$
\begin{aligned}
\widetilde g(x)
&\leq\Phi(x,b_{x_{0}})<\Phi(x_{0},b_{x_{0}})+\varepsilon
=\widetilde g(x_{0})+\varepsilon,\\
\widetilde g(x_{0})
&\leq\Phi(x_{0},b_{x})<\Phi(x,b_{x})+\varepsilon
=\widetilde g(x)+\varepsilon.
\end{aligned}
$$

These two inequalities give $|\widetilde g(x)-\widetilde g(x_{0})|<\varepsilon$, proving continuity at $x_{0}$.

**Verify continuity on $A$.** Fix $a_{0}\in A$ and let $x\to a_{0}$ with $x\notin A$. Since $d(x)\leq\|x-a_{0}\|$, we have $d(x)\to0$. Also, $\|a_{x}-a_{0}\|\leq d(x)+\|x-a_{0}\|\to0$. The definition of $\Phi$ and the bounds on $\widetilde g$ give the following estimate for the minimizer $b_{x}$.

$$
\begin{aligned}
\|x-b_{x}\|
&=d(x)+\sqrt{d(x)}\bigl(\widetilde g(x)-g(b_{x})\bigr)\\
&\leq d(x)+(M-m)\sqrt{d(x)}
\longrightarrow0.
\end{aligned}
$$

The triangle inequality gives $\|b_{x}-a_{0}\|\leq\|b_{x}-x\|+\|x-a_{0}\|\to0$. By continuity of $g$ on $A$, both $g(a_{x})$ and $g(b_{x})$ tend to $g(a_{0})$. Since $g(b_{x})\leq\widetilde g(x)\leq g(a_{x})$, the Squeeze Theorem gives $\widetilde g(x)\to g(a_{0})$ along points outside $A$. Along points in $A$, the same limit follows directly from continuity of $g$. Therefore $\widetilde g$ is continuous at $a_{0}$ and is a bounded continuous extension of $g$. $\blacksquare$

### **IV)**

###### Recall.

- **The space $\ell_{\infty}$.** Its elements are bounded scalar sequences $x=(x_{i})$, with norm $\|x\|_{\infty}=\sup_{i\geq1}|x_{i}|$ and coordinatewise operations. The induced metric is $d(x,y)=\|x-y\|_{\infty}$, and $|x_{i}-y_{i}|\leq d(x,y)$ for every $i$.
- **Closedness, interior, and nowhere density.** A set in a metric space is closed if and only if it contains the limits in that space of all its convergent sequences. A point $x$ is interior to a set if the open ball $\{y:d(x,y)<r\}$ is contained in the set for some $r>0$. A set is nowhere dense if its closure has empty interior, so for a closed set it suffices to show that its interior is empty.
- **Cauchy sequences and completeness.** A sequence is Cauchy if, for each $\varepsilon>0$, the distance between any two terms sufficiently far along the sequence is less than $\varepsilon$. A metric space is complete if every Cauchy sequence converges in it. The scalar fields $\mathbb{R}$ and $\mathbb{C}$ are complete under the absolute-value metric.
- **Scalar modulus.** The modulus satisfies the triangle inequality and is continuous. In particular, if $|u_{j}-v|\leq c$ for all sufficiently large $j$ and $u_{j}\to u$, then $|u-v|\leq c$.
- **Baire Category Theorem.** In a complete metric space, a countable union of nowhere dense sets has empty interior.

###### Proof.

**Closedness of $E_{m}$.** Fix $m\geq1$. Suppose that $x^{(k)}\in E_{m}$ for every $k$ and that $x^{(k)}\to x$ in the supremum norm. For any $i>m$, we have $x^{(k)}_{i}=0$ for all $k$, so

$$
|x_{i}|=|x_{i}-x^{(k)}_{i}|\leq\|x-x^{(k)}\|_{\infty}\longrightarrow0.
$$

Thus $x_{i}=0$ for every $i>m$, which gives $x\in E_{m}$. By the sequential criterion, $E_{m}$ is closed.

**Empty interior of $E_{m}$.** Let $x\in E_{m}$ and let $r>0$. Define $e_{m+1}$ to have $1$ in coordinate $m+1$ and $0$ elsewhere, and set $y=x+(r/2)e_{m+1}$. The sequence $y$ is bounded since it differs from the bounded sequence $x$ in only one coordinate. Moreover, $\|y-x\|_{\infty}=r/2<r$, so $y$ lies in the open ball of radius $r$ about $x$. But $x_{m+1}=0$, so $y_{m+1}=r/2\neq0$ and $y\notin E_{m}$. As this works for every $r>0$, $x$ is not interior. Hence $E_{m}$ has empty interior. Since $E_m$ is closed, its closure also has empty interior, so $E_m$ is nowhere dense.

**Completeness of $\ell_{\infty}$.** Let $(z^{(k)})$ be Cauchy in $\ell_{\infty}$. For each $i$, the inequality $|z^{(k)}_{i}-z^{(j)}_{i}|\leq\|z^{(k)}-z^{(j)}\|_{\infty}$ shows that $(z^{(k)}_{i})$ is Cauchy. By completeness of the scalar field, it converges to a scalar $z_{i}$. Put $z=(z_{i})$.

Given $\varepsilon>0$, choose $N$ so that $\|z^{(k)}-z^{(j)}\|_{\infty}<\varepsilon/2$ for all $k,j\geq N$. Fix $k\geq N$ and let $j\to\infty$ in $|z^{(k)}_{i}-z^{(j)}_{i}|<\varepsilon/2$. Continuity of the modulus gives $|z^{(k)}_{i}-z_{i}|\leq\varepsilon/2$ for every $i$, with the same $N$ for all coordinates. Using $k=N$ and the triangle inequality,

$$
|z_{i}|\leq |z^{(N)}_{i}|+|z^{(N)}_{i}-z_{i}|
\leq\|z^{(N)}\|_{\infty}+\varepsilon/2.
$$

The right-hand side is independent of $i$, so $z\in\ell_{\infty}$. Now taking the supremum over $i$ gives $\|z^{(k)}-z\|_{\infty}\leq\varepsilon/2<\varepsilon$ for all $k\geq N$. Therefore $z^{(k)}\to z$ in $\ell_{\infty}$, proving completeness.

**Apply Baire.** The sets $E_{m}$ are nowhere dense for every $m\geq1$, and $\ell_{\infty}$ is complete. The Baire Category Theorem therefore gives $\operatorname{int}_{\ell_{\infty}}\bigl(\bigcup_{m=1}^{\infty}E_{m}\bigr)=\varnothing$. $\blacksquare$

### **V)**

###### Recall.

- **The space $\ell_{2}$.** A sequence $x=(x_{i})$ belongs to $\ell_{2}$ if $\sum_{i=1}^{\infty}|x_{i}|^{2}<\infty$, and $\|x\|_{2}=\bigl(\sum_{i=1}^{\infty}|x_{i}|^{2}\bigr)^{1/2}$. Vector operations are coordinatewise, and sequences are equal if all corresponding coordinates are equal.
- **Comparison test.** If $0\leq a_{i}\leq b_{i}$ for all $i$ and $\sum b_{i}$ converges, then $\sum a_{i}$ converges and $\sum a_{i}\leq\sum b_{i}$.
- **Scalar estimates.** Absolute values satisfy $|\lambda z|=|\lambda|\,|z|$, and taking square roots preserves inequalities between nonnegative real numbers.
- **Linearity.** An operator $T$ is linear if $T(\alpha x+\beta y)=\alpha T(x)+\beta T(y)$ for all vectors $x,y$ in its domain and all scalars $\alpha,\beta$.
- [**Boundedness of a linear operator**](../Definition%2005%20%28Bounded%20Linear%20Operator%29.md). A linear operator $T$ is bounded if there is $C\geq0$ with $\|Tx\|\leq C\|x\|$ for every $x$.
- [**Operator norm**](../Theorem%2006%20%28Operator%20Norm%20Formulas%29.md). For a bounded linear operator on $\ell_{2}$, $\|T\|=\sup_{\|x\|_{2}=1}\|Tx\|_{2}$. A bound that holds for every unit vector is an upper bound for $\|T\|$, while the value at any one unit vector is a lower bound.

###### Proof.

**Well-definedness.** Let $x=(x_{i})\in\ell_{2}$. For $i\geq1$, we have $1/i^{2}\leq1$, so $0\leq |x_{i}|^{2}/i^{2}\leq|x_{i}|^{2}$. By the comparison test,

$$
\sum_{i=1}^{\infty}\left|\frac{x_{i}}{i}\right|^{2}
=\sum_{i=1}^{\infty}\frac{|x_{i}|^{2}}{i^{2}}
\leq\sum_{i=1}^{\infty}|x_{i}|^{2}<\infty.
$$

Thus $Tx\in\ell_{2}$. Taking square roots of the inequality between the sums gives $\|Tx\|_{2}\leq\|x\|_{2}$ for every $x\in\ell_{2}$.

**Linearity.** Let $x,y\in\ell_{2}$ and let $\alpha,\beta$ be scalars. For every coordinate $i\geq1$,

$$
[T(\alpha x+\beta y)]_{i}
=\frac{\alpha x_{i}+\beta y_{i}}{i}
=\alpha(Tx)_{i}+\beta(Ty)_{i}.
$$

The two sequences agree in every coordinate, so $T(\alpha x+\beta y)=\alpha Tx+\beta Ty$.

**Boundedness and exact norm.** The estimate $\|Tx\|_{2}\leq\|x\|_{2}$ proves boundedness with $C=1$. In particular, $\|Tx\|_{2}\leq1$ for every unit vector, so $\|T\|\leq1$. To show equality, take $e_{1}=(1,0,0,\ldots)$. We have $\|e_{1}\|_{2}=1$ and $Te_{1}=e_{1}$ because the first coordinate is divided by $1$ and the remaining coordinates are zero. Hence $\|T\|\geq\|Te_{1}\|_{2}=1$. Combining the two bounds gives $\|T\|=1$. $\blacksquare$
