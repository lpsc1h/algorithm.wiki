## Background

1. order statistic: i'th OS is the i'th least value in an array with n distinct values
2. medians: halfway point of the array or set; i=(n+1)/2
3. definition of the selection problem:

       input: a set A of n (distinct) numbers and an integer i, with 1<=i<=n
       output: the element x (belongs to A) that is larger than exactly i-1 other elements of A. i.e. find the i'th smallest value in set A.

## Minimum and Maximum 

#### intuitive way: make (n-1) comparisons to find the Max or Min
       Minimum (A)
       1  min=A[1]
       2  for i=2 to A.length
       3    if min > A[i]
       4       min = A[i]
       5  return min
       this turns out to be the optimal algorithm! O(n)

#### simultaneous min and max
       Min_Max (A)
       1  min=A[1]; max=A[1]
       2  for i=2 to A.length
       3    if min > A[i]
       4       min = A[i]
       5    if max < A[i]
       6       max = A[i]
       7  return min and max

       this cost 2(n-1) comparisons, and this turns out to NOT be the optimal one.

there is another method that cost at most 2*3/4(n-1)=3/(2n) comparisons: instead of comparing each element in the set with the min and max, we compare with them using pairs: first compare the values between the two elements in the pair, and then use the smaller one to compare with min, and use the larger one to compare with max, in total there are n/2*3 comparisons.

setup the initial values: if n is odd, we set both min and max to the value of the first element; if n is even, we compare the first two elements, and assign the smaller one to min, the larger one to max.  

       Min_Max (A)
       1  k=A.lenth;
       2  if (k/2==0) 
             if A[1]>A[2] min=A[1]; max=A[2]
             else min=A[2]; max=A[1]
          else min=max=A[1]
       3  for i=2 or 3 to A.length-2
       4    if A[i]<A[i+1] 
                if A[i]< min  min=A[i]
                if A[i+1]> max  max=A[i+1]
       5    if A[i]>A[i+1] 
                if A[i+1]< min  min=A[i+1]
                if A[i]> max  max=A[i]
       6    i=i+2;
       7  return min and max

## Selection in expected linear time: using DIVIDE-AND-CONQUER

   this is to solve the problem of dong a general selection of the i'th smallest element from a set A.  the RAMDOMIZED-SELECT() here works on one side of the partition, hence the running time is O(n). 
   
        RANDOMIZED-SELECT(A,p,r,i)
        1 if p==r
        2    return A[p]
        3 q=RANDOMIZED-PARTITION(A,p,r)   //find the pivot (randomized)
        4 k=q-p+1    // the order of the pivot
        5 if i==k    // the pivot is the anwser: i'th smallest value
        6    return A[q]
        7 else if i<k
        8    return RANDOMIZED-SELECT(A,p,q-1,i)
        9 else return RANDOMIZED-SELECT(A,q+1,r,i-k)
        worst case run time: O(n^2); the expected run time: O(n).

## Selection in worst-case linear time: SELECTION()

to make the running time of the selection algorithm to O(n), we need find a way to guarantee a good split upon partitioning the array. ideally the pivot should be [n/2].

the concept here is to find the median out of an array of medians, which are extracted from the input set A.

      1. divide the *n* elements of the input array A into [n/5] groups with each group 5 elements (except the at most one group made up of the remaining n mod 5 elements).
      2. find the medians of all the [n/5] groups by using insertion-sorting on each group, and then picking the median from the sorted list of group elements.
      3. use SELECT() recursively to find the median x of the [n/5] medians found in step 2. (if there are an even number of medians, x is the lower median).
      4. partition the input array around the median of the-medians x using the modified version of PARTITION(). let k be one more than the number of elements on the low side of the partition, so that x is the k'th smallest element and there are n-k elements on the high side of the partition.
      5. if i==k, then return x, otherwise, use SELECT() recursively to find the i'th smallest element on the low side if i<k, or (i-k)'th smallest element on the high side if i>k.

      there are at least 3*([n/5]/2-2)>=3n/10-6 at the left/right side of the median x. so the worst case is, in step 5, SELECT() is recursively called on at most 7n/10+6 elements. overall, the worst case run time is O(n).






