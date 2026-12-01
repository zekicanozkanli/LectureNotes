
> [!ex] [Exercise 111 (One-Sided Product Neighbourhoods)](Exercise%20111%20%28One-Sided%20Product%20Neighbourhoods%29.md): Midterm II, Problem 2 (10 points, suggested time 15 minutes). Let $X=\mathbb{R}^{2}$. For $p=(x,y)\in X$ and $r>0$, define
>
> $$
> D_r(p)=\{(u,v)\in X\mid v\leq y,\ |u-x|+|v-y|\leq r\}.
> $$
>
> Assign to each $p\in X$ the family $\eta(p)=\{N\subseteq X\mid D_r(p)\subseteq N\text{ for some }r>0\}$, and let
>
> $$
> \mathcal{T}_{\eta}=\{U\subseteq X\mid U\in\eta(p)\text{ for every }p\in U\}.
> $$
>
> **(a) [4 points]** Let $\mathcal{U}$ be the usual topology on $\mathbb{R}$, and let $\mathcal{T}_{\mathrm{up}}$ be the upper-limit topology, with basis intervals $(a,b]$ for $a<b$. Prove by both inclusions that $\mathcal{T}_{\eta}=\mathcal{U}\times\mathcal{T}_{\mathrm{up}}$. Show also that $\eta(p)$ is the neighbourhood system of $p$ in this product topology.
>
> **(b) [4 points]** Give both the domain and codomain of $f:X\to X$ the topology $\mathcal{T}_{\eta}$, where $f(x,y)=(x,y-x^2)$. Determine exactly the points at which $f$ is continuous. Use the neighbourhood definition of continuity at a point.
>
> **(c) [2 points]** Let $p_n=(1/n,(-1)^n/n^2)$. Decide separately whether $p_n\to(0,0)$ and whether $f(p_n)\to f(0,0)$ in $\mathcal{T}_{\eta}$. Justify each answer.

###### Proof.
> [!pf] *Proof.* **(a) Key idea.** Show $\eta(p)$ is nhood for $\mathcal U \times T_{up}$ Compare the two families locally at the same point using rectangles whose second interval ends at $y$.
>
> **Main steps.** Find a local product basis at $p$. Fit a smaller rectangle inside each $D_r(p)$ and a smaller $D_s(p)$ inside each rectangle. Use the containments to identify both the open sets and the neighbourhoods.
>
> Fix $p=(x,y)$ and write $R_t(p)=(x-t,x+t)\times(y-t,y]$ for $t>0$. By [Theorem 33 (Product Topology)](../Theorem%2033%20%28Product%20Topology%29.md), these rectangles form a local basis. Indeed, if $(a,b)\times(c,d]$ contains $p$, then it contains $R_t(p)$ whenever $0<t<\min\{x-a,b-x,y-c\}$.
>
> For every $r>0$,
>
> $$
> D_{r/2}(p)\subseteq R_r(p)
> \qquad\text{and}\qquad
> R_{r/2}(p)\subseteq D_r(p).
> $$
>
> For the first inclusion, each coordinate difference is at most $r/2<r$. For the second, each coordinate difference is less than $r/2$, so their sum is less than $r$. In both inclusions the second coordinate is at most $y$.
>
> If $U\in\mathcal{T}_{\eta}$ and $p\in U$, choose $r>0$ with $D_r(p)\subseteq U$. Then $p\in R_{r/2}(p)\subseteq U$, so $U$ is product-open. Conversely, if $U$ is product-open and $p\in U$, choose $r>0$ with $R_r(p)\subseteq U$. Then $D_{r/2}(p)\subseteq U$, so $U\in\eta(p)$. This holds for every $p\in U$, and hence $U\in\mathcal{T}_{\eta}$. Thus $\mathcal{T}_{\eta}=\mathcal{U}\times\mathcal{T}_{\mathrm{up}}$.
>
> A set $N$ is a product neighbourhood of $p$ if and only if it contains some $R_r(p)$. The two containments show that this is equivalent to containing some $D_s(p)$, which is the condition $N\in\eta(p)$.
>
> **(b) Key idea.** The second coordinate of a point in $D_s(f(x,y))$ must be at most $y-x^2$. At $x=0$ the map preserves this bound. For $x\neq0$, moving the first coordinate toward $0$ at fixed height violates it.
>
> **Main steps.** Use the neighbourhood criterion with the sets $D_r$. At $x=0$, bound the sum of the coordinate differences. At $x\neq0$, find a point in every source $D_r$ whose image exceeds the second-coordinate bound.
>
> By part (a) and [Definition 23 (Continuity at a Point)](../Definition%2023%20%28Continuity%20at%20a%20Point%29.md), continuity at $p$ is equivalent to requiring that for every $s>0$ there exists $r>0$ with $f(D_r(p))\subseteq D_s(f(p))$.
>
> (Case I ($p=(0,y)$)) Let $s>0$ and choose $r=\min\{1,s/2\}$. For $(u,v)\in D_r(p)$, we have $v-u^2\leq v\leq y$. The sum of the coordinate differences from $f(p)=(0,y)$ satisfies
>
> $$
> |u|+|(v-u^2)-y|=|u|+|v-y|+u^2\leq r+r^2\leq 2r\leq s.
> $$
>
> Hence $f(D_r(p))\subseteq D_s(f(p))$.
>
> (Case II ($p=(x,y)$ with $x\neq0$)) Fix the neighbourhood $D_1(f(p))$. For any $r>0$, take $0<t<\min\{1,r/|x|\}$ and put $q=((1-t)x,y)$. Then $q\in D_r(p)$ because its second coordinate equals $y$ and its first coordinate differs from $x$ by $t|x|<r$. Since $((1-t)x)^2<x^2$, the second coordinate of $f(q)$ is greater than $y-x^2$. Thus $f(q)\notin D_1(f(p))$. This happens for every $r>0$, so $f$ is discontinuous at $p$.
>
> Therefore $f$ is continuous exactly on $\{0\}\times\mathbb{R}$.$\blacksquare$

###### Solution.
> [!pf] *Solution.* **(c) Key idea.** Convergence to $(0,0)$ requires eventual membership in every $D_r(0,0)$, including the second-coordinate bound $v\leq0$.
>
> **Main steps.** Check the signs of the second coordinates of $p_n$ and $f(p_n)$. For the sequence satisfying the sign bound, check that the sum of the absolute coordinate values tends to zero.
>
> For every even $n$, the second coordinate of $p_n$ is positive. Thus $D_1(0,0)$ misses infinitely many terms, which rules out convergence of $p_n$ to $(0,0)$. Applying $f$ gives
>
> $$
> f(p_n)=\left(\frac{1}{n},\frac{(-1)^n-1}{n^2}\right).
> $$
>
> The second coordinate is always nonpositive, and the sum of the absolute coordinate values is at most $1/n+2/n^2\to0$. For every $r>0$, the terms therefore eventually lie in $D_r(0,0)$. Hence $f(p_n)\to (0,0)=f(0,0)$.$\blacksquare$

###### Dependencies.
- [Definition 01 (Topological Space)](../Definition%2001%20%28Topological%20Space%29.md)
- [Definition 10 (Convergence Of A Sequence)](../Definition%2010%20%28Convergence%20Of%20A%20Sequence%29.md)
- [Definition 12 (Basis For A Topology)](../Definition%2012%20%28Basis%20For%20A%20Topology%29.md)
- [Definition 22 (Neighbourhoods and Neighbourhood Systems)](../Definition%2022%20%28Neighbourhoods%20and%20Neighbourhood%20Systems%29.md)
- [Definition 23 (Continuity at a Point)](../Definition%2023%20%28Continuity%20at%20a%20Point%29.md)
- [Theorem 15 (Openness via Neighbourhoods)](../Theorem%2015%20%28Openness%20via%20Neighbourhoods%29.md)
- [Theorem 33 (Product Topology)](../Theorem%2033%20%28Product%20Topology%29.md)
- [Exercise 25 (Usual and Upper-Limit Topologies)](Exercise%2025%20%28Usual%20and%20Upper-Limit%20Topologies%29.md)

###### References.
[1] Talu (2026 Fall) *Lecture*.  
[2] Original Midterm II practice problem (ChatGPT problem-solving session, 2026-12-01).

#mathematics #point-set-topology #exercise
