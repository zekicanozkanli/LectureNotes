
> [!def] [Definition 63 (Degeneracy and Deletion Sequences)](Definition%2063%20%28Degeneracy%20and%20Deletion%20Sequences%29.md): A **deletion sequence** repeatedly chooses a current minimum-degree vertex, records it, and deletes it. The reverse is a **construction sequence**. A graph is **$k$-degenerate** if some deletion order removes each vertex at current degree at most $k$. Its **degeneracy** $D(G)$ is the smallest such $k$.

Her simple graph bir k için k-degenrate'dir.

> [!rem] Remark. The term $k$-degenerate is attributed to Lick and White. The parameter satisfies $\delta(G)\leq D(G)\leq\Delta(G)$.

###### Examples.
> [!eg] Ex. 1: For the illustrated graph, one deletion sequence is $z,t,u,s,v,y,r,w,x$. The graph has degeneracy $2$.
> ![Graph with degeneracy two and labeled vertices](../_attachments/math341-ch23-blocks.png)

> [!eg] Ex. 2: Suggested exercise. Final result {unresolved}. See [Exercise 48 (Degeneracy and Monocore Classes One)](Exercises/Exercise%2048%20%28Degeneracy%20and%20Monocore%20Classes%20One%29.md).

> [!eg] Ex. 3: Suggested exercise. Final result {unresolved}. See [Exercise 49 (Degeneracy and Monocore Classes Two)](Exercises/Exercise%2049%20%28Degeneracy%20and%20Monocore%20Classes%20Two%29.md).

###### Dependencies.
- [Theorem 26 (Correctness of Core Peeling)](Theorem%2026%20%28Correctness%20of%20Core%20Peeling%29.md)
- [Definition 10 (Degree Sequence And Regularity)](../Chapter%201/Definition%2010%20%28Degree%20Sequence%20And%20Regularity%29.md)

###### References.
[1] Bickle, A. (2020). *Fundamentals of graph theory*. American Mathematical Society. (p. 80 (97)). Source definition 3.29.

#mathematics #graph-theory #definition
