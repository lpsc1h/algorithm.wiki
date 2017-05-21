the insertion_sort is a comparison sorting

problem to solve:

**input:** a sequence of n numbers <a1,a2,...,an>

**output:** a permutation (reordering) <a1', a2',...an'> of the input sequence such that a1'<=a2'<=...<=an'

### 1. this is efficient for sorting a small number of elements---> analogy to sort a hand of play-cards.

### 2. pseudocode:

The algorithm sorts the input numbers **in place**: it rearranges the numbers **within** the array A, with at most a constant number of them stored outside the array at any time. The input array A contains the sorted output sequence when the INSERTION-SORT procedure is finished.

     INSERTION-SORT

     1. for i=1 to A.length-1   // the first element is already in sorted-order
     2.   key <= A[i]           // store A[i], so memory of A[i] can be occupied
     3.   j=i-1
     4.   while (j>=0 && A[j]>=key)
     5.     A[j+1]=A[j]
     6.     j--
     7.   A[j+1]=key
     // line 3-7: insert A[i] into the sorted sequence A[0,1,...,j]
     // complexity: O(n^2)
A subarray A[0,1,...,j] contains the currently sorted elements, which are also the original (j+1) elements.

### 3. loop invariant:
   **initialization:** It is true prior to the first iteration of the loop.

   **maintenance:** If it is true before an iteration of the loop, it remains true before the next iteration.

   **termination:** When the loop terminates, the invariant gives us a useful property that helps show that the algorithm is correct.