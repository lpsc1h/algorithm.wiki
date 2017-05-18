## BASIC OPERATION:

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

### 1. FIND_MAX or FIND_MIN

### 2. INSERT

### 3. EXTRACT_MAX or EXTRACT_MIN

### 4. DELETE_MAX or DELETE_MIN

### 5. REPLACE

## CREATION OPERATION:

### 1. CREATE_HEAP

### 2. HEAPIFY

no matter it is deleting or inserting new elements in the Heap, the Heap changes, and may violate the definition of a heap (MAX heap or MIN heap). to maintain the Heap property, a method called HEAPIFY is created:

      // heapify: basic idea is to compare the parent with the left/right child value, and make adjustment; 
      // if the parent has the largest value, no adjustment needed, the Heap maintained no change; 
      // if the child is larger, exchange the parent with the largest child, and keep checking the 
      // subtree rooted at the child with the original largest value.

      Heapify(A,i)   //A: heap; i: index of a parent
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
      

### 3. MERGE (union)

### 4. MELD

## INSPECTION OPERATION:

### 1. is-EMPTY

### 2. SIZE

## INTERNAL OPERATION:

### 1. INCREASE/DECREASE A KEY

### 2. DELETE

### 3. SHIFT-UP

### 4. SHIFT-DOWN