An array A represents a heap is an object that has two attributes: *A.length*, which gives the number of elements in the array, and *A.heap-size*, which represents how many elements in the heap are stored within array A.
## BASIC OPERATION:

the heapsort is a comparison sorting! 

### 0. basic
    // find the parent of element indexed as i in the heap:
       parent(i){
          return (i/2); //return (i>>1)
       }

    // find the left element of element indexed as i in the heap:
       left(i){
          return (i*2); //return (i<<1) 
       }

    // find the right element of element indexed as i in the heap:
       right(i){
          return (i*2+1); //return (i<<1+1)
       }


A MAX heap should meet:
     
     A[parent(i)]>=A[i]

thus, the max value in a MAX heap is at its ROOT; and a subtree with a node i as the root contains values no larger than the subtree root i.
 
similarly, A MIN heap should meet:
     
     A[parent(i)]<=A[i]

## PRIORITY QUEUE

   A **priority queue** is a data structure for maintaining a set **S** of elements, each with an associated value called a **key**.

### 1. FIND_MAX or FIND_MIN

for a Max_Heap/Min_Heap, the Max/Min value is the first element after an array is built into a Heap: 
    
     Build_Max_Heap(A)
     return(A[1])

### 2. EXTRACT_MAX or EXTRACT_MIN  //REMOVAL

EXTRACT-MAX/MIN(S) removes and returns the element of S with the largest key. For any Heap, the MAX value is always at the root A[1]. after the extraction (removal), we can use the last element placed at the root, and adjust the Heap size, run Heapify(S) on the new Heap.

      HEAP_EXTRACT-MAX(S)
      1  if A.heap_size <1
      2    error "heap underflow"
      3  max=A[1]
      4  A[1]=A[A.heap_size]
      5  A.heap_size=A.heap_size-1
      6  Max_Heapify(A,1)
      7  return max      

      the complexity is O(lgn), which is due to the calling of Max_Heapify().

### 3. INCREASE_KEY(S,x,K)
   this is to increase the value/key of an element indexed at x in the set **S** to the new value K. the new value is assumed to be at least as large as x's current key value.
   
    // the procedure first updates the key of element A[i] to its new value **key**; 
    // since increasing the key of A[i] may violate the max_heap property, the procedure
    // then traverses a simple path from this node toward the root to find a proper place
    // for the newly increased key.
     
     Heap_Increase_Key(A,i,key)
     1  if key<A[i]
     2     error: new key is smaller than current key
     3  A[i]=key
     4  while i>1 and A[parent(i)]<A[i]
     5     exchange A[i] and A[parent(i)]
     6     i=parent(i)

     the running time depends on the height of the heap, so the complexity is O(lgn)

### 4. INSERT

this is to insert an element **"key"** into the set of **S**: INSERT(S,key).

      Max_Heap_Insert(A,key)
      1  A.heap_size=A.heap_size+1
      2  A[A.heap_size]=-INFINITE
      3  Heap_Increase_Key(A,A.heap_size,key)
      // Heapify (A,i) is to traverse from up to down; here Increase_key() is traversing back to the root.

### 5. DELETE_MAX or DELETE_MIN

this is very similar to EXTRACT_MAX or EXTRACT_MIN but, instead of return the MAX/MIN, here the MAX and MIN is discarded, and the rest of (adjusted) Heap is returned.

### 6. REPLACE

this is very similar to INCREASE_KEY(), but instead of increasing the key of the element, here the element is replaced by the new value.

     Heap_REPLACE(A,i,key)
     1  A[i]=key
     2  while i>1 and A[parent(i)]<A[i]
     3     exchange A[i] and A[parent(i)]
     4     i=parent(i)

## CREATION OPERATION:

### 1. CREATE_HEAP

for an array A[1...n], elements with index from (n/2+1) to n are at the leaf nodes, there is no left/right child for them. so we can use a BOTTOM-UP method to build a heap. we need to make sure elements indexed from 1 to n/2 follow the Heap property: parent(i)>=left(i) & parent(i)>right(i)

      // to build a Max_heap:
         Build_Max_Heap(A)
         A.heap_size = A.length
         for index =(n/2) downto 1
              Max_Heapify(A,index)
        // return A
         
       the upper bound for this is O(nlgn); and the bound of this algorithm is O(n)

### 2. HEAPIFY

no matter it is deleting or inserting new elements in the Heap, the Heap changes, and may violate the definition of a heap (MAX heap or MIN heap). to maintain the Heap property, a method called HEAPIFY is created:

      // heapify: basic idea is to compare the parent with the left/right child value, and make adjustment; 
      // if the parent has the largest value, no adjustment needed, the Heap maintained no change; 
      // if the child is larger, exchange the parent with the largest child, and keep checking the 
      // subtree rooted at the child with the original largest value.
      // here is the example for Max_Heap

      Max_Heapify(A,i)   //A: heap; i: index of a parent
      l=left(i)      // index of left child
      r=right(i)     // index of right child
      if (l<=A.heap_size & A[l]>A[i])
         largest=l
      else largest=i
      if (r<=A.heap_size & A[r]>A[i])
         largest=r
      if (largest != i)
         exchange A[i] and largest
         Heapify(A,largest)

     the complexity if O(lgn)

### 3. HEAPSORT
   
this is to sort the Heap so the overall sequence for all the elements are either increasing (Max_heap) or decreasing (Min_heap).

after **Build_Max_heap(A)**, the first element in the Heap is always Max; the concept for Heapsort is, always exchange the position of A[1] with the last element of the Heap, so the last element of the Heap is always the largest one; decrease the heap size by 1 (i.e. drop the last element), and run Heapify(A) to adjust the new Heap in case the new element placed at the first node violates the Heap property.

      HeapSort(A):
      Build_Max_Heap(A)
      for i=A.length downto 2 //not downto 1
         exchange A[1] and A[i]
         A.heap_size=A.heap_size-1
         Max_Heapify(A)
      this algorithm calls Max_Heapify(A) for (n-1) times, so the complexity is O(nlgn).
### 4. MERGE (union)

### 5. MELD

## INSPECTION OPERATION:

### 1. is-EMPTY

### 2. SIZE

## INTERNAL OPERATION:

### 1. INCREASE/DECREASE A KEY

### 2. DELETE

        Heap_Delete(A,i)  // delete element indexed at "i" from heap A
        1. if i/2==0    // i is the root
        2.    A[i]=NIL
        3. temp = A[heap.size]
        4. heap.size=heap.size-1
        5. A[i]=temp
        6. Max/Min_Heapify(A,A[i])

Both binary heaps and Fibonacci heaps are inefficient in how they support the operation SEARCH; it can take awhile to find an element with a given key. For this reason, operations such as DECREASE-KEY and DELETE that refer to a given element require a pointer to that element as part of their input.

### 3. SHIFT-UP

### 4. SHIFT-DOWN