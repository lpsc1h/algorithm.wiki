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

### Potential function
*t(H)*: the number of trees in the root list of H
*m(H)*: the number of marked nodes in H

the potential ø(H) is defined as:

            ø(H)=t(H)+2m(H)

### Max degree
the max degree *D(n)* is: O(lgn)

## Mergeable-heap operations

### Creating a new Fibonacci heap
to make an empty Fibonacci heap, the MAKE-FIB-HEAP procedure allocates and returns the Fib heap object H, where H.n=0 and H.min=NIL, there are no trees in H. since t(H)=0 and m(H)=0, so the potential is also 0; the amortized cost of MAKE-FIB-HEAP is thus equal to its O(1) actual cost.

### Insert a node
we insert a node by adding it to the root list, which takes constant time. assuming the node to be inserted, x, has already been allocated and the x.key has already been filled in:

      FIB-HEAP-INSERT(H,x)
      1    x.degree=0        // step 1-4: initialize (some of) x structural parameters
      2    x.p=NIL
      3    x.child=NIL
      4    x.mark=false
      5    if H.min==NIL     // the heap is empty
      6       create a root list for H containing just x
      7       H.min=x
      8    else insert x into H's root list    //insert the node into root list
      9       if x.key<H.min.key
      10          H.min = x
      11   H.n=H.n+1

### Finding the min node
the min node in a Fib heap H is given by the pointer H.min, so we can find the min node in O(1) time. because the potential of H does not change, the amortized cost of this operation is equal to its O(1) actual cost.

### Uniting two Fib heaps
H1 and H2 will be destroyed after being united. 

the uniting simply concatenates the root lists of H1 and h2 and then determines the new min node; afterwards, the objects representing H1 and H2 will never be used again.

      FIB-HEAP-UNION(H1,H2)      // how H1 is concatenated into H???? --> H.min=H1.min?
      1   H=MAKE-FIB-HEAP()
      2   H.min=H1.min
      3   concatenate the root list of H2 with the root list of H  //doubly linked list operations here
      4   if (H1.min=NIL)|(H2.min!=NIL & H1.min.key>H2.min.key)
      5       H.min=H2.min
      6   H.n=H1.n+H2.n
      7   return H

the potential difference between H and H1+H2 is 0, so the amortized cost of FIB-HEAP-UNION is equal to its O(1) actual cost.

## Extracting the min node
this is a more complicated operation. the code here assumes for convenience that when a node is removed from a linked list, pointers remaining in the list are updated, but pointers in the extracted node are left unchanged. it also calls the auxiliary procedure CONSOLIDATE:

      FIB-HEAP-EXTRACT-MIN(H)
      1    z=H.min
      2    if z!=NIL
      3       for each child x of z
      4            add x to the root list of H
      5            x.p=NIL
      6       remove z from the root list of H
      7       if z==z.right
      8          H.min=NIL
      9       else H.min=z.right
      10         CONSOLIDATE(H)
      11      H.n=H.n-1
      12    return z












