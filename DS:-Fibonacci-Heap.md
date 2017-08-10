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

Both binary heaps and Fibonacci heaps are inefficient in how they support the operation SEARCH; it can take awhile to find an element with a given key. For this reason, operations such as DECREASE-KEY and DELETE that refer to a given element require a pointer to that element as part of their input.

## Structure of Fibonacci heaps
- rooted trees
- min-heap ordered: key of a node is greater than or equal to the key of its parent
- each node *x* contains a pointer *x.p* to its parent; a pointer *x.child* to ANY ONE of its children
- the children of *x* are doubly linked circular linked list--> called **child list** of *x*. doubly linked list allows insertion and removal a node in O(1) time; easy to concatenate two such lists into one circular, doubly linked list in O(1) time
- each child *y* in the child list has a pointer *y.left* and *y.right* that point to y's left and right siblings; if y is the only child, then y.left=y.right=y. siblings may appear in a child list in any order
- each node has property: *x.degree*, which stores the number of children in the child list of node *x*
- each node has property: *x.mark*, which indicates whether node *x* has lost a child since the last time *x* was made the child of another node
- we rely on another attribute for Fib heap *H: H.n*, the number of nodes currently in *H*

we access a given Fib heap *H* by a pointer *H.min* to the root of a tree containing the min key (min node of Fib heap); if more than one root has a key with min value, then any such root may serve as the min node; when it's empty, H.min is NIL.

the root of all the trees in a Fib heap are linked together using their *left* and *right* pointers into a circular, doubly linked list called **root list** of Fib heap. the pointer *H.min* thus points to the node in the root list whose key is min, trees may appear in any order within a root list.






