
### **I)** +
###### Recall.
- **Fixed point.** A point $x^*\in X$ is a fixed point of $T:X\to X$ if $T(x^*)=x^*$.
- **Contraction.** A map $T:X\to X$ on a metric space $(X,d)$ is a contraction if there is a single constant $q\in[0,1)$ such that $d(T(x),T(y))\leq q\,d(x,y)$ for all $x,y\in X$.
- **Completeness of closed intervals.** Every closed interval in $\mathbb{R}$ is complete with respect to $d(x,y)=|x-y|$.
- **Banach Fixed-Point Theorem.** A contraction $T:X\to X$ with constant $q<1$ on a nonempty complete metric space $(X,d)$ has a unique fixed point $x^*$. For any $x_{0}\in X$, the successive approximations $x_{n+1}=T(x_{n})$ converge to $x^*$ and satisfy  $$ d(x_{n},x^*)\leq\frac{q^{n}}{1-q}\,d(x_{1},x_{0}).$$
###### Proof.
**Existence and uniqueness on $[0,1]$.** Define $T : [0,1] \to \mathbb R$ by  $T(x)=\cos x$. Since cosine is strictly decreasing on $[0,\pi/2]$ and $1<\pi/2$, for every $x\in[0,1]$ we have
$$
0=\cos(\pi/2)<\cos 1\leq T(x)\leq\cos 0=1.
$$
Thus $T$ maps $[0,1]$ into itself. This interval is complete under the usual metric $d(x,y)=|x-y|.$ Since sine is strictly increasing on $[0,\pi/2]$, for every $t\in[0,1]$ we have $|T'(t)|=\sin t\leq\sin 1<1$. For $x<y$ in $[0,1]$, the Mean Value Theorem gives $c\in(x,y)$ such that
$$
|T(y)-T(x)|=|T'(c)|\,|y-x|\leq(\sin 1)|y-x|.
$$
Hence $T$ is a contraction with constant $q=\sin 1$. The Banach Fixed-Point Theorem gives a unique $x^*\in[0,1] \subset [0, \frac{\pi}{2}]$ such that $T(x^*)=x^*$. $\blacksquare$

**Uniqueness in $\mathbb{R}$.** If $x=\cos x$, then $|x|=|\cos x|\leq1$. Since $[-1,1]\subset(-\pi/2,\pi/2)$, we have $\cos x>0$, so $x>0$. Therefore every real solution lies in $[0,1]$ and must equal $x^*$. $\blacksquare$

**Successive approximation.** Take $x_{0}=1$ and define $x_{n+1}=\cos x_{n}$ for $n\geq0$. The first iterates are $x_{1}\approx0.5403$, $x_{2}\approx0.8576$, and $x_{3}\approx0.6543$. By the Banach Fixed-Point Theorem, $x_{n}\to x^*$. Substituting $q=\sin 1$ and $|x_{1}-x_{0}|=1-\cos 1$ into its error estimate gives
$$
|x_{n}-x^*|\leq\frac{1-\cos 1}{1-\sin 1}(\sin 1)^{n} \lt 2.9 (\sin1)^n.
$$
Since the right-hand side tends to zero, for any prescribed tolerance $\varepsilon>0$ we can choose $n$ so that the error bound is less than $\varepsilon$. For example, choosing $n=1331$, we get 
$$|x_{1331}-x^*|<4.892 \times 10^{-100}.$$
(Indeed, choose $n=1331.457$ to get the error bound less than $4.52 \times 10^{-100}$ !!!) $\blacksquare$

### **II)** - ?
###### Recall.
- **Supremum norm and uniform convergence.** For $u\in C[0,1]$, $\|u\|_{\infty}=\sup_{t\in[0,1]}|u(t)|$. A family is uniformly bounded if there is a single $M\geq0$ with $\|u\|_{\infty}\leq M$ for every $u$ in the family. Uniform convergence to $u$ is equivalent to convergence in the supremum norm.
- **Continuity and equicontinuity.** A function $u$ is continuous at $x$ if for each $\varepsilon>0$ there is $\delta>0$ such that $|x-y|<\delta$ implies $|u(x)-u(y)|<\varepsilon$. A family is equicontinuous if, for each $x$ and $\varepsilon>0$, the same $\delta$ works for every function in the family. A choice of $\delta$ independent of both $u$ and $x$ gives uniform equicontinuity.
- **Riemann integral.** A continuous function on a closed bounded interval is Riemann integrable. For $a\leq b\leq c$, $\int_{a}^{c}f=\int_{a}^{b}f+\int_{b}^{c}f$. If $|f(t)|\leq M$ on $[a,b]$, then $\left|\int_{a}^{b}f(t)\,dt\right|\leq\int_{a}^{b}|f(t)|\,dt\leq M(b-a)$.
- **Heine–Borel Theorem.** The interval $[0,1]$ is compact.
- **Arzelà–Ascoli Theorem.** A uniformly bounded and equicontinuous sequence of continuous functions on a compact metric space has a subsequence that converges uniformly to a continuous function.
###### Proof.
**Uniform boundedness.** Since $(f_{n})$ is bounded in the supremum norm, there is $M>0$ such that $\|f_{n}\|_{\infty}\leq M$ for every $n$. Hence $|f_{n}(t)|\leq M$ for every $n$ and $t\in[0,1]$. Each $f_{n}$ is continuous, so the integral defining $g_{n}(x)$ exists for every $x\in[0,1]$. The integral estimate gives

$$
|g_{n}(x)|
=\left|\int_{0}^{x}f_{n}(t)\,dt\right|
\leq\int_{0}^{x}|f_{n}(t)|\,dt
\leq Mx\leq M.
$$

Thus the same constant $M$ bounds every $g_{n}$ on $[0,1]$.

**Continuity and equicontinuity.** For $0\leq x\leq y\leq1$, additivity of the integral and the bound on $f_{n}$ give

$$
|g_{n}(y)-g_{n}(x)|
=\left|\int_{x}^{y}f_{n}(t)\,dt\right|
\leq M(y-x).
$$

By symmetry, $|g_{n}(y)-g_{n}(x)|\leq M|y-x|$ holds for all $x,y\in[0,1]$. Given $\varepsilon>0$, let $\delta=\varepsilon/M$. Whenever $|y-x|<\delta$, the inequality gives $|g_{n}(y)-g_{n}(x)|<\varepsilon$. For each fixed $n$, this proves continuity of $g_{n}$. Since the same $\delta$ works for every $n$, the family is equicontinuous.

**Uniform convergence of a subsequence.** The interval $[0,1]$ is compact by the Heine–Borel Theorem. Since $(g_{n})$ is a uniformly bounded and equicontinuous sequence of continuous functions on $[0,1]$, the Arzelà–Ascoli Theorem gives a subsequence $(g_{n_{k}})$ and a function $h\in C[0,1]$ such that $\|g_{n_{k}}-h\|_{\infty}\to0$. Thus $(g_{n_{k}})$ converges uniformly to $h$ on $[0,1]$. $\blacksquare$

### **III)**

###### Recall.

- **Bounded extension.** An extension $\widetilde g$ of $g:A\to\mathbb{R}$ satisfies $\widetilde g(a)=g(a)$ for every $a\in A$. It is bounded if its whole range is contained in some finite interval.
- **Heine–Borel Theorem.** A closed and bounded subset of Euclidean space is compact.
- **Closed balls and products.** Closed balls in Euclidean space are closed and bounded. If $K$ and $A$ are closed and bounded, then so is $K\times A$ in the product Euclidean space.
- **Extreme Value Theorem.** A continuous real-valued function on a nonempty compact set attains its minimum and maximum.
- **Distance and continuity.** The distance from $x$ to a nonempty set $A$ is $\inf_{a\in A}\|x-a\|$. The Euclidean norm satisfies the triangle inequality and is continuous because $|\|u\|-\|v\||\leq\|u-v\|$. Sums and products of continuous functions are continuous, as are quotients with nonzero denominator and compositions with the square root on its domain.
- **Heine–Cantor Theorem.** A continuous function on a compact metric space is uniformly continuous. For each $\varepsilon>0$, one $\delta>0$ works for all pairs of points in its domain.
- **Squeeze Theorem.** If $u(x)\leq v(x)\leq w(x)$ and both $u(x)$ and $w(x)$ tend to $L$ as $x\to x_{0}$, then $v(x)\to L$.

###### Proof.

**Distance to $A$.** If $A=\varnothing$, the zero function on $\mathbb{R}^{n}$ is a bounded continuous extension. Assume $A\neq\varnothing$. Since $A$ is closed and bounded, the Heine–Borel Theorem implies that $A$ is compact. By the Extreme Value Theorem, $g$ attains a minimum $m$ and a maximum $M$ on $A$. For each $x\in\mathbb{R}^{n}$, the function $a\mapsto\|x-a\|$ is continuous on $A$, so it attains a minimum at some $a_{x}\in A$. Set

$$
d(x):=\min_{a\in A}\|x-a\|=\|x-a_{x}\|.
$$

For $x,y\in\mathbb R^{n}$, the triangle inequality gives

$$
d(x)\leq\|x-a_{y}\|\leq\|x-y\|+\|y-a_{y}\|
=\|x-y\|+d(y).
$$

Exchanging $x$ and $y$ gives $|d(x)-d(y)|\leq\|x-y\|$, so $d$ is continuous. If $x\in A$, then $0\leq d(x)\leq\|x-x\|=0$. Conversely, if $d(x)=0$, then $\|x-a_{x}\|=0$, so $x=a_{x}\in A$. In particular, $d(x)>0$ for $x\notin A$.

**Construction of the extension.** For $x\notin A$ and $a\in A$, define

$$
\Phi(x,a)=g(a)+\frac{\|x-a\|-d(x)}{\sqrt{d(x)}}.
$$

Since $d(x)$ is the minimum of $\|x-a\|$ over $A$, the added term is nonnegative, and it is zero at $a=a_{x}$. For each fixed $x\notin A$, the function $a\mapsto\Phi(x,a)$ is continuous on $A$. The Extreme Value Theorem gives a minimizer $b_{x}\in A$. Define

$$
\widetilde g(x)=
\begin{cases}
g(x), & x\in A,\\[2pt]
\displaystyle\min_{a\in A}\Phi(x,a), & x\notin A.
\end{cases}
$$

**Boundedness.** For $x\notin A$, the added term at $b_{x}$ is nonnegative. Also, $b_{x}$ minimizes $\Phi(x,\cdot)$, so $\Phi(x,b_{x})\leq\Phi(x,a_{x})$. Hence

$$
m\leq g(b_{x})\leq\Phi(x,b_{x})=\widetilde g(x)
\leq\Phi(x,a_{x})=g(a_{x})\leq M.
$$

On $A$, the bounds $m\leq\widetilde g(x)\leq M$ follow from $\widetilde g(x)=g(x)$. Thus $\widetilde g$ is bounded on $\mathbb{R}^{n}$.

**Continuity outside $A$.** Fix $x_{0}\notin A$ and let $K$ be the closed ball centered at $x_{0}$ of radius $d(x_{0})/2$. Since $|d(x)-d(x_{0})|\leq\|x-x_{0}\|$, every $x\in K$ satisfies $d(x)\geq d(x_{0})/2>0$. The formula for $\Phi$ is therefore continuous on $K\times A$. This set is closed and bounded in $\mathbb{R}^{2n}$, so it is compact by the Heine–Borel Theorem.

Given $\varepsilon>0$, the Heine–Cantor Theorem gives $\delta>0$, which we may take at most $d(x_{0})/2$, such that $\|x-x_{0}\|<\delta$ implies $|\Phi(x,a)-\Phi(x_{0},a)|<\varepsilon$ for every $a\in A$. The same $\delta$ works for every $a$ because $\Phi$ is uniformly continuous on $K\times A$ and the distance from $(x,a)$ to $(x_{0},a)$ is $\|x-x_{0}\|$. Evaluating at the two minimizers gives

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

**Continuity on $A$.** Fix $a_{0}\in A$ and let $x\to a_{0}$ with $x\notin A$. Since $0<d(x)\leq\|x-a_{0}\|$, we have $d(x)\to0$. The triangle inequality gives $\|a_{x}-a_{0}\|\leq d(x)+\|x-a_{0}\|$, so $a_{x}\to a_{0}$. For the minimizer $b_{x}$, use $\Phi(x,b_{x})=\widetilde g(x)$ together with $m\leq g(b_{x})\leq\widetilde g(x)\leq M$ to obtain

$$
\begin{aligned}
0\leq\|x-b_{x}\|
&=d(x)+\sqrt{d(x)}\bigl(\widetilde g(x)-g(b_{x})\bigr)\\
&\leq d(x)+(M-m)\sqrt{d(x)}
\longrightarrow0.
\end{aligned}
$$

Since $\|b_{x}-a_{0}\|\leq\|b_{x}-x\|+\|x-a_{0}\|$, we also have $b_{x}\to a_{0}$. By continuity of $g$ on $A$, both $g(a_{x})$ and $g(b_{x})$ tend to $g(a_{0})$. The bounds $g(b_{x})\leq\widetilde g(x)\leq g(a_{x})$ and the Squeeze Theorem imply that $\widetilde g(x)\to g(a_{0})$ as $x\to a_{0}$ through $\mathbb{R}^{n}\setminus A$. For $x\in A$, we have $\widetilde g(x)=g(x)$, so continuity of $g$ gives the same limit as $x\to a_{0}$ through $A$. Thus $\widetilde g$ is continuous at $a_{0}$. Since $a_{0}$ was arbitrary, $\widetilde g$ is a bounded continuous extension of $g$ to $\mathbb{R}^{n}$. $\blacksquare$

### **IV)**

###### Recall.
- **Closedness.** A set in a metric space is closed if and only if it contains the limits in that space of all its convergent sequences.
- **Nowhere density.** A set is nowhere dense if its closure has empty interior. Since a closed set equals its closure, a closed set with empty interior is nowhere dense.
- **Baire Category Theorem.** In a complete metric space, a countable union of nowhere dense sets has empty interior.
###### Proof.
**Closedness of $E_{m}$.** Fix $m\geq1$. Let $(x^{(k)})$ be a sequence in $E_{m}$ converging to $x\in\ell_{\infty}$ in the supremum norm. For each $i>m$, the definition of $E_{m}$ gives $x^{(k)}_{i}=0$ for every $k$. Hence
$$
|x_{i}|=|x_{i}-x^{(k)}_{i}|\leq\|x-x^{(k)}\|_{\infty}\longrightarrow0.
$$
The left-hand side is independent of $k$, so $x_{i}=0$. Since this holds for every $i>m$, we have $x\in E_{m}$. Thus every sequence in $E_{m}$ that converges in $\ell_{\infty}$ has its limit in $E_{m}$, so $E_{m}$ is closed in $\ell_{\infty}$. $\blacksquare$

**Empty interior of $E_{m}$.** Let $x\in E_{m}$ and $r>0$. Let $e_{m+1}$ be the sequence with $1$ in coordinate $m+1$ and $0$ elsewhere. Set $y=x+(r/2)e_{m+1}$. The sequence $y$ is bounded because it differs from $x$ in only one coordinate. Since $y-x$ has $r/2$ in that coordinate and $0$ elsewhere,

$$
\|y-x\|_{\infty}=r/2<r.
$$

Thus $y\in B(x,r)$. Since $x_{m+1}=0$, we have $y_{m+1}=r/2\neq0$, so $y\notin E_{m}$. Every open ball centered at a point of $E_{m}$ therefore contains a point outside $E_{m}$. Hence $E_{m}$ has empty interior and, since it is closed, is nowhere dense.

**Completeness of $\ell_{\infty}$.** Let $(z^{(k)})$ be a Cauchy sequence in $\ell_{\infty}$. For each $i\geq1$,

$$
|z^{(k)}_{i}-z^{(j)}_{i}|\leq\|z^{(k)}-z^{(j)}\|_{\infty}.
$$

Therefore $(z^{(k)}_{i})_{k\geq1}$ is Cauchy in the scalar field, so it converges to some $z_{i}$ by completeness of that field. Put $z=(z_{i})$. Given $\varepsilon>0$, choose $N$ such that $\|z^{(k)}-z^{(j)}\|_{\infty}<\varepsilon/2$ for all $k,j\geq N$. For every $k\geq N$ and every $i$, letting $j\to\infty$ in the coordinate inequality gives

$$
|z^{(k)}_{i}-z_{i}|\leq\varepsilon/2.
$$

In particular, setting $k=N$ and using the triangle inequality gives

$$
|z_{i}|\leq |z^{(N)}_{i}|+|z^{(N)}_{i}-z_{i}|
\leq\|z^{(N)}\|_{\infty}+\varepsilon/2.
$$

The right-hand side is independent of $i$, so $z\in\ell_{\infty}$. For every $k\geq N$, the same coordinate bound holds for all $i$, and taking the supremum gives $\|z^{(k)}-z\|_{\infty}\leq\varepsilon/2<\varepsilon$. This proves convergence in $\ell_{\infty}$ and hence completeness.

**Empty interior of $E$.** Since each $E_{m}$ is nowhere dense, $E=\bigcup_{m=1}^{\infty}E_{m}$ is a countable union of nowhere dense subsets of the complete metric space $\ell_{\infty}$. The Baire Category Theorem therefore gives $\operatorname{int}_{\ell_{\infty}}(E)=\varnothing$. $\blacksquare$

### **V)**

###### Recall.

- **The space $\ell_{2}$.** A sequence $x=(x_{i})$ belongs to $\ell_{2}$ if $\sum_{i=1}^{\infty}|x_{i}|^{2}<\infty$, and $\|x\|_{2}=\bigl(\sum_{i=1}^{\infty}|x_{i}|^{2}\bigr)^{1/2}$. Vector operations are coordinatewise, and sequences are equal if all corresponding coordinates are equal.
- **Comparison test.** If $0\leq a_{i}\leq b_{i}$ for all $i$ and $\sum b_{i}$ converges, then $\sum a_{i}$ converges and $\sum a_{i}\leq\sum b_{i}$.
- **Scalar estimates.** Absolute values satisfy $|\lambda z|=|\lambda|\,|z|$, and taking square roots preserves inequalities between nonnegative real numbers.
- **Linearity.** An operator $T$ is linear if $T(\alpha x+\beta y)=\alpha T(x)+\beta T(y)$ for all vectors $x,y$ in its domain and all scalars $\alpha,\beta$.
- [**Boundedness of a linear operator**](../Definition%2005%20%28Bounded%20Linear%20Operator%29.md). A linear operator $T$ is bounded if there is $C\geq0$ with $\|Tx\|\leq C\|x\|$ for every $x$.
- [**Operator norm**](../Theorem%2006%20%28Operator%20Norm%20Formulas%29.md). For a bounded linear operator on $\ell_{2}$, $\|T\|=\sup_{\|x\|_{2}=1}\|Tx\|_{2}$. A bound that holds for every unit vector is an upper bound for $\|T\|$, while the value at any one unit vector is a lower bound.

###### Proof.

**Well-definedness.** Let $x=(x_{i})\in\ell_{2}$. The defining formula gives $(Tx)_{i}=x_{i}/i$ for every $i\geq1$. Since $1/i^{2}\leq1$, we have $0\leq |x_{i}|^{2}/i^{2}\leq|x_{i}|^{2}$. By the comparison test,

$$
\sum_{i=1}^{\infty}\left|\frac{x_{i}}{i}\right|^{2}
=\sum_{i=1}^{\infty}\frac{|x_{i}|^{2}}{i^{2}}
\leq\sum_{i=1}^{\infty}|x_{i}|^{2}<\infty.
$$

Thus $Tx\in\ell_{2}$ for every $x\in\ell_{2}$, so the formula defines a map from $\ell_{2}$ into itself.

**Linearity.** Let $x,y\in\ell_{2}$ and let $\alpha,\beta$ be scalars. Since the vector operations are coordinatewise, for every $i\geq1$ we have

$$
[T(\alpha x+\beta y)]_{i}
=\frac{\alpha x_{i}+\beta y_{i}}{i}
=\alpha(Tx)_{i}+\beta(Ty)_{i}.
$$

The two sequences agree in every coordinate, so $T(\alpha x+\beta y)=\alpha Tx+\beta Ty$. Thus $T$ is linear.

**Boundedness.** Taking square roots in the series estimate above gives $\|Tx\|_{2}\leq\|x\|_{2}$ for every $x\in\ell_{2}$. Hence $T$ is bounded with $C=1$.

**Operator norm.** For every unit vector $x\in\ell_{2}$, the bound gives $\|Tx\|_{2}\leq1$, so $\|T\|\leq1$. To obtain the reverse inequality, take $e_{1}=(1,0,0,\ldots)$. Since $\|e_{1}\|_{2}=1$ and $Te_{1}=e_{1}$, the definition of the operator norm gives $\|T\|\geq\|Te_{1}\|_{2}=1$. Therefore $\|T\|=1$. $\blacksquare$
