
> [!thm] [[Theorem 23 (Carathéodory Extension Construction)]]: Let $\mu$ be a pre-measure on an algebra $\mathcal A$ on $X$, and let $\mathcal A^*$ be the collection of subsets measurable for $\mu^*$. Then $\mathcal A^*$ is a $\sigma$-algebra containing $\mathcal A$, and the restriction of $\mu^*$ to $\mathcal A^*$ is a measure extending $\mu$.

> [!rem] The December version explicitly verifies inclusion of the original algebra. The sigma-algebra and measure arguments are referred to the analogous Lebesgue construction.

###### Proof.
> [!pf] *Proof.* Given $E\in\mathcal{A}$ and $B\subseteq X$, it suffices to show $\mu^*(B)\ge\mu^*(B\cap E)+\mu^*(B\cap E^c)$. Choose a cover $B\subseteq\bigcup_iE_i$ with $E_i\in\mathcal{A}$ and $\sum_i\mu^*(E_i)\le\mu^*(B)+\epsilon$. {The source calls this a cover of $E$, while the displayed set being covered is its test set $A$.} Both $E_i\cap E$ and $E_i\cap E^c$ belong to the algebra, so agreement of $\mu^*$ with $\mu$ and finite additivity give $\sum_i\mu^*(E_i)=\sum_i\mu(E_i\cap E)+\sum_i\mu(E_i\cap E^c)$. Monotonicity and subadditivity give $\mu^*(B\cap E)\le\sum_i\mu(E_i\cap E)$ and $\mu^*(B\cap E^c)\le\sum_i\mu(E_i\cap E^c)$. Therefore $\mu^*(B)+\epsilon\ge\mu^*(B\cap E)+\mu^*(B\cap E^c)$. Let $\epsilon$ tend to zero, proving $\mathcal{A}\subseteq\mathcal{A}^*$. The proofs of sigma-algebra closure and the measure property follow the analogous Lebesgue arguments, as stated in the source.$\blacksquare$

###### Dependencies.
- [[Definition 28 (Abstract Carathéodory Measurability)]]
- [[Theorem 22 (Properties of Generated Outer Measure)]]
- [[Theorem 11 (Lebesgue Measure Construction)]]

###### References.
[1] Benli (2026 Fall) *Lecture* (pp. 32 (32)).

[2] Benli, G. (2026, October 22). *MATH 419 measure theory lecture notes* (Version 09:32). METU. [[MATH419 - Measure Theory/_attachments/Math419 Notes.pdf]]. Source locations: Theorem 4.8.

[3] Benli, G. (2026, December 3). *MATH 419 measure theory lecture notes* (Version 10:23; pp. 32 (32)). METU. [Source PDF](../../_attachments/Math419Notes-2026-12-03.pdf). Source locations: Theorem 4.8.

#mathematics #measure-theory #theorem
