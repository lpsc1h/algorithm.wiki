A **recursive [递归的]** algorithm: structure to solve a given problem, they call themselves recursively one or more times to deal with closely related subproblems. A recursive algorithm typically follow a **divide-and-conquer** approach.

### 1. DIVIDE-AND-CONQUER:

divide-and-conquer approach: they break the problem into several subproblems that are similar to the original problem but smaller in size, solve the subproblems recursively, and then combine these solutions to create a solution to the original problem.

The divide-and-conquer paradigm involves three steps:
  - **Divide** the problem into a number of subproblems that are smaller instances of the same problem.
  - **Conquer** the subproblems by solving them recursively. If the subproblem sizes are small enough, however, just solve the subproblems in a straightforward manner.
  - **Combine** the solutions to the subproblems into the solution for the original problem.

### 2. MERGE-SORT:

the **merge-sort** algorithm closely follow the **divide-and-conquer** paradigm:
  - **divide:** divide the n-element sequence to be sorted into two subsequence of [n/2] elements each.
  - ** conquer:** sort the two subsequences *recursively** using **merge-sort**
  - ** combine:** merge the two sorted subsequences to produce the sorted answer

the recursion "bottoms out" when the recursed subsequence to be sorted has length 1.

the key operation of **merge-sort** is merging of the two sorted subsequences in the **"combine"** step above.

the merge procedure is analogy to card-playing: suppose we have two piles of cards face up on a table; each pile is sorted (i.e. two sorted subsequences), with the smallest cards on the top. we wish to merge the two piles into a single sorted pile, which is to be face down on the table. the basic step consists of choosing the smaller of the two cards on the top of the face-up piles, removing it from its pile, and placing this card face down onto the output pile. this step is repeated until one pile is empty, at which time we just take the remaining input pile and place it face down onto the output pile. the whole merge step takes **theta(n)** time where n=r-p+1.