
> [!thm] [Theorem 53 (Wagner’s Theorem)](Theorem%2053%20%28Wagner%E2%80%99s%20Theorem%29.md): A graph is planar if and only if it has neither a $K_{5}$ minor nor a $K_{3,3}$ minor.

###### Proof.
> [!pf] *Proof.* A nonplanar graph contains a forbidden subdivision by Kuratowski’s theorem; contracting it gives a forbidden minor. Conversely, a $K_{3,3}$ minor gives a subdivision by the subcubic-minor lemma. For a $K_{5}$ minor, consider its five connected branch sets. If every branch set has a vertex joined internally to its four attachment points by independent paths, these paths give a $K_{5}$ subdivision. Otherwise split one branch set at two branch vertices, with two attachment points on each side. In the other four branch sets, choose three-way connections. The paths specified in the source drawing give a $K_{3,3}$ subdivision. Thus a forbidden minor forces nonplanarity. $\blacksquare$

###### Dependencies.
- [Theorem 52 (Kuratowski’s Theorem)](Theorem%2052%20%28Kuratowski%E2%80%99s%20Theorem%29.md)
- [Definition 89 (Contractions and Minors)](Definition%2089%20%28Contractions%20and%20Minors%29.md)
- [Lemma 16 (Subcubic Minors and Subdivisions)](Lemma%2016%20%28Subcubic%20Minors%20and%20Subdivisions%29.md)

###### References.
[1] Bhupal (2026 Fall). *Lecture*.
[2] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (pp. 142 (159), 143 (160)). Source theorem 5.23.

![Original textbook passage, printed page 142](../_attachments/bickle-source-5-23-p159.png)

![Original textbook passage, printed page 143](../_attachments/bickle-source-5-23-p160.png)

#mathematics #graph-theory #theorem
