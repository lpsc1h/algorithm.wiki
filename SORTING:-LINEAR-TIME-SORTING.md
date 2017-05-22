all the comparison sorting must take Ω(nlgn) comparisons in the worst case to sort n elements.

## Lower bounds for sorting

### the decision-tree model

A decision tree is a full binary tree that represents the comparisons between elements that are performed by a particular sorting algorithm operating on an input of a given size. Control, data movement, and all other aspects of the algorithm are ignored.

the length of the longest simple path from the root of a decision tree to any of its reachable leaves represents the worst-case number of comparisons that the corresponding sorting algorithm performs. consequently, the worst-case number of comparisons for a given comparison sort algorithm equals the height of its decision tree. A lower bound on the heights of all decision trees in which each permutation appears as a reachable leaf is therefore a lower bound on the running time of any comparison sort algorithm.

#### theorem 1: any comparison sort algorithm requires Ω(nlgn) comparison in the worst case.

#### theorem 2: heapsort and merge sort are asymptotically optimal comparison sorts.

## Counting Sort

Counting sort assumes that each of the n input elements is an integer in a small range 0 to k, for some integer k. when k=O(n), the sort runs in ø(n) time.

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

## RADIX SORTING

this sorting is used only for number sorting.
**Counting sort** is a linear time sorting algorithm that sort in O(n+k) time when elements are in range from 1 to k.

**What if the elements are in range from 1 to n^2?**

We can’t use counting sort because counting sort will take O(n^2) which is worse than comparison based sorting algorithms, O(nlgn). 

Radix Sort is the answer to achieve linear sorting. The idea of Radix Sort is to do digit by digit sort starting from least significant digit to most significant digit (%10 operation). **Radix sort uses counting sort as a subroutine to sort.**

#### The Radix Sort Algorithm

for each digit (varying from LSB to MSB) in the array A, sorting input array using counting sort (or any stable sort) according to the i'th digit (starting from LAB, terminated at MSB).

      Example:

      Original, unsorted list:

      170, 45, 75, 90, 802, 24, 2, 66
      
      (Counting) Sorting by least significant digit (1s place) gives: 

      170, 90, 802, 2, 24, 44, 75, 66

      (Counting) Sorting by next digit (10s place) gives: 

      802, 2, 24, 45, 66, 170, 75, 90
                   .
                   .
                   .
      (Counting) Sorting by MSB (100s place) gives:

      2, 24, 45, 66, 75, 90, 170, 802

What is the running time of Radix Sort?
Let there be d digits in input integers. Radix Sort takes O(d*(n+b)) time where b is the base for representing numbers, for example, for decimal system, b is 10. What is the value of d? If k is the maximum possible value, then d would be O(logb(k)). So overall time complexity is O((n+b) * logb(k)). Which looks more than the time complexity of comparison based sorting algorithms for a large k. Let us first limit k. Let k <= n^c where c is a constant. In that case, the complexity becomes O(nLogb(n)). But it still doesn’t beat comparison based sorting algorithms.

What if we make value of b larger? What should be the value of b to make the time complexity linear? If we set b as n, we get the time complexity as O(n). In other words, we can sort an array of integers with range from 1 to n^c if the numbers are represented in base n (or every digit takes log2(n) bits).

Is Radix Sort preferable to Comparison based sorting algorithms like Quick-Sort?
If we have log2n bits for every digit, the running time of Radix appears to be better than Quick Sort for a wide range of input numbers. The constant factors hidden in asymptotic notation are higher for Radix Sort and Quick-Sort uses hardware caches more effectively. Also, Radix sort uses counting sort as a subroutine and counting sort takes extra space to sort numbers.

      RADIX-SORT(A,d)
      1 for i=1 to d
      2   use a stable sorting method to sort A on digit i 
      3 // a stable method here: counting sorting

#### Lemma: 

given n d-digit numbers in which each digit can take upto k values (i.e. the base is k), Radix-Sort correctly sorts these numbers in ø(d*(n+k)) order if the stable sort it uses takes ø(n+k) time.

## BUCKET-SORT

Bucket-sort assumes the input is drawn from a uniform distribution, and has an average-case running time of O(n). Counting-sort assumes the input consists of integers in a small range, bucket sort assumes that the input is generated by a random process that distributes elements uniformly and independently over the interval [0,1).

Bucket-sort divides the interval [0,1) into n equal-sized subintervals, or **buckets**, and then distributes the n input numbers into the buckets. since the inputs are uniformly and independently distributed over [0,1), we do not expect many numbers to fall into each bucket. to produce the output, we simply sort the numbers in each bucket and then go through the buckets in order, listing the elements in each.

**data structure used: linked list.** bucket-sort needs an auxiliary array B[0...n-1] (note: input A[1...n]) of linked lists (buckets) and assumes that there is a mechanism for maintaining such lists.

#### Design the algorithm 

      BUCKET-SORT(A)
      1  let B[0...n-1] be a new array
      2  n=A.length
      3  for i=0 to n-1
      4     make B[i] an empty list
      5  for i=1 to n
      6     insert A[i] into list B[n*A[i]]
      7  for i=0 to n-1
      8    sort list B[i] with insertion-sort
      9  concatenate the lists B[0], B[1], ..., B[n-1] together in order


