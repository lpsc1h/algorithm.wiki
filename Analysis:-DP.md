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

DP will try to reuse the result during the iteration; thus will also use additional memory to save the computation time. it serves as an example of a "time-memory trade-off".

there are usually two ways to implement the DP approach: *top-down with memoization*, and *bottom-up method*.

#### top-down with memoization:
in this approach, the procedure will be recursive in a nature manner, but modified to save the result of each subproblem (usually in an array or a hash table). the procedure now first checks to see whether it has previously solved this subproblem, if so, it returns the saved value, saving further computation at this level; if not, the procedure computes the value in the usual manner. the recursive procedure has been *memoized*, and it remembers what results it has computed previously.

### bottom-up method:
this approach typically depends on some natural notion of the size of a subproblem, such that solving any particular subproblem depends only on solving smaller subproblems. we sort the subproblems by size and solve them in size order, smallest first. when solving a particular subproblem, we have already solved all of the smaller problems its solution depends upon, and we have saved their solutions. we solve each subproblem only once, and when we first see it, we have already solved all of its prerequisite subproblems.

this approach has less overhead than the previous one.

      MEMOIZED-CUT-ROD(p,n)
      1 let r[0...n] be a new array
      2 for i=0 to n
      3   r[i]=-INF
      4 return MEMOIZED-CUT-ROD-AUX(p,n,r)

      MEMOIZED-CUT-ROD-AUX(p,n,r)
      1 if r[n]>=0
      2    return r[n]
      3 if n==0
      4    q=0
      5 else q=-INF
      6     for i=1 to n
      7         q=max(q, p[i]+MEMOIZED-CUT-ROD-AUX(p,n-i,r))
      8 r[n]=q
      9 return q

      BOTTOM-UP-CUT-ROD(p,n)
      1  let r[0..n] be a new array
      2  r[0] =0
      3  for i=1 to n
      4     q=-INF
      5      for j=1 to i
      6         q=max(q,p[j]+r[i-j]_
      7      r[i]=q
      8  return r[n]

      the complexity for both: O(n^2)

an extended solution to print out the solution:

      EXTENDED-BOTTOM-UP-CUT-ROD(p,n)
      1  let r[0..n] and s[0..n] be new arrays
      2  r[0]=0
      3  for j=1 to n
      4      q=-INF
      5      for i=1 to j
      6        if q<p[i]+r[j-i]
      7            q=p[i]+r[j-i]
      8            s[j]=i
      9      r[j]=q
      10  return r and s

the following procedure takes a price table p and a rod size n, and it calls EXTENDED-BOTTOM-UP-CUT-ROD to compute the array s[1..n] of optimal first-piece sizes and then print out the complete list of piece sizes:
      
      PRINT-CUT-ROD-SOLUTION(p,n)
      1  (r,s)=EXTENDED-BOTTOM-UP-CUT-ROD(p,n)
      2  while n>0
      3      print s[n]
      4      n=n-s[n]



# Elements of Dynamic Programming
two key ingredients that an optimization problem must have in order for dynamic programming to apply: optimal substructure and overlapping subproblems.

### Optimal substructure

the first step in solving an optimization problem by dynamic programming is to characterize the structure of an optimal solution. A problem exhibits optimal substructure if an optimal solution to the problem contains within it optimal solutions to the subproblems. whenever a problem exhibits optimal substructure, we have a good clue that DP might apply. in DP, we build an optimal solution to the problem from optimal solutions to subproblems.

A common pattern to follow to discover an optimal substructure:
- you show that a solution to the problem consists of making a choice, and making this choice leaves one or more subproblems to be solved
- you suppose that for a given problem, you are given the choice that leads to an optimal solution
- given this choice, you determine which subproblems ensue and how to best characterize the resulting space of subproblems
- You show that the solutions to the subproblems used within an optimal solution to the problem must themselves be optimal by using a “cut-and-paste” technique. You do so by supposing that each of the subproblem solutions is not
optimal and then deriving a contradiction. In particular, by “cutting out” the non-optimal solution to each subproblem and “pasting in” the optimal one, you show that you can get a better solution to the original problem, thus contradicting your supposition that you already had an optimal solution. if an optimal solution gives rise to more than one subproblem, they are typically so similar that you can modify the cut-and-paste argument for one to apply to the others with little effort.

### Overlapping subproblems
The second ingredient that an optimization problem must have for dynamic programming to apply is that the space of subproblems must be “small” in the sense that a recursive algorithm for the problem solves the same subproblems over and over, rather than always generating new subproblems. Typically, the total number of distinct subproblems is a polynomial in the input size. When a recursive algorithm revisits the same problem repeatedly, we say that the optimization problem has overlapping subproblems.4 In contrast, a problem for which a divide-andconquer
approach is suitable usually generates brand-new problems at each step of the recursion. Dynamic-programming algorithms typically take advantage of overlapping subproblems by solving each subproblem once and then storing the solution in a table where it can be looked up when needed, using constant time per lookup.

Whenever a recursion tree for the natural recursive solution to a problem contains the same subproblem repeatedly, and the total number of distinct subproblems is small, dynamic programming can improve efficiency, sometimes dramatically.

# LCS (Longest-Common-Sequence) problem
given two sequences:
      X=<x1,x2,...,xm>
and
      Y=<y1,y2,...,yn>
find a maximum length common sequence of X and Y. (common sequence: a subsequence of both X and Y with a strictly increasing sequence.)

- step 1: characterizing the LCS

the LCS problem has an optimal substructure property: the natural classes of subproblems correspond to pairs of "prefixes" of the two input sequences.

      theorem: optimal substructure of an LCS
      Let X=<x1,x2,...,xm> and Y=<y1,y2,...,yn> be sequences, and let Z=<z1,z2,...,zk> be any LCS of X and Y.
      1. if xm=yn, then zk=xm=yn, and Zk-1 is an LCS of Xm-1 and Yn-1;
      2. if xm!=yn, then zk!=xm implies that Z is an LCS of Xm-1 and Y;
      3. if xm!=yn, then zk!=yn implies that Z is an LCS of X and Yn-1;










