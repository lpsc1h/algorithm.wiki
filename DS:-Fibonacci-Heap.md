## Mergeable Heaps
A mergeable heap is any data structure that supports the following five operations, in which each element has a **key**:
- MAKE-HEAP(): create and return a new heap containing no elements
- INSERT(H,x): insert element *x*, whose *key* has already been filled in, into heap H
- MINIMUM(H): return a pointer to the element in the heap H whose key is minimum
- EXTRACT-MIN(H): delete the element from heap H whose key is minimum, return a pointer to that element
- UNION(H1,H2): create and return a new heap that contains all the elements of heaps H1 and H2. H1 and H2 are destroyed by this operation

Fibonacci heaps have mergeable-heap operations, and besides this, it also support the following two operation:
- DECREASE-KEY(H,x,k): assign to element *x* within heap H the new key value *k*, which we assume to be no greater than its current key value
- DELETE(H,x): delete element *x* from heap *H*