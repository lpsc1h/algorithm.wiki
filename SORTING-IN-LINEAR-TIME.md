all the comparison sorting must take Ω(nlgn) comparisons in the worst case to sort n elements.

## Lower bounds for sorting

### the decision-tree model

A decision tree is a full binary tree that represents the comparisons between elements that are performed by a particular sorting algorithm operating on an input of a given size. Control, data movement, and all other aspects of the algorithm are ignored.

the length of the longest simple path from the root of a decision tree to any of its reachable leaves represents the worst-case number of comparisons that the corresponding sorting algorithm performs. consequently, the worst-case number of comparisons for a given comparison sort algorithm equals the height of its decision tree. A lower bound on the heights of all decision trees in which each permutation appears as a reachable leaf is therefore a lower bound on the running time of any comparison sort algorithm.

#### theorem 1: any comparison sort algorithm requires Ω(nlgn) comparison in the worst case.

#### theorem 2: heapsort and merge sort are asymptotically optimal comparison sorts.

## Counting Sort

Counting sort assumes that each of the n input elements is an integer in the range 0 to k, for some integer k. when k=O(n), the sort runs in ø(n) time.

Counting sort determines, for each input elements x, how many elements are less than x in that input. it uses this information to directly place x into its position in the output array. (we must modify this scheme slightly to handle the situation in which several elements have the same value since we do not want to put them all in the same position).

### design the algorithm
     
     // input array: A[1...n]; and n=A.length
     // temporary working storage: C[0...k] to store the counting; THE INDEX OF C IS THE VALUE RANGE OF A
     // output array: B[1...n]
     // first look at an example:
     // For simplicity, consider the data in the range 0 to 9. 
     /* Input data: 1, 4, 1, 2, 7, 5, 2  ----> input array A
       1) Take a count array to store the count of each unique object.
       Index:     0  1  2  3  4  5  6  7  8  9
       Count:     0  2  2  0   1  1  0  1  0  0 ----> array C

       2) Modify the count array such that each element at each index 
       stores the sum of previous counts. 
       Index:     0  1  2  3  4  5  6  7  8  9
       Count:     0  2  4  4  5  6  6  7  7  7  ----> array C

       The modified count array indicates the position of each object in the output sequence.
 
       3) Output each object from the input sequence followed by decreasing its count by 1.
       Process the input data and generate the output: 1, 1, 2, 2, 4, 5, 7  ---> array B

       COUNTING-SORT(A,B,k)
       1 define an array C
       2 for i=0 to k
       3   C[i]=0   //initialize the array, this is used to count how many time "i
       4 for i=1 to A.length
       5   C[A[i]]=C[A[i]]+1  // now each value stored in C[A[j]] (remember: index of C is A[j]) stands for how 
                              // many times a value in A repeats.
       6 for i=1 to k
       7   C[i]=C[i]+C[i-1]   // find the absolute position of each element in (sorted) A
       8 for j=A.length downto 1
       9   B[C[A[j]]]=A[j]
       10  C[A[j]]=C[A[j]]-1
  
       the complexity is: O(n)





