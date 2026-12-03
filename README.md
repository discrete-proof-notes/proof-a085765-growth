# Growth of the partial sums in A085765

[Original question / 原题](https://oeis.org/A085765)

Proof note for Ralf Stephan, 2 December 2026.

The [A085765 entry](https://oeis.org/A085765) asks whether log(a(n))/log(n) grows without bound. In fact, using natural logarithms,

    log a(n) = (log n)^2/(2 log 2) + O(log n log log n).

Let b be [A086450](https://oeis.org/A086450). The defining recurrences are b(0)=1, b(2n)=a(n), b(2n+1)=b(n), and a(n) is the sum through b(n). For the ordinary generating series B of b, separation of odd and even indices gives

    B(x) = (x + 1/(1−x²)) B(x²).

Iteration is valid in formal power series. In the resulting product, each denomination 2^j may occur with multiplicity zero, one, or any positive even integer. Thus a(n) counts all such multiplicity vectors of total weight at most n.

Write L=floor(log_2 n). For an upper bound, the j-th multiplicity can take at most 1+floor(n/2^j) values. For 0≤j≤L this is at most 2n/2^j. Taking logs of the product gives (log n)^2/(2 log 2)+O(log n).

For a lower bound choose independently the even multiplicities 2h_j with 0≤h_j≤floor(n/(2(L+1)2^j)), using only 0≤j≤J=floor(log_2(n/(2(L+1)))). Each coordinate consumes at most n/(L+1) of the weight, so every vector counts. Put u=log(n/(2(L+1))). The logarithm of the number of choices is at least the sum of u−j log 2 from j=0 to J, since 1+floor(x)≥x. This sum is u²/(2 log 2)+O(u). Since u=log n−O(log log n), the lower bound has the same leading term, with the stated error. In particular the quotient in the question tends to infinity.

This AI-assisted argument concerns the growth question. The parity observation and the defining recurrences are credited in the original entries.
