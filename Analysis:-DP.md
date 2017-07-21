# Dynamic Programming

similar to the divide-and-conquer method, the DP solves the problems by combining the solutions to subproblems. divide-and-conquer algorithm is efficient when the subproblems are disjoint problems. DP applies when the subproblems have overlaps, i.e. the subproblems share sub-subproblems. 

steps to follow to develop a DP algorithm:
- characterize the structure of an optimal solution
- recursively define the value of an optimal solution
- compute the value of an optimal solution, typically in a bottom-up fashion
- construct an optimal solution from computed information

## example: rod cutting
check the textbook

note to solve the original problem of size *n*, we solve smaller problems of the same type, but of smaller sizes. in this problem, once we make the first cut, we may consider two pieces as independent instances of the rod-cutting problem. the overall optimal solution incorporates optimal solutions to the two related subproblems, maximizing revenue from each of those two pieces.

           rn=max{pn, r1+rn-1; r2+rn-2; ...; rn-1+r1}

another simpler way: arrange a recursive structure for the rod-cutting problem, we view a decomposition as consisting of a first piece of length *i* cut off the left-hand end, and then a right-hand remainder of length *n-i*. only the remainder, not the first piece, may be further divided. We may view every decomposition of a length-n rod in this way: as a first piece followed by some decomposition of the remainder. When doing so, we can couch the solution with no cuts at all as saying that the first piece has size *i=n* and revenue pn and that the remainder has size 0 with corresponding revenue *r0=0*. We thus obtain the following simpler version:

        rn= max{pi+rn-i}, i=1,2,...,n

### recursive top-down implementation

          CUT-ROD(p,n)
          1  if n==0
          2    return 0
          3  q=-INF
          4  for i=1 to n
          5     q=max(q,p[i]+CUT-ROD(p,n-i))
          6  return q

### using DP for optimal rod cutting






