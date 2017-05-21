merge_and_sort is a comparison sorting.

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
  - **conquer:** sort the two subsequences *recursively** using **merge-sort**
  - **combine:** merge the two sorted subsequences to produce the sorted answer

the recursion "bottoms out" when the recursed subsequence to be sorted has length 1.

the key operation of **merge-sort** is merging of the two sorted subsequences in the **"combine"** step above.

the merge procedure is analogy to card-playing: suppose we have two piles of cards face up on a table; each pile is sorted (i.e. two sorted subsequences), with the smallest cards on the top. we wish to merge the two piles into a single sorted pile, which is to be face down on the table. the basic step consists of choosing the smaller of the two cards on the top of the face-up piles, removing it from its pile, and placing this card face down onto the output pile. this step is repeated until one pile is empty, at which time we just take the remaining input pile and place it face down onto the output pile. the whole merge step takes **theta(n)** time where n=r-p+1.

**part 1**

MERGE(A,p,q,r), where A is an array and p, q, and r are indices into the array such that p <= q < r. The procedure assumes that the subarrays A[p..q] and A[q+1..r] are in sorted order. It **merges** them to form a single sorted subarray that replaces the current subarray A[p..r].

    MERGE(A,p,q,r)
    1. n1=q-p+1   //length of subarray1
    2. n2=r-q     //length of subarray2
    3. let L[0..n1] and R[0..n2] be two new arrays
       //note that length of L and R are n1+1 and n2+1 respectively
       //the reason for this change is two sentinel cards are added
    4. for i=0 to n1-1
    5.    L[i]=A[p+i-1]
    6. for i=0 to n2-1
    7.    R[i]=A[q+j]
    8. L[n1]= Infinite //e.g. Integer.MAX_VALUE;
    9. R[n2]= Infinite //e.g. Integer.MAX_VALUE;
    10. i=0
    11. j=0
    12. for k=p to r
    13. if L[i]<=R[j]
    14.    A[k]=L[i]
    15.    i=i+1
    16. else A[k]=R[j]
    17.    j=j+1    
    // two sentinel cards added to avoid having to check whether either pile is empty in each basic step.
    // loop invariant is maintained
    // complexity: O(n)

**part 2**

MERGE-SORT(A,p,r): if p>=r, the subarray has at most one element and is therefore already sorted; otherwise, the divide step simply computes an index q that patitions A[p..r] into two subarrays: A[p..q] and A[p+1..r] with [n/2] elements in each array.

    MERGE-SORT(A,p,r)
    1. if p<r
    2.   q=[(p+r)/2]
    3.   MERGE-SORT(A,p,q)
    4.   MERGE-SORT(A,q+1,r) 
    5.   MERGE(A,p,q,r)
    // MERGE-SORT() divide-complexity: O(lgn)
    // the overall MERGE-SORT() complexity: O(nlgn)

### BINARY-SEARCH

here give a simple example of the binary-search; given a sorted array (for example, an array returned from MERGE-SORT) and a value x, return the index in the array if an element with the same value as x.

      BS(A,left,right,x)
      if left >= right return -1 //array index starting from 0
      mid = [(left+right)/2]
      if (A(mid)==x) return mid
      else if(A(mid)>x) return BS(A,left,mid,x)
           else return BS(A,mid+1,right,x)
      // complexity: O(lgn)
      // this has the similar operation as ADC in analog design



