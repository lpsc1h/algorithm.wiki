### 1. the max-subarray problem

       // using Divide-Conquer to solve the max-subarray problem: O(nlgn)
       // using the linear method mentioned in question 4.1-5: O(n)

#### 1.1 background: stock buy-and-sell to max the profit

#### 1.2 for an array A[low..high], define mid=[(low+high)/2]; the max sub-array A[i..j] exists in one of the following sections:
  
  a. A[i..j] is within A[low..mid] ---> left half of the array
  
  b. A[i..j] is within A[(mid+1)..high] ---> right half of the array
  
  c. A[i..j] is across the above two halves, i.e. including A[mid] ---> across the mid point

we divide the array into two halves, and search the max-subarray in left (a) and right(b) halves (**DIVIDE**); and then search the max-subarray by combining the two halves (c, **COMBINE**); to search the max-subarray across the two halves, we start from A[mid] and find the max-subarray by searching towards to the left within the first half side; and the max-subarray by searching towards to the right within the second half side, and then combine these two subarrays.

then we can compare these THREE subarrays and find the largest one within A[low...high].

#### 1.3 **algorithm**
     //the first one is FIND_MAX_CROSSING_SUBARRAY(A,LOW,MID,HIGH)
     //the is the base method to be recursively called until the length of the subarray reaches 1 

     FIND_MAX_CROSSING_SUBARRAY(A,LOW,MID,HIGH)
     1. left_sum = -Infinite
     2. sum=0
     3. for i=mid downto low
     4.    sum=sum+A[i]
     5.    if (sum>left_sum)
     6.      left_sum=sum
     7.      max_left_index=i

     8. right_sum = -Infinite
     9. sum=0
     10. for i=mid+1 to high
     11.    sum=sum+A[i]
     12.    if (sum>right_sum)
     13.      right_sum=sum
     14.      max_right_index=i

    15. return(max_left_index, max_right_index, left_sum+right_sum)

    complexity: O(n), this is a linear time procedure.

 then we can use recursive way to find the max-subarray within left/right and crossing the arrays:

    FIND_MAX_SUBARRAY(A,low,high)
    1. if (low==high) return (low,high,A[low])  //base case: one element only, this is the 
                                                //condition to terminate recurrence.
    2. else mid=[(low+high)/2]
    3. (left_low,left_high,left_sum)       =    FIND_MAX_SUBARRAY(A,low,mid)
    4. (right_low,right_high,right_sum)    =    FIND_MAX_SUBARRAY(A,mid+1,high)
    5. (cross_low,cross_high,cross_sum)    =    FIND_MAX_CROSSING_SUBARRAY(A,low,mid,high)
    6. if (left_sum>right_sum && left_sum>cross_sum)    return (left_low,left_high,left_sum)
    7. if (right_sum>right_sum && right_sum>cross_sum)  return (right_low,right_high,right_sum)
    8. if (cross_sum>right_sum && cross_sum>left_sum)   return (cross_low,cross_high,cross_sum)

    overall complexity: O(nlgn)

  
