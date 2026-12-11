
### **I)**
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

### **II)** 
###### Recall.
- **Cauchy sequences and completeness.** A sequence $(u_k)$ is Cauchy if, for every $\varepsilon>0$, there is an $r$ such that $\|u_k-u_\ell\|_\infty<\varepsilon$ whenever $k,\ell\geq r$. Every Cauchy sequence in $C[0,1]$ converges in the supremum norm to a member of $C[0,1]$.

###### Proof.
Since $(f_n)$ is bounded in $C[0,1]$, choose $M>0$ such that $\|f_n\|_\infty\leq M$ for every $n$. For all $x,y\in[0,1]$ we have

$$
|g_n(y)-g_n(x)|
=\left|\int_x^y f_n(t)\,dt\right|
\leq M|y-x|.
\tag{1}
$$

Thus each $g_n$ is continuous. Since $g_n(0)=0$, taking $x=0$ in (1) gives $|g_n(y)|\leq My\leq M$ for all $n$ and $y\in[0,1]$.

**Choice of a subsequence.** We first make the values of the functions close at finitely many points. For each integer $r\geq1$, put
$$
D_r=\left\{\frac{j}{r}:j=0,1,\ldots,r\right\}.
$$
Starting with $I_0=\mathbb N$, we shall choose infinite sets $I_r\subseteq I_{r-1}$ such that
$$
|g_p(t)-g_q(t)|\leq\frac1r
\qquad(p,q\in I_r,\ t\in D_r).
\tag{2}
$$
Suppose $I_{r-1}$ has been chosen. Partition $[-M,M]$ into finitely many intervals of length at most $1/r$, assigning each endpoint to just one interval. For every $n\in I_{r-1}$, list the intervals containing $g_n(0),g_n(1/r),\ldots,g_n(1)$, in that order. There are only finitely many possible lists. Hence infinitely many indices give the same list. Let $I_r$ be the set of these indices. For each $t\in D_r$, the values $g_p(t)$ and $g_q(t)$ then lie in the same interval whenever $p,q\in I_r$, which proves (2).
Choose $n_1\in I_1$ and, inductively, $n_{r+1}\in I_{r+1}$ with $n_{r+1}>n_r$. This is possible since each $I_{r+1}$ is an infinite subset of $\mathbb N$. By construction, $n_k\in I_r$ whenever $k\geq r$. Fix $\varepsilon>0$ and choose $r$ so large that $(2M+1)/r<\varepsilon$. Let $k,\ell\geq r$. For any $x\in[0,1]$, consecutive points of $D_r$ are $1/r$ apart, so we can choose $t\in D_r$ with $|x-t|\leq1/r$. Since $n_k,n_\ell\in I_r$, the triangle inequality, (1) and (2) give

$$
\begin{aligned}
|g_{n_k}(x)-g_{n_\ell}(x)|
&\leq |g_{n_k}(x)-g_{n_k}(t)|
     +|g_{n_k}(t)-g_{n_\ell}(t)|
     +|g_{n_\ell}(t)-g_{n_\ell}(x)|\\
&\leq M|x-t|+\frac1r+M|t-x|
\leq\frac{2M+1}{r}.
\end{aligned}
$$

The last bound is independent of $x$. Taking the supremum over $[0,1]$ gives $\|g_{n_k}-g_{n_\ell}\|_\infty\leq(2M+1)/r<\varepsilon$. Thus $(g_{n_k})$ is Cauchy in $C[0,1]$. By completeness, there exists $h\in C[0,1]$ such that $\|g_{n_k}-h\|_\infty\to0$. Hence $g_{n_k}\to h$ uniformly on $[0,1]$. $\blacksquare$

### **III)**
###### Recall.
- **Bounded extension.** A function $\widetilde g:\mathbb R^n\to\mathbb R$ is a bounded extension of $g:A\to\mathbb R$ if $\widetilde g(a)=g(a)$ for all $a\in A$ and $|\widetilde g(x)|\leq C$ for some $C\geq0$ and all $x\in\mathbb R^n$.
###### Proof.
**Construction.** If $A=\varnothing$, take $\widetilde g=0$ on $\mathbb R^n$. Assume $A\neq\varnothing$. Since $A$ is closed and bounded in $\mathbb R^n$, it is compact. Since $g$ is continuous, we may set $m=\min_{a\in A}g(a)$ and $M=\max_{a\in A}g(a)$. Put
$$
h(a)=1+g(a)-m,\qquad L=1+M-m.
$$
Then $1\leq h(a)\leq L$ for every $a\in A$. For $x\in\mathbb R^n$, set
$$
d(x)=\min_{a\in A}\|x-a\|,\qquad
u(x)=\min_{a\in A}h(a)\|x-a\|.
$$
For fixed $x$, both functions of $a$ are continuous on $A$. Thus there exist $a_x,b_x\in A$ such that $d(x)=\|x-a_x\|$ and $u(x)=h(b_x)\|x-b_x\|$. In particular, $d(x)=0$ if and only if $x\in A$. Define
$$
\widetilde g(x)=
\begin{cases}
g(x), & x\in A,\\[3pt]
\displaystyle m-1+\frac{u(x)}{d(x)}, & x\notin A.
\end{cases}
$$

**Boundedness.** Let $x\notin A$. Since $d(x)\leq\|x-b_x\|$ and $u(x)$ is the minimum over all $a\in A$, we have
$$
h(b_x)d(x)\leq h(b_x)\|x-b_x\|=u(x)
\leq h(a_x)\|x-a_x\|=h(a_x)d(x).
$$
Dividing by $d(x)>0$ and adding $m-1$ gives
$$
m\leq g(b_x)\leq\widetilde g(x)\leq g(a_x)\leq M.
\tag{3}
$$
On $A$ we have $\widetilde g=g$, so the same bounds $m\leq\widetilde g\leq M$ hold on all of $\mathbb R^n$.

**Continuity outside $A$.** For any $x,y\in\mathbb R^n$, use $a_y$ and $b_y$ as candidates in the two minima at $x$. By the triangle inequality,
$$
\begin{aligned}
d(x)&\leq\|x-a_y\|\leq d(y)+\|x-y\|,\\
u(x)&\leq h(b_y)\|x-b_y\|
\leq u(y)+h(b_y)\|x-y\|
\leq u(y)+L\|x-y\|.
\end{aligned}
$$
Interchanging $x$ and $y$ gives $|d(x)-d(y)|\leq\|x-y\|$ and $|u(x)-u(y)|\leq L\|x-y\|$. Thus $d$ and $u$ are continuous. At any $x$ with $d(x)>0$, continuity of $d$ ensures that $d$ remains positive in a ball about $x$. Hence $m-1+u/d$ is continuous at every point outside $A$.

**Continuity at points of $A$.** Fix $a_0\in A$ and $\varepsilon>0$. By continuity of $g$ at $a_0$, choose $\delta>0$ such that $|g(a)-g(a_0)|<\varepsilon$ whenever $a\in A$ and $\|a-a_0\|<\delta$. Let $\|x-a_0\|<\delta/(L+1)$. If $x\in A$, the desired inequality follows immediately from $\widetilde g(x)=g(x)$. Suppose $x\notin A$. Since $a_0\in A$ and $1\leq h\leq L$, we have
$$
\begin{aligned}
\|x-a_x\|&=d(x)\leq\|x-a_0\|,\\
\|x-b_x\|&\leq h(b_x)\|x-b_x\|=u(x)
\leq h(a_0)\|x-a_0\|\leq L\|x-a_0\|.
\end{aligned}
$$
Thus for either $a=a_x$ or $a=b_x$, the triangle inequality gives
$$
\|a-a_0\|\leq\|a-x\|+\|x-a_0\|
\leq(L+1)\|x-a_0\|<\delta.
$$
Consequently, (3) yields
$$
g(a_0)-\varepsilon<g(b_x)\leq\widetilde g(x)
\leq g(a_x)<g(a_0)+\varepsilon.
$$
In both cases $|\widetilde g(x)-\widetilde g(a_0)|<\varepsilon$. This proves continuity at every $a_0\in A$ and completes the proof. $\blacksquare$

### **IV)**
###### Recall.
- **Nowhere dense sets.** A set is nowhere dense if its closure has empty interior. The closure of a closed set is the set itself.
- **Baire Category Theorem.** In a complete metric space, every countable union of nowhere dense sets has empty interior.

###### Proof.
**Closedness of $E_m$.** Fix $m\geq1$ and let $x\in\ell_\infty\setminus E_m$. Then $x_i\neq0$ for some $i>m$. For every $y\in E_m$ we have $y_i=0$, so
$$
\|x-y\|_\infty\geq |x_i-y_i|=|x_i|>0.
$$
Thus the open ball $B(x,|x_i|)$ contains no point of $E_m$. Every point of the complement has an open ball contained in the complement. Hence $E_m$ is closed in $\ell_\infty$. $\blacksquare$

**Nowhere density of $E_m$.** Let $x\in E_m$ and $r>0$. Since $x_{m+1}=0$, replacing this coordinate by $r/2$ gives the bounded sequence
$$
y=(x_1,\ldots,x_m,r/2,0,0,\ldots).
$$
We have $\|y-x\|_\infty=r/2<r$, yet $y\notin E_m$ because $y_{m+1}\neq0$. Thus no open ball centered at a point of $E_m$ is contained in $E_m$. It follows that $E_m$ has empty interior. Since $E_m$ is closed, $\overline{E_m}=E_m$, so $E_m$ is nowhere dense.

**Completeness of $\ell_\infty$.** To apply the Baire Category Theorem, we verify that the ambient space is complete. Let $(z^{(k)})$ be Cauchy in $\ell_\infty$. For each fixed $i$,
$$
|z_i^{(k)}-z_i^{(j)}|\leq\|z^{(k)}-z^{(j)}\|_\infty.
$$
Hence $(z_i^{(k)})_{k\geq1}$ is Cauchy in $\mathbb K$. Write $z_i=\lim_{k\to\infty}z_i^{(k)}$ and put $z=(z_i)$. Given $\varepsilon>0$, choose $N$ such that the right-hand side is less than $\varepsilon/2$ for all $k,j\geq N$. Fix $k\geq N$ and let $j\to\infty$. Then
$$
|z_i^{(k)}-z_i|\leq\varepsilon/2\qquad\text{for every }i\geq1.
$$
Taking $k=N$ gives $|z_i|\leq\|z^{(N)}\|_\infty+\varepsilon/2$ for every $i$, so $z\in\ell_\infty$. Since the same $N$ works for all $i$, taking the supremum gives $\|z^{(k)}-z\|_\infty\leq\varepsilon/2<\varepsilon$ for all $k\geq N$. Thus $z^{(k)}\to z$ in $\ell_\infty$, proving completeness.

**Empty interior of $E$.** We have shown that each $E_m$ is nowhere dense in the complete metric space $\ell_\infty$. The Baire Category Theorem now gives
$$
\operatorname{int}_{\ell_\infty}(E)
=\operatorname{int}_{\ell_\infty}\left(\bigcup_{m=1}^{\infty}E_m\right)
=\varnothing.
\qquad\blacksquare
$$

### **V)**
###### Recall.
- **Bounded linear operators.** A map $T$ is linear if $T(\alpha x+\beta y)=\alpha Tx+\beta Ty$ for all $x,y$ and all scalars $\alpha,\beta$. A linear map is bounded if there is a constant $C>0$ such that $\|Tx\|\leq C\|x\|$ for every $x$.
- **Operator norm.** For a bounded linear operator $T:\ell_2\to\ell_2$, $\|T\|=\sup_{\|x\|_2=1}\|Tx\|_2$.

###### Proof.
**Well-definedness.** Let $x=(x_i)\in\ell_2$ and put $y_i=x_i/i$ for each $i\geq1$. Since $i^2\geq1$, for every $N\geq1$ we have
$$
\sum_{i=1}^N |y_i|^2
=\sum_{i=1}^N\frac{|x_i|^2}{i^2}
\leq\sum_{i=1}^N|x_i|^2
\leq\|x\|_2^2.
$$
The partial sums on the left are increasing and bounded above by the same finite number $\|x\|_2^2$. Hence $\sum_{i=1}^\infty|y_i|^2\leq\|x\|_2^2<\infty$. Thus $y\in\ell_2$, so $Tx=y$ defines a map from $\ell_2$ into itself.

**Linearity.** Let $x,y\in\ell_2$ and $\alpha,\beta\in\mathbb K$. For every $i\geq1$,
$$
\bigl(T(\alpha x+\beta y)\bigr)_i
=\frac{\alpha x_i+\beta y_i}{i}
=\alpha\frac{x_i}{i}+\beta\frac{y_i}{i}
=(\alpha Tx+\beta Ty)_i.
$$
Since the two sequences agree in every coordinate, $T(\alpha x+\beta y)=\alpha Tx+\beta Ty$. Thus $T$ is linear.

**Boundedness and operator norm.** Taking square roots in $\|Tx\|_2^2\leq\|x\|_2^2$ gives $\|Tx\|_2\leq\|x\|_2$ for every $x\in\ell_2$. Thus $T$ is bounded. In particular, $\|Tx\|_2\leq1$ for every unit vector $x$, so $\|T\|\leq1$.
Since the first coordinate is divided by $1$, the unit vector $e_1=(1,0,0,\ldots)$ satisfies $Te_1=e_1$. It follows that
$$
1=\|Te_1\|_2\leq\sup_{\|x\|_2=1}\|Tx\|_2=\|T\|\leq1.
$$
Therefore $\|T\|=1$. $\blacksquare$
