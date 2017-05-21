quicksort is a comparison sorting

## BACKGROUND

The **quicksort** algorithm has a worst-case running time of O(n^2) on an input array of n numbers. Despite this slow worst-case running time, quicksort is often the best practical choice for sorting because it is remarkably efficient on the average: its expected running time is O(nlgn), and the constant factors hidden in the O(nlgn)
notation are quite small. It also has the advantage of sorting in place.

like Merge-Sort(), the QuickSort also uses divide-and-conquer paradigm.

one of the key step in QuickSort() is to find a pivot **q**, so the array A[p...r] is divided into two subarrays: A[p..q] (may be empty) and A[q+1...r] (may be empty) such that each element of the left subarray is no larger than A[q] and in turn, less than or equal to each element of the right subarray. after the array is divided into two subarrays, we can use **recursively** calls to quicksort the arrays.

## Design the Algorithm

#### Step 1: partition the array

      // the key procedure to this algorithm is PARTITION the array.
      // the last element in the array is chosen as the pivot.
      // two index, i and j, are used here:
      // i: always points to the most recent visited element that is smaller than the pivot; 
      // i.e. A[i] <= A[r] but A[i+1] > A[r]
      // j: slides over the whole array, and make the comparison between A[j] and A[r] to decide
      // if it is smaller than A[r] or not; if it is, increase i-->i+1 (remember A[i+1] is larger than A[r]
      // and exchange A[i+1] with A[j]; otherwise, no change needed.
      
      PARTITION(A,p,r)
      1   x=A[r]
      2   i=p-1  
      3   for j=p to r-1
      4      if A[j]<x
      5      i=i+1
      6      exchange A[i] and A[j]
      7   exchange A[i+1] with A[r]
      8   return i+1    //index where the pivot is located

#### step 2: recursively call PARTITION() method to sort the two subarrays

      QUICKSORT(A,p,r)
      1   if p<r  // terminate when there is only one element in the array
      2      q=PARTITION(A,p,r)   // complexity: O(n)
      3      QUICKSORT(A,p,q-1)
      4      QUICKSORT(A,q+1,r)
      5    return A

#### performance of QuickSort()

the worst case behavior for quicksort occurs when the partitioning routine produces one subproblem with (n-1) elements and one with 0 elements. In this case, the complexity is in order of n^2. thus, if the partitioning is maximally unbalanced at every recursive level of the algorithm, the running time is in order of n^2. therefore the worst case running time of quicksort if no better than that of INSERTION_SORT().

the base case behavior happens when the partitioning makes evenly spit for every recursion. the complexity for this case is in order of nlgn. by equally balancing the two sides of the partition at every level of the recusion, we get an asymptotically faster algorithm.

however, it turns out the worst and best case are both have the overall complexity nlgn. for a bad case that split the array into (n-1) and 0, the complexity of (n-1) is actually absorbed into n, and resulting split is similar with the good one, but of course, this still has a larger constant hidden by the O-notation.

## Randomized version of QUICKSORT()

many people regard the resulting randomized version of quicksort as the sorting algorithm of choice for large enough inputs.

Random sampling: instead of always using A[r] as the pivot, we will select a randomly chosen element from the subarray A[p..r], because of this, we expect the split of the input array to be reasonably well balanced on average.

      // the basic idea will still be the same as QUICKSORT(), but one randomizing method is added before the actual partitioning to get the pivot i.

      RANDOMIZED-PARTITION(A,p,r)
      1  i = RANDOM(p,r)  //i is randomly picked between p...r
      2  exchange A[i] and A[r]
      3  return PARTITION(A,p,r)

      RANDOMIZED-QUICKSORT(A,p,r)
      1 if p<r
      2    q=RANDOMIZED-PARTITION(A,p,r)
      3    RANDOMIZED-QUICKSORT(A,p,q-1)
      4    RANDOMIZED-QUICKSORT(A,q+1,r)

      the overall complexity is O(nlgn).

     