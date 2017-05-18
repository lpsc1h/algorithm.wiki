## BASIC OPERATION:

### 0. basic
    // find the parent of element indexed as i in the heap:
       parent(i){
          return (i/2);
       }

    // find the left element of element indexed as i in the heap:
       left(i){
          return (i*2); //return (i<<1) 
       }

    // find the right element of element indexed as i in the heap:
       right(i){
          return (i*2+1); //return (i<<1+1)
       }

### 1. FIND_MAX or FIND_MIN

### 2. INSERT

### 3. EXTRACT_MAX or EXTRACT_MIN

### 4. DELETE_MAX or DELETE_MIN

### 5. REPLACE

## CREATION OPERATION:

### 1. CREATE_HEAP

### 2. HEAPIFY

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